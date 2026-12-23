# CI Failure Triage

Paste a failing CI build log and get a failure category, the log lines that support it, and a suggested next step.
Three classifiers are compared on hand-labelled real logs: hand-written rules, a small ML model, and an LLM
shown similar past failures (retrieval-augmented generation).

**Try it:** _link coming soon_ <!-- TODO: add the deployed demo URL -->

<!-- TODO: add a demo GIF here, e.g. ![demo](docs/demo.gif) -->
_Demo GIF: coming soon._

## Where it stands

| Part | Status |
|---|---|
| Rules (Phase 1) | Done. Used by the demo and the API. |
| Real logs (Phase 2) | 165 failed-job logs collected from 11 open-source projects; **37 labelled by hand** (target ~150). |
| ML model (Phase 3) | Done. TF-IDF + logistic regression. Shown in the demo next to the rules. |
| LLM + retrieval (Phase 4) | Code and tests done (no requests sent in tests). **Not run on real logs yet.** |

### Early results (37 labelled logs)

| Classifier | Correct | Accuracy |
|---|---|---|
| Hand-written rules | 9 of 37 | 24% |
| ML model | 24 of 37 | 65% |

How these were measured: the ML model was scored with 5-fold cross-validation grouped by workflow run
(`StratifiedGroupKFold`), so no log was predicted by a model trained on a log from the same run.
The rules were written from the synthetic samples and never tuned on these logs.

Read these as **early numbers**: 37 logs from 7 projects is a small sample, the classes are
imbalanced (lint/format 11, network/infra 9, test failure 7, compile/build 5, dependency install 4,
unknown 1; no timeout/flaky or config/permissions yet), and they are not from the frozen test split,
which will be made once ~150 logs are labelled. The demo computes them live from
`data/labels/labels.csv` (`app/real_logs.py`).

## What the demo shows

- **Paste a log:** the rules give a category, a confidence score, the evidence lines and a next step;
  the ML model (trained on all labelled real logs) gives its own category and probability next to it.
- **Real failures:** a table of the hand-labelled real logs with the human label, the rules' answer
  and the ML model's cross-validated answer, a scoreboard, a filter (all / ML right, rules wrong /
  rules right, ML wrong / both wrong) and a *Try it* button that loads the log into the text box.
  Each row links to the original GitHub run.
- The LLM + retrieval version is not in the demo; it is evaluated offline (`evals/run_llm_eval.py`).

## What Phase 1 (the rules) does

- Cleans a pasted log: strips ANSI colour codes, normalises line endings, enforces a 200 KB limit.
- Classifies it into one of 8 categories with transparent regex rules:
  `dependency_install`, `test_failure`, `compile_build_error`, `lint_format`,
  `timeout_flaky`, `network_infra`, `config_permissions`, `unknown`.
- Returns the category, a heuristic confidence score, the matching **evidence lines with line numbers**,
  the **names of the rules that fired**, and a short suggested next step.
- Serves a one-page demo (`/demo`) and a small JSON API.

## What the rules do NOT do

- **No AI inside the rules.** Every rules answer comes from the regex rules in `triage/rules.py`
  (the ML model and the LLM are separate classifiers, see below).
- **Only early accuracy numbers** (24% on 37 real logs, see above). The confidence score is a simple
  heuristic (formula in `triage/rules.py`), not a calibrated probability.
- **Synthetic samples only.** The 16 logs in `data/samples/` are hand-written to look like CI output.
  They are for the demo and unit tests only, **not evaluation data**. The rules and the samples were
  written together, so the tests passing on them says nothing about real-world accuracy.
- It does not read logs from GitHub by itself, and it does not fix anything. It only suggests a next step.

## What Phase 2 adds

Phase 2 adds **tools** for building a real evaluation set. The tools are unit-tested (with a
mocked GitHub API). Labelling is in progress (37 of ~150): no dev/test split has been made yet,
so the only numbers so far are the early cross-validated ones above.

- **Collector** (`collect/fetch_failed_logs.py`): downloads only the *failed jobs'* logs from
  failed GitHub Actions runs, saves the full job log plus the failed step's section, and records
  each job in `data/raw/manifest.csv`.
- **Labelling helper** (`tools/label.py`): shows one log at a time (failed-step section with line
  numbers) and asks for a category 1-8. It deliberately does **not** show the classifier's guess,
  so the labels are not biased by it. Progress is saved after every answer.
- **Labelling guide** (`data/labels/LABELING_GUIDE.md`): rules for consistent labels, when to skip,
  common traps, and the ambiguous cases decided so far.
- **Dev/test split** (`evals/make_split.py`): a stratified, reproducible ~2/3 dev, ~1/3 test split.
  The test set is meant to stay frozen: rules are tuned on dev only.
- **Evaluation** (`evals/run_baseline_eval.py --split dev|test|all`): prints and saves a report to
  `evals/results/baseline_<split>.md`, including the misclassified files.
- **Real-log handling:** GitHub timestamps and byte-order marks are stripped, and logs over 200 KB
  are evaluated on their failed-step section only (the report says which ones).

### First batch: what labelling 25 real logs showed

I reviewed the first 25 failed-job logs (from three public Python projects) by hand:
**9 labelled, 16 skipped**. The skipped ones were 7 *summary jobs* (jobs such as `check` or
`alls-green` that only report "another job failed") and 9 *near-duplicates* (one run testing
the same code on many platforms, all failing for the same reason). So most raw logs were noise
for an evaluation set: collecting more of them the same way would mostly add duplicates.
Nine labels are far too few to measure anything, and they are not a representative sample.
The decisions made while labelling are recorded in `data/labels/LABELING_GUIDE.md`.

### Collector v2: what changed because of that

- **Summary jobs are skipped** (job name `check` or containing `alls-green`, or a log whose only
  failure is the `re-actors/alls-green` step) and don't count towards `--limit`.
- **`--max-per-run N`** (default 1): only the first N failed jobs of each run are saved.
- **Error signature** (`triage/signature.py`): the main error line of the failed step, with
  numbers, paths, IDs, hex addresses and test parameters replaced by placeholders. It is stored
  in the manifest (`error_signature` column).
- **Labelling helper:** warns `LIKELY DUPLICATE of <file>` when a log's signature matches one
  already labelled or skipped (you still decide), shows a `KEY LINES` block of error-looking
  lines (ignoring pytest's warnings summary), and prints a summary when you quit.

These are heuristics written from 25 logs; they will miss some duplicates and may flag a few
logs that only look alike (e.g. two different tests that both fail with `assert 2 == 4`).

## Run locally

Requires Python 3.12.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# macOS/Linux:         source .venv/bin/activate
pip install -r requirements.txt

pytest                                   # run the tests (177)
uvicorn app.main:app --reload            # start the server
```

On Windows without activating the venv:

```powershell
.venv\Scripts\python.exe -m uvicorn app.main:app --port 8000
```

Then open <http://127.0.0.1:8000/demo>. API docs are at <http://127.0.0.1:8000/docs>.

## Run with Docker

```bash
docker build -t ci-failure-triage .
docker run --rm -p 8000:8000 ci-failure-triage
# or choose another port:  docker run --rm -e PORT=9000 -p 9000:9000 ci-failure-triage
```

The image runs as a non-root user and has a `HEALTHCHECK` that calls `/health`.

## API

| Method | Path              | What it does                                                                   |
|--------|-------------------|--------------------------------------------------------------------------------|
| POST   | `/triage`         | Body `{"log": "<text>"}`. Returns category, confidence, evidence, rules fired, next step, and `ml` (the ML model's category and probability, or `null` if there are too few labels). |
| GET    | `/health`         | Always `200` with `{"status": "ok", "model": "rule-based v0"}`.                |
| GET    | `/categories`     | The 8 categories with descriptions and next steps.                             |
| GET    | `/samples`        | Names and expected categories of the synthetic samples.                        |
| GET    | `/samples/{name}` | One synthetic sample log. Only names from `data/samples/index.json` are allowed. |
| GET    | `/real-logs`      | The hand-labelled real logs with human label, rules and cross-validated ML answers, plus the scores. |
| GET    | `/real-logs/{id}` | The failed-step text of one labelled real log.                                  |
| GET    | `/demo`           | The one-page demo.                                                              |

Errors are always JSON like `{"error": "..."}`:
`400` for an empty, non-text or malformed body, `413` for a log over 200 KB, `404` for an unknown sample.

Example:

```bash
curl -X POST http://127.0.0.1:8000/triage \
  -H "Content-Type: application/json" \
  -d '{"log": "curl: (6) Could not resolve host: example.org"}'
```

## How the rules work

Each rule in `triage/rules.py` has a name, a category, a regex and a weight
(1 = generic hint, 2 = fairly specific, 3 = very specific). A rule fires if it matches
at least one line, and counts once toward its category's score. The highest score wins;
ties go to the category whose first match appears earliest in the log.

```
strength   = min(0.95, 0.25 + 0.1 * winning_score)
share      = winning_score / total_score_of_all_categories
confidence = strength * share
```

If no rule fires, the answer is `unknown` with confidence `0.1`.
To add a rule, append one `Rule(...)` line to `RULES` and add a test for it.

## Collecting and labelling real logs (Phase 2)

`collect/fetch_failed_logs.py` looks at recent failed GitHub Actions runs of one repository and
downloads the logs of the **failed jobs** only. For each job it saves:

- `data/raw/<owner>__<repo>/<run_id>_<job_id>.log`: the full job log, exactly as downloaded
- `data/raw/<owner>__<repo>/<run_id>_<job_id>.failed_step.log`: the failed step plus 50 lines before it

and appends a row to `data/raw/manifest.csv`
(`repo, run_id, url, date, job_id, job_name, failed_step, html_url, size_bytes, error_signature`).
A manifest from the first version (without `error_signature`) is upgraded automatically.

- `--limit N` (default 5): maximum number of *new* job logs. Jobs already downloaded are skipped.
- `--max-per-run N` (default 1): maximum failed jobs saved from one workflow run.
- Summary jobs are skipped and don't count towards either limit.

It reads a token from the `GITHUB_TOKEN` environment variable (see `.env.example`) and never prints it.

```bash
python collect/fetch_failed_logs.py owner/repo --limit 5 --max-per-run 1   # 1. collect
python tools/label.py                                     # 2. label by hand (resumable)
python evals/make_split.py                                # 3. make the dev/test split once
python evals/run_baseline_eval.py                         # 4. evaluate on dev
```

The failed-step section is found with a simple heuristic (first `##[error]` line, back to the
step header before it); see `triage/sections.py`. If a log has no `##[error]` line, the last
200 lines are used instead.

Please follow these rules:

- **Only use logs from public repositories.**
- **Keep raw logs out of git.** `data/raw/` is git-ignored.
- **Check each repository's licence** before committing any excerpt of its logs.

## Evaluation

`evals/run_baseline_eval.py` reads `data/labels/labels.csv` and `data/labels/split.csv`, and prints
accuracy, per-category precision/recall/support and a confusion matrix. It also writes them, with the
list of misclassified files, to `evals/results/baseline_<split>.md`.

- `--split dev` (default): use this while improving rules.
- `--split test`: the held-out set; it prints a reminder not to tune rules on these results.
- `--split all`: every labelled log, ignoring the split.

**No split-based results yet:** 37 logs are labelled and no split has been made. The early
numbers at the top come from the demo's grouped cross-validation over all 37.
See `data/labels/README.md` for the format.

### Rules vs ML model (Phase 3)

`triage/ml.py` is a small scikit-learn model: it reads the failed step's section of the log,
normalises it like the duplicate detector (paths, URLs, IDs and numbers become placeholders,
lines are cut to 1,000 characters), and classifies it with TF-IDF (words + bigrams) and
logistic regression (`class_weight="balanced"`).

`evals/run_ml_eval.py` scores the model and the rules **on exactly the same logs** and writes
`evals/results/ml_<split>.md`, listing every log where either one is wrong.

- `--split dev` (default): k-fold stratified cross-validation inside the dev split, so every dev
  log is predicted by a model that never saw it.
- `--split test`: one model is trained on all dev logs and predicts each test log once.
- There is deliberately no `--split all`, because that would mean training on test logs.

**No split-based results yet** for the same reason as above (early number: 65% on 37 logs, see the
top). With ~150 labels the model will still be trained on only ~100 logs, so expect its number to
move a lot as labels are added.

### LLM + retrieval (Phase 4, code only)

`triage/llm.py` sends the failed step of a log (with line numbers, end kept if it is long) to
Claude and asks for a structured answer: one of the 8 categories, the line that caused the
failure, a short explanation and a suggested fix. The system prompt carries the labelling rules
from `LABELING_GUIDE.md`, and logs are treated as data, never as instructions.

`triage/retrieval.py` finds the most similar **labelled dev logs** (TF-IDF cosine similarity over
the same normalised text the ML model uses) and shows up to 3 of them to Claude as worked
examples, with the labeller's notes. TF-IDF needs no extra service, so runs are reproducible;
swapping in embeddings later is a one-class change and can be compared with `--k`.

`evals/run_llm_eval.py` scores rules, ML model and LLM **on the same logs** and writes
`evals/results/llm_<split>.md`, including the LLM's cause line for every log it got wrong.

- Retrieved examples come only from dev logs, and never from the log's own workflow run.
- `--k 0` turns retrieval off, to measure what the examples are worth.
- `--limit N` tries the first N logs only. Before sending anything the script prints how many
  requests it will make and a rough price, and asks for confirmation (`--yes` skips the question).
- Answers are cached in `evals/cache/llm/` (git-ignored, it contains log excerpts), so a re-run
  only pays for new requests.
- Default model `claude-opus-5-5` at effort `low`; change with `--model` / `--effort` or the
  `CI_TRIAGE_LLM_MODEL` / `CI_TRIAGE_LLM_EFFORT` environment variables. Needs `ANTHROPIC_API_KEY`
  (see `.env.example`).

**No results yet**: like Phase 3, it waits for ~150 labels and the frozen split.

## Folder map

```
triage/            core logic (no web code)
  categories.py      the 8 categories, descriptions, next steps
  clean.py           ANSI/timestamp stripping, line endings, size limit, interesting lines
  rules.py           data-driven regex rules + classifier + confidence formula
  sections.py        find the failed step's section in a GitHub Actions job log
  signature.py       normalised "error signature" used to spot near-duplicate logs
  ml.py              Phase 3 model: TF-IDF + logistic regression over the failed step
  retrieval.py       Phase 4: find similar labelled dev logs to show as examples
  llm.py             Phase 4: classify with Claude (structured answer, cached on disk)
  schemas.py         pydantic request/response models
app/
  main.py            FastAPI app and endpoints
  real_logs.py       loads labelled real logs for the demo; cross-validated ML answers per log
  static/demo.html   one-page demo (plain HTML/CSS/JS, no frameworks)
collect/
  fetch_failed_logs.py   download failed jobs' logs from GitHub (Phase 2 data)
tools/
  label.py           command-line labelling helper (key lines, duplicate hints; never the classifier's guess)
data/
  samples/           16 SYNTHETIC logs + index.json (demo/tests only)
  labels/            README, LABELING_GUIDE.md, labels.csv, skipped.txt (split.csv once made)
  raw/               downloaded real logs + manifest.csv (git-ignored)
evals/
  make_split.py          stratified dev/test split (fixed seed, refuses to overwrite)
  run_baseline_eval.py   accuracy / precision / recall / confusion matrix, per split
  run_ml_eval.py         rules vs ML model on the same logs (dev: cross-validated; test: trained on dev)
  run_llm_eval.py        rules vs ML vs LLM + retrieval on the same logs (asks before spending)
  cache/llm/             cached LLM answers (git-ignored)
  results/               Markdown reports written by the eval (created when it runs)
tests/               pytest tests
.github/workflows/ci.yml   runs pytest on push and pull request
Dockerfile, .dockerignore, requirements.txt, .env.example
```

## Roadmap

- **Phase 1 (done):** rule-based baseline, API, demo, tests, CI.
- **Phase 2 (tools done, labelling in progress: 37 of ~150):** collect and hand-label about 150 real CI logs from
  public repos, with a held-out test set, then report the rule-based baseline's dev/test results.
- **Phase 3 (done, early results):** TF-IDF + logistic regression model, shown in the demo, and an
  evaluation script comparing it with the rules on the same logs. Early result: 65% vs 24% on 37 logs;
  split-based results come once Phase 2's labels and split exist.
- **Phase 4 (code done, waiting for labels):** LLM + retrieval (similar labelled past failures shown
  as examples), compared against Phases 1 and 3 on the same logs.
- **Phase 5:** LangGraph agent, with the evaluation running in CI.

## Licence

MIT, see [LICENSE](LICENSE).
