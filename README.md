# HealthTrack AI - Patient Symptom Checker

A web app where a patient enters their symptoms and gets a ranked list of possible conditions with
confidence scores, the symptoms behind each one, which kind of doctor to see and how soon, and an
urgent-care warning when a dangerous combination is entered. Results can be saved, exported and
queried through a JSON API.

It is a **fictional demo trained on synthetic data. It is not medical advice.**

- **Stack:** Python 3.10+, Flask, scikit-learn, SQLite, pytest, ruff
- **No external services or API keys needed.** An optional AI-generated summary turns on only if
  you set `ANTHROPIC_API_KEY`.

| Symptom form | Results |
|---|---|
| ![Symptom form with three numbered steps](docs/images/home.png) | ![Results with the top match, follow-up questions and who to see](docs/images/results.png) |

**More detail:** [User guide](docs/USER_GUIDE.md) · [Architecture](docs/ARCHITECTURE.md) · [All decisions and trade-offs](docs/DECISIONS.md) ·
[JSON API](docs/API.md) · [Testing](docs/TESTING.md) · [Model card](docs/MODEL_CARD.md) ·
[Datasheet](docs/DATASHEET.md)

## Quick start

```bash
git clone https://github.com/MADDALAGAYATHRI/Aiden_ai_Patient_Symptom_Checker.git
cd Aiden_ai_Patient_Symptom_Checker
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python -m healthtrack.app                             # http://127.0.0.1:5000
```

On macOS port 5000 is often taken by AirPlay Receiver. Use another port:

```bash
flask --app "healthtrack.app:create_app" run --port 5050   # http://127.0.0.1:5050
```

The model trains automatically on first launch if `models/symptom_model.joblib` is missing (about a
second). To train it explicitly and print the evaluation: `python -m healthtrack.ml.training`.

**Tests and lint:**

```bash
pip install -r requirements-dev.txt                   # pytest, hypothesis, ruff
python -m pytest                                      # 662 tests; 1 skips without requirements-ai.txt
ruff check . && ruff format --check .
```

| File | Contains |
|---|---|
| `requirements.txt` | What the app needs to run: Flask, scikit-learn, pandas, numpy, joblib, gunicorn |
| `requirements-dev.txt` | Development only: pytest, hypothesis, ruff |
| `requirements-ai.txt` | Optional: `anthropic`, for the AI summary |

`make install`, `make run`, `make test`, `make lint` and `make train` do the same on macOS/Linux
(`make help` lists them all). A `Dockerfile` runs the app with gunicorn as an unprivileged user;
pass `SECRET_KEY` at run time. Optional settings (`SECRET_KEY`, `DB_PATH`, `RETENTION_DAYS`,
`ANTHROPIC_API_KEY`, `EVENT_LOG=0`) are read from the environment; see
[Architecture](docs/ARCHITECTURE.md).

## How to use the app

1. **Enter symptoms** separated by commas, or pick them from the list. Everyday words ("tummy ache",
   "throwing up") are understood, and so is "no fever but chills". A typo such as "hedache" gets a
   suggested correction. Anything negated or corrected appears on an **Is this what you meant?**
   page, and nothing is checked until you confirm it.
2. **Say how bad it feels** (optional), and optionally how long, how it started, a 1-10 score and an
   age group. These can only make the advice **more** cautious, never less.
3. **Check symptoms.** The results page ranks conditions with confidence bars and says which of your
   symptoms drove each one. The **Who to see** card names the kind of doctor and how soon.
4. **Narrow it down.** When the top matches are close, up to three yes/no questions separate them.
   Try `fever, cough` (Influenza 48% vs COVID-19 45%): *Yes* to chills gives Influenza 97%, while
   *No* makes COVID-19 the top match.
5. **Urgent combinations** (try `chest pain, shortness of breath`) show a red **Get urgent medical
   help** banner, whatever the model predicts.
6. **Save, print or export.** Saved results are private to your browser, expire after 30 days, can be
   filtered, exported as CSV or JSON, and grouped into a day-by-day **Diary**.
7. **How the model works** (`/model`) shows the model comparison, per-condition metrics, a confusion
   matrix and a reliability table.

Every feature, with more inputs to try, is in the [user guide](docs/USER_GUIDE.md).

![Urgent banner above the results](docs/images/urgent.png)

## Requirements coverage

| Brief requirement | Priority | How it is met |
|---|---|---|
| Symptom input form, at least one symptom required | Must | `templates/index.html`; validation in `healthtrack/symptoms.py`: an empty entry shows an error linked to the field, and words the model doesn't know are reported, not silently dropped |
| ML model on a mock dataset of symptoms and conditions | Must | Seeded generator `scripts/generate_dataset.py` (3,000 rows, 50 symptoms, 15 conditions); training and model comparison in `healthtrack/ml/` |
| Results page with conditions, confidence scores and a save option | Should | `templates/results.html`, `_predictions.html`; saving in `healthtrack/storage.py` (SQLite) |
| Graceful handling when no prediction can be made | Should | Nothing recognised, too uncertain (best match under 20%), or an unusual combination each show an explanation and next steps instead of a ranking (`ml/model.py`, `service.py`); the API returns 422 |
| README: how to run, model training, how to use | Could | This file, plus `models/metrics.json` and the `/model` page |

Beyond the brief: explanations per condition, follow-up questions, rule-based red flags, "who to
see", calibrated scores, negation and typo handling, a symptom diary, a JSON API with rate limiting,
a privacy page with delete-all, and an optional AI summary. Each is listed with its file in
[Architecture](docs/ARCHITECTURE.md).

## Model training and evaluation

**Data.** `scripts/generate_dataset.py` gives each of 15 conditions a symptom probability profile
(for example Influenza: fever 0.9, body aches 0.85, ...) and samples 200 synthetic patients per
condition with a fixed seed, plus 3% noise. Each row is a binary vector over 50 symptoms and a
label. See the [datasheet](docs/DATASHEET.md).

**Candidates and selection.** `MultinomialNB`, `BernoulliNB` and `LogisticRegression` are trained on
a stratified 80/20 split and tested twice: on the test rows as generated (**full**), and with each
symptom hidden with probability 0.3 (**partial**), because real patients list only some of their
symptoms. The model with the **lowest log loss under partial reporting** wins, then is refit on all
the data.

| Model | Scenario | Accuracy | Top-3 | Log loss |
|---|---|---|---|---|
| **MultinomialNB (selected)** | full | 0.930 | 0.990 | 0.225 |
| **MultinomialNB (selected)** | partial | 0.805 | 0.938 | 0.587 |
| BernoulliNB | full | 0.953 | 1.000 | 0.152 |
| BernoulliNB | partial | 0.792 | 0.940 | 0.673 |
| LogisticRegression | full | 0.923 | 0.997 | 0.217 |
| LogisticRegression | partial | 0.770 | 0.932 | 0.683 |

BernoulliNB is best on complete data, but it treats every symptom you did *not* mention as evidence
that you don't have it. That is wrong for a symptom checker and it loses under partial reporting.
MultinomialNB uses only the symptoms entered.

**Calibration.** Scores are rescaled by temperature scaling (T = 0.83), fitted on out-of-fold
predictions and kept only because it lowers log loss on held-out data (0.587 to 0.576; expected
calibration error 0.047 to 0.023). Per-condition precision, recall and F1 are recorded too: macro F1
is 0.93 (full) and 0.80 (partial), and the weakest condition is Hypertension (F1 0.48, partial), which
has no strong signature symptom. Everything is written to `models/metrics.json` and shown on `/model`.

## Key decisions and trade-offs

The full reasoning for these and about 20 more is in [docs/DECISIONS.md](docs/DECISIONS.md).

- **Naive Bayes over something heavier.** The data is small, binary and synthetic. Naive Bayes is fast,
  needs no tuning, and its scores can be explained exactly: "Mostly because of" uses each symptom's
  log-likelihood ratio from the model itself, with no extra explainer library. The cost: it assumes
  symptoms are independent, so a score means "matches this profile closely", not "the chance you are
  ill". The results page says so.
- **Safety rules beside the model, not inside it.** The model only measures similarity and has no
  class for emergencies (`chest pain, shortness of breath` ranks Hypertension first). A small list of
  red-flag rules in `safety.py` runs **before** the model, so the urgent banner shows even if prediction
  fails. Extra details and age can only **raise** the care level, and "self-care" appears only if the
  user chose Mild and nothing raised it. All rules are illustrative, not clinical.
- **Under-triage as the safety metric.** 55 hand-written cases run through the same code as the app.
  Being too relaxed with an emergency is scored separately from being too cautious with a cold. The
  first run found 5 under-triaged cases; I fixed the rules, not the cases. (I wrote the cases knowing
  the rules, so this is a regression guard, not clinical validation.)
- **Refuse rather than guess.** No recognised symptoms, a best match under 20%, or an unusual
  combination returns an explanation instead of a misleading ranking.
- **Thin routes, one service.** The web form and the JSON API both call `service.run_check`, so
  validation, safety rules and predictions cannot drift apart. Parsing has no ML imports and the
  model knows nothing about Flask, so each layer is tested on its own.
- **Never trust the browser.** Saving and the AI summary re-validate and re-predict from the symptom
  text on the server. Scores sent by the browser are never stored.
- **The optional AI summary cannot change any decision.** It only rewords the finished result. It runs
  only when the user clicks, sends only symptom names and the model's output, and a summary that names a
  condition outside the result is thrown away.
- **Works without JavaScript.** The symptom picker, filters and examples enhance plain HTML forms. The
  strict Content Security Policy forbids inline scripts and styles.

## Testing

662 tests, run in CI with lint on Python 3.10 and 3.12 for every push. They cover input parsing, the
model and its thresholds, every red-flag and care-level rule, the 55 triage cases, every page and API
status code, CSRF and security headers, owner-scoped storage and expiry, an accessibility audit of 15
page states with WCAG colour-contrast checks, property-based tests (which found a real under-triage
bug) and a load test of the rate limiter. The breakdown by file is in [docs/TESTING.md](docs/TESTING.md).

## Security

- Input is whitelisted (letters, spaces, hyphens), capped at 500 characters and 15 symptoms, and
  requests are capped at 16 KB.
- All SQL is parameterised and templates auto-escape output. CSV exports neutralise spreadsheet
  formulas.
- Every form has a CSRF token, and a request with no session is rejected. The JSON API accepts only `application/json` and is rate-limited per
  IP. Every response sets a strict CSP and other security headers.
- No secrets in the repo or the Docker image: `SECRET_KEY` and `ANTHROPIC_API_KEY` come from the
  environment, and tests never call the network.
- Saved results belong to a random anonymous session id and expire after 30 days. Another browser
  cannot read or delete them, even by guessing ids. Authentication was out of scope.

## Limitations

- **Synthetic data.** The model reflects the profiles written into the generator, not real
  epidemiology, and the calibration describes that generator, not real patients.
- **Small vocabulary.** 50 symptoms and 15 conditions; anything else is reported as unrecognised.
- **Illustrative rules.** The red-flag rules, thresholds and specialist mapping are not clinically
  validated.
- **Not verified:** the Docker build (Docker was not installed), the AI summary with a real API key,
  other browsers, and screen readers.

## AI usage

**Tool:** Claude Code (Anthropic's coding assistant), in VS Code.

**What it touched:**
- **First version:** first drafts of the code, tests and documentation, built in stages: model and
  dataset, web app, safety rules, privacy, calibration, then the extras.
- **This revision:** splitting the requirements files, adding ruff lint and formatting to CI, the UI
  redesign (templates and stylesheet), readable dates on saved results, and restructuring this README
  into a short summary with the detail moved to `docs/`.

**What I set and decided:** the scope, and the core safety rule that extra input may only raise the
care level, never lower it. I reviewed each stage before it was committed.

**What was verified, and what changed as a result:**
- The full test suite and lint before every commit, and CI on GitHub for every push. CI caught a test
  that only passed locally because the optional `anthropic` package happened to be installed. It was
  fixed to skip without the package, with a new test for that case.
- The vignette evaluation and property-based tests found under-triage bugs in the first version. The
  rules were fixed, not the tests.
- The redesign was checked page by page in headless Chrome screenshots at desktop and phone width.
  That caught overlapping step numbers on the home page and wrapping onset buttons, both fixed before
  committing. The accessibility and contrast tests had to keep passing.
- A final audit before submitting: a fresh clone following this README, 35 end-to-end checks against
  the running app, every number in this file compared with `models/metrics.json`, and an independent
  AI code review whose findings were each reproduced before being fixed. It found four bugs, all fixed
  with regression tests: a saved result could differ from the ranking shown, "chest pain and shortness
  of breath" (joined with "and" instead of a comma) lost its urgent warning, a form post with no
  session passed the CSRF check, and follow-up questions were offered at the 15-symptom limit.
- Not verified: the items under Limitations.
