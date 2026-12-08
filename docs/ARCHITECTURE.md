# Architecture

[README](../README.md) · [Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [User guide](USER_GUIDE.md) · [API](API.md) · [Testing](TESTING.md) · [Model card](MODEL_CARD.md) · [Datasheet](DATASHEET.md)

## Features and where they live

| Requirement | Priority | Where |
|---|---|---|
| Symptom form, at least one symptom required | Must | `healthtrack/symptoms.py`, `templates/index.html` |
| ML model on a mock symptom/condition dataset | Must | `scripts/generate_dataset.py`, `healthtrack/ml/` |
| Results page with confidence scores and save option | Should | `templates/results.html`, `templates/_predictions.html`, `healthtrack/storage.py` |
| Graceful handling when no prediction can be made | Should | `healthtrack/ml/model.py` (`PredictionError`), `service.py` |
| README and documented training process | Could | `README.md`, `models/metrics.json`, `/model` page, `docs/` |
| Extra: why each condition was suggested | - | `SymptomModel.explain` in `ml/model.py` |
| Extra: adaptive follow-up questions | - | `healthtrack/followup.py` |
| Extra: red-flag urgent-care rules beside the model | - | `healthtrack/safety.py` |
| Extra: severity, duration, onset and "which doctor to see" | - | `referrals.py`, `context.py`, `safety.py` (`ContextRule`) |
| Extra: vignette safety evaluation (under-triage metric) | - | `vignettes.py`, `scripts/evaluate_vignettes.py`, `tests/vignettes.json` |
| Extra: per-session ownership, expiry, privacy page | - | `storage.py`, `privacy.py`, `templates/privacy.html` |
| Extra: calibration, unusual-combination guard, reliability chart | - | `ml/calibration.py`, `templates/model.html` |
| Extra: negation and typo handling with a confirm step | - | `interpret.py`, `templates/confirm.html` |
| Extra: age group as a safety escalator and plausibility filter | - | `context.py`, `safety.py` |
| Extra: symptom diary (named episodes, day-by-day timeline) | - | `diary.py`, `templates/timeline.html` |
| Extra: illustrative FHIR R4-shaped export | - | `fhir.py` |
| Extra: accessibility audit tests | - | `tests/a11y.py`, `tests/test_accessibility.py` |
| Extra: property-based tests, load test | - | `tests/test_properties.py`, `scripts/load_test_api.py` |
| Extra: structured logs without symptom text, model version | - | `events.py`, `ml/training.py` |
| Extra: datasheet, model card, OpenAPI description | - | `docs/DATASHEET.md`, `docs/MODEL_CARD.md`, `healthtrack/openapi.json` |
| Extra: cross-check of profiles against DDXPlus | - | `scripts/crosscheck_ddxplus.py`, `docs/CROSSCHECK_DDXPLUS.md` |
| Extra: model insights page and model card | - | `ml/evaluation.py`, `insights.py`, `templates/model.html` |
| Extra: saved-result detail, filter, CSV/JSON export | - | `saved_results.py`, `templates/saved_detail.html` |
| Extra: JSON API with per-IP rate limiting | - | `api.py`, `ratelimit.py` |
| Extra: optional AI-generated summary (GenAI) | - | `llm_explainer.py` |
| Extra: Docker, CI, Makefile | - | `Dockerfile`, `.github/workflows/tests.yml`, `Makefile` |

## Project layout

```
healthtrack/
  app.py            Flask factory, thin routes, CSRF, security headers
  service.py        Glue: parse -> red flags -> predict -> explain -> follow-ups
  symptoms.py       Parsing, normalisation, synonyms, validation (no ML imports)
  safety.py         Red-flag rules and duration/onset/score rules, as data, independent of the model
  context.py        Validated optional duration, onset, 1-10 severity score and age group
  interpret.py      Negation and typo reading with explicit confirmation (no ML imports)
  diary.py          Episode names and the day-by-day timeline
  fhir.py           Illustrative FHIR R4-shaped export and a structure check
  events.py         Structured JSON log events that cannot contain user text
  openapi.json      OpenAPI description of the JSON API (served at /api/openapi.json)
  referrals.py      Severity, which specialist to see and how soon (data tables + one function)
  followup.py       Picks distinguishing yes/no questions; folds answers into the form
  insights.py       Shapes models/metrics.json for the /model page (colour levels, sorting)
  saved_results.py  Filter saved results; JSON/CSV export with formula-injection guard
  api.py            Blueprint for POST /api/predict (reuses service.run_check)
  ratelimit.py      In-memory sliding-window rate limiter, per client IP
  llm_explainer.py  Optional AI summary (Anthropic), off unless ANTHROPIC_API_KEY is set
  storage.py        SQLite store for saved results: per-owner, expiry, migration (parameterised)
  privacy.py        Anonymous session id and retention setting
  vignettes.py      Runs hand-written cases through the service; accuracy, under-/over-triage
  ml/model.py       SymptomModel: vectorise, predict, explain, calibration, unusual guard, save/load
  ml/calibration.py Temperature scaling, ECE, reliability table, unusual-combination score
  ml/training.py    Train, compare candidates, evaluate, write metrics report
  ml/evaluation.py  Per-condition precision/recall/F1 and confusion matrix
  templates/, static/   Jinja templates (shared _predictions.html partial), one stylesheet, one script
scripts/generate_dataset.py   Seeded synthetic dataset generator
scripts/evaluate_vignettes.py Triage evaluation report (exit code 1 on any under-triage)
data/symptom_data.csv         Generated dataset (3,000 rows, 50 symptoms, 15 conditions)
models/metrics.json           Evaluation report from the last training run
tests/                        656 tests (+ vignettes.json)
scripts/build_docs.py         Generates docs/DATASHEET.md and docs/MODEL_CARD.md (a test fails if they drift)
scripts/load_test_api.py      Short stdlib load test for the API
docs/                         ARCHITECTURE, DECISIONS, API, TESTING, DATASHEET, MODEL_CARD, CROSSCHECK_DDXPLUS
requirements-dev.txt          Development only: pytest, hypothesis, ruff
requirements-ai.txt           Optional: anthropic, for the AI summary
Dockerfile, Makefile, .github/workflows/tests.yml
```

### How a request flows

```
POST /check  (app.py: CSRF, thin route)        POST /api/predict  (api.py: rate limit, JSON only)
   |                                               |
   v                                               |
interpret.interpret     negation / typos -> confirm page first |
followup.apply_answer   fold a Yes/No answer       |
   |                                               |
   v                                               v
service.run_check  <-------------------------------'
   |-- symptoms.parse_symptoms     validate, normalise, split known / unknown
   |-- safety.check_red_flags      urgent rules (runs first, never depends on the model)
   |-- safety.check_context_rules  duration / onset / score rules (can only raise the level)
   |-- SymptomModel.predict        calibrated ranking, or "no prediction" / "unusual combination"
   |-- SymptomModel.explain        top supporting symptoms per condition
   |-- followup.suggest_followups  questions that separate the top 3
   '-- referrals.recommend         which specialist, how soon; raised by the context rules (max, never lower)
   |
   v
results.html  or  JSON
   |
   '-- POST /summary (on demand) -> llm_explainer.summarize(result)  -> labelled AI summary, or nothing
```

Dependencies only point downwards: `symptoms.py` and `safety.py` import nothing from the
ML layer, `ml/` knows nothing about Flask, and the web routes and the API both go through
`service.run_check`, so validation, safety rules and predictions cannot drift apart. The LLM
only ever sees the finished `CheckResult`; it cannot change the prediction.

## Configuration

All optional, read from the environment:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Signs the session (CSRF token). A random key is generated per process if unset. |
| `DB_PATH`, `MODEL_PATH`, `METRICS_PATH` | Where saved results, the model and the training report live |
| `RETENTION_DAYS` | How long saved results are kept (default 30; whole days, at least 1) |
| `ANTHROPIC_API_KEY` | Turns on the optional AI-generated summary (also `pip install -r requirements-ai.txt`) |
| `EVENT_LOG=0` | Turn off the structured event log lines on stderr (on by default) |
| `FLASK_DEBUG=1` | Flask debug mode (development only) |

## Make shortcuts (macOS/Linux)

| Command | Does |
|---|---|
| `make install` | Create `.venv` and install requirements |
| `make data` | Regenerate `data/symptom_data.csv` (seeded, so the file is identical) |
| `make train` | Train, compare models, write `models/metrics.json` |
| `make run` | Dev server on port 5050 (`make run PORT=8000` to change) |
| `make test` | Run the test suite |
| `make install-dev` | Also install the dev tools (pytest, hypothesis, ruff) |
| `make install-ai` | Also install the optional AI summary package |
| `make lint` / `make format` | Check / fix lint and formatting (CI runs the check) |
| `make load` | Short load test of `POST /api/predict` against a running server |
| `python scripts/evaluate_vignettes.py` | Triage evaluation on the 55 hand-written vignettes (`--details` lists each) |
| `make docker-build` / `make docker-run` | Build and run the container on port 8080 |

## Docker

```bash
docker build -t healthtrack-ai .
docker run --rm -p 8080:8080 -e SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')" healthtrack-ai
```

The image runs as an unprivileged user, trains the model at build time and contains no
secrets: `SECRET_KEY` (and optionally `ANTHROPIC_API_KEY`) are passed at run time.

## Continuous integration

`.github/workflows/tests.yml` runs `ruff check` and `ruff format --check`, then `pytest` on Python 3.10 and
3.12 for every push and pull request.

## Dependencies

| Package | Why |
|---|---|
| Flask | Web framework |
| scikit-learn, numpy, pandas, joblib | Model training, inference, dataset loading, model persistence |
| pytest (`requirements-dev.txt`) | Tests |
| ruff (`requirements-dev.txt`) | Lint and formatting, run in CI |
| gunicorn | Production WSGI server used by the Dockerfile (not imported by the app) |
| anthropic (`requirements-ai.txt`) | Official SDK for the optional AI summary; imported only when `ANTHROPIC_API_KEY` is set |
| hypothesis (`requirements-dev.txt`) | Property-based tests only; the tests skip without it |

## Security notes

- Input is whitelisted (letters, spaces, hyphens), length-capped (500 chars, 15 symptoms) and
  request size is capped (16 KB).
- All SQL is parameterised; templates auto-escape output, including the AI summary.
- CSRF token on every form POST (including `/summary`); the JSON API instead requires
  `application/json` and is rate-limited (see decisions). `Content-Security-Policy` (no inline
  scripts or styles), `X-Content-Type-Options` and `Referrer-Policy` headers on every response.
- Hidden follow-up fields and Yes/No answers are accepted only if they are known symptom names.
- CSV exports neutralise spreadsheet formulas.
- No secrets in the repo or the Docker image: `SECRET_KEY` and `ANTHROPIC_API_KEY` come from the
  environment. Tests remove `ANTHROPIC_API_KEY` and use a fake client, so they never call the network.
- The container runs as an unprivileged user.
- The confirm step re-derives its offered corrections on the server, so a forged correction is
  ignored; every new POST route (`/edit`, `/saved/delete-all`) is CSRF-protected. Episode names are
  whitelisted and auto-escaped, and the FHIR export is JSON-encoded and served as a download.
- Saved results are scoped to a random anonymous session id; another session cannot read, export or
  delete them, even by guessing ids (tested), and they expire (30 days by default).
- Not in scope (per the brief): authentication and deployment. Without accounts, access to your saved
  results is tied to your browser cookie.
