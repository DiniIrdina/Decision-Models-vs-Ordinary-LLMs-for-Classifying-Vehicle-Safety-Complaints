# B2133 project: decision model vs ordinary LLM on NHTSA complaints

In this project I compare a decision model, **Valen-Decision-1.5-2B**, with an ordinary LLM from the same base family, **Qwen3.5-2B**. Both models read NHTSA vehicle complaints (received 2025–2026) and have to say which of six component groups each complaint reports a problem with. There's no training: both models stay frozen and I only run inference. I ran everything on my MacBook Pro (Apple M4 Max, PyTorch with MPS).

The link to the dataset: https://drive.google.com/file/d/1pJqhulJ2rFHoO6TOvcw1KXfClqJJ1JlC/view?usp=drive_link

## Main results (80 test complaints, compared with my own frozen labels)
| Condition | Micro-F1 | Exact match | Seconds per complaint |
|---|---|---|---|
| Valen, six yes/no questions | 0.873 | 65/80 | 0.40 |
| Qwen, thinking off | 0.667 | 38/80 | 1.10 |
| Qwen, thinking on (strict parser, 67 valid) | 0.852 | 55/67 | 75.8 |
| Qwen, thinking on (code fence accepted, all 80) | 0.857 | 65/80 | 75.8 |

With thinking on, 13 of Qwen's 80 answers are correct JSON but wrapped in a markdown code fence (` ```json `). My parser is strict, so the main result counts them as invalid; the second row accepts the fence (section 10.4).

All the code, tables, figures and my explanations are in the notebook. I saved it with its outputs, so you can read it without running anything.

## What's in the folder
I only included the files the notebook needs. The evaluation tables, the figures and the complaint pool get rebuilt when the notebook runs.
```
README.md                 this file
requirements.txt          the package versions I used (Python 3.12)
notebooks/
  b2133_project.ipynb     the whole project: code, explanations and results
prompts/                  the text both models get
  definitions_draft.txt   first version of the group definitions (dev round)
  rules_draft.txt         first version of the general rules (dev round)
  definitions_v1.txt      final definitions, frozen: the tutor's six definitions, word for word
  rules_v1.txt            final general rules, frozen after the dev round
data/
  raw/COMPLAINTS_RECEIVED_2025-2026.txt
                          the NHTSA complaints file I downloaded (200 MB)
  processed/dev.csv       my 20 development complaints (ODINO + narrative)
  processed/test.csv      my 80 test complaints (ODINO + narrative)
  hidden/nhtsa_labels.csv NHTSA's own labels for the 100 complaints; I only looked at them after
                          freezing my test labels (section 12)
  annotations/
    ANNOTATION_GUIDE.md          my guide for the dev round
    ANNOTATION_GUIDE_v1.md       my guide for the test round (frozen definitions and rules)
    dev_annotation.xlsx          my dev labels (the LLM suggestions are in separate columns)
    test_annotation.xlsx         my test labels, same layout
    llm_assist_prompt_dev.txt    the prompt I gave Claude to get label suggestions for dev
    llm_assist_prompt_test.txt   same, for test
    fca_rule_examples.xlsx       5 extra complaints (not in my sample) I used to agree on the FCA rule
    test_reference_frozen.csv    my frozen test labels: the ground truth for the evaluation
  analysis/                      my manual tags for the error analysis
    explicitness_tags.csv        "named fault" or "symptom only" for every Yes in my labels (section 12.2)
    error_cases.csv              the 12 error cases I picked, with my explanations (section 12.4)
    nhtsa_disagreements.csv      why NHTSA's labels and mine disagree (section 13)
outputs/                  saved model outputs, one JSON line per complaint (raw answer, parsed answer,
                          scores, valid or not, time and tokens)
  valen_*.jsonl           Valen on the test set (section 9)
  qwen_*.jsonl            Qwen on the test set (section 9)
  *run_info*.jsonl        hardware, model version, time and memory of each run
  dev/                    both models on the 20 dev complaints (section 7)
  order/                  reversed option order (section 14)
  think_robust/           2B Qwen with thinking, three seeds: the 2B baseline for the 9B comparison (section 15.1)
  scale/                  the 9B models (section 15)
```
The notebook creates these when it runs: `data/processed/pool.csv.gz` (all the deduplicated complaints), `outputs/eval/` (every result table as a CSV) and `figures/` (the three plots).

## The notebook
I laid out `notebooks/b2133_project.ipynb` like the lab notebooks from the course.

| Section | What it does |
|---|---|
| 1–3 | Setup, loading the raw file, cleaning, and picking 20 dev + 80 test complaints (seed 2133) |
| 4–5 | The prompt and questions both models get, the parsers, and loading the models |
| 6–8 | Dev labels and freezing the definitions, a first check of both models on dev, test labels |
| 9 | The test runs: Valen (binary and choice), Qwen (binary and choice without thinking, binary with thinking) |
| 10–11 | Experiment 1 (precision, recall, F1, exact match, cost) and Experiment 2 (the choice question) |
| 12–13 | Error analysis, and NHTSA's labels vs mine |
| 14 | Reversed option order (the tutor's optional extension) |
| 15 | My extra extension: the 9B models, compared with the 2B ones (thinking runs with the same three seeds at both sizes) |
| 16 | Conclusions and limitations |

The first code cell has three settings:
- `RUN_MODELS = False` (default): the notebook reads my saved model outputs and recomputes everything else. This takes a few minutes and needs no GPU or model download.
- `RUN_MODELS = True`: runs the models, but only for outputs that aren't saved yet.
- `OVERWRITE = False`: saved outputs are never replaced.

`DEVICE` is picked automatically (`cuda`, `mps` or `cpu`). I also added two safety checks: the test runs won't start without my frozen labels, and section 3.8 stops with an error if the raw file gives a different dev/test sample from the saved one.

## How to run it
Run these commands from this folder (the one with this README).

1. **Set up Python 3.12** and install the packages:
   ```bash
   python3.12 -m venv .venv
   ```
   ```bash
   .venv/bin/pip install -r requirements.txt
   ```
2. **Data.** Nothing to download: the NHTSA file is already in `data/raw/` (218,452 rows). It's important to use this exact copy. NHTSA keeps adding new complaints to the public file, so a newer download would give a different dev/test sample, and the notebook would stop at section 3.8.
3. **Run the notebook** with my saved outputs (no GPU needed):
   ```bash
   cd notebooks && ../.venv/bin/jupyter nbconvert --to notebook --execute --inplace b2133_project.ipynb
   ```
   You can also open it with `.venv/bin/jupyter lab` and run all cells. It has to run from inside `notebooks/`, because the paths are relative to that folder.
4. **To rerun the models**, download them first (about 4.5 GB each, pinned to the versions I used):
   ```bash
   .venv/bin/hf download Valen-Team/Valen-Decision-1.5-2B --revision 1b890606578ba0f40bb70ed46891ab65f778e76d
   ```
   ```bash
   .venv/bin/hf download Qwen/Qwen3.5-2B --revision 15852e8c16360a2fea060d615a32b45270f8a8fc
   ```
5. **Rerun the main experiment** (section 9). Move my saved test outputs out of the way, so the notebook doesn't skip them:
   ```bash
   mkdir -p outputs/saved_main && mv outputs/valen_*.jsonl outputs/qwen_*.jsonl outputs/saved_main/
   ```
   Then set `RUN_MODELS = True` in the first code cell and run the notebook as in step 3. Only section 9 runs the models; everything else is still saved and gets skipped. The new results can be compared with my saved notebook, or with my old outputs in `outputs/saved_main/`.
   - Valen and Qwen without thinking are deterministic.
   - Qwen with thinking samples with a fixed seed, so it only gives exactly the same text on the same hardware and software.

**Hardware and runtimes (on my M4 Max):**
- Each 2B model needs about 5 GB of GPU memory.
- Section 9 takes:
  - Valen: about 1 minute.
  - Qwen without thinking: about 2 minutes.
  - Qwen with thinking: about 1.7 hours.
- The 9B versions are `Valen-Team/Valen-Decision-1.5-9B` @ `5a512117ebc0f2b69f311becfcf47cdef8abf568` and `Qwen/Qwen3.5-9B` @ `c202236235762e1c871ad0ccb60c8ee5ba337b9a`.
- I only tested on MPS. The code also picks CUDA automatically, but I didn't try it. Qwen loads in bfloat16, which needs a recent NVIDIA GPU (Ampere or newer).
