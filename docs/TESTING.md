# Testing

[README](../README.md) · [Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [User guide](USER_GUIDE.md) · [API](API.md) · [Testing](TESTING.md) · [Model card](MODEL_CARD.md) · [Datasheet](DATASHEET.md)

`python -m pytest` runs 662 tests (install `requirements-dev.txt` first; add `requirements-ai.txt` to also run the real-client AI test, which is skipped otherwise). CI runs `ruff check`, `ruff format --check` and the tests on Python 3.10 and 3.12 for every push.


| File | Covers |
|---|---|
| `test_symptoms.py` | Input parsing, synonyms, validation limits, injection-style input |
| `test_model.py` | Dataset loading errors, training report, expected predictions, thresholds, persistence, explanation ordering and filtering |
| `test_followup.py` | Suggestions and their reasons, *Yes* raises and *No* lowers confidence, unmentioned symptoms stay neutral, form handling, describing what an answer changed |
| `test_referrals.py` | Every condition has a specialist, severity parsing and overrides, urgency per severity, red-flag wording, also-relevant specialists, grammar |
| `test_safety.py` | Every red-flag rule, partial combinations, benign input, vocabulary coverage, alert surviving a failed prediction |
| `test_vignettes.py` | The 55 vignettes: every emergency reaches emergency, zero under-triage, metric definitions, the regressions the evaluation found |
| `test_context.py` | Validation of duration/onset/score/age, every context rule and its reason text, below-threshold cases, details never lower urgency |
| `test_interpret.py` | Negation patterns, "no fever but chills", names containing "and", typo suggestions, nothing applied unless confirmed, forged corrections ignored, bad input |
| `test_diary.py` | Episode-name validation, timeline order, merging a day, new/dropped symptoms, matrix |
| `test_accessibility.py` | Markup audit of 15 page states, the auditor catching 17 deliberate defects, WCAG contrast of the real palette |
| `test_properties.py` | Parsers never crash, `csv_safe`, calibration ranking, the rule-based care level never decreases, the documented non-monotonic exception, a regression found by hypothesis |
| `test_events.py` | Log redaction, one event per outcome, a distinctive input never in any log line, `/healthz`, model version and its migration |
| `test_openapi.py` | Contract test of the API against `openapi.json`, generated docs up to date |
| `test_load.py` | A real in-process server under concurrency: no errors, the rate limiter allows exactly its quota |
| `test_fhir.py` | Bundle shape, unconfirmed conditions, no invented codes or identity, references and stable ids, each structural problem caught, hostile text stays data |
| `test_calibration.py` | Temperature scaling and ECE on known data, `metrics.json` schema, "kept version has lower log loss", unusual-combination guard, stale model retrained, `/model` view data |
| `test_insights.py` | Metrics schema, confusion matrix shape and row sums, colour levels |
| `test_saved_results.py`, `test_storage.py` | Filtering, readable saved-result dates, JSON/CSV export, formula-injection guard, SQLite store: owner scoping, expiry boundary, migration of an old database, SQL-injection text stored as plain data |
| `test_api.py`, `test_ratelimit.py` | Every API status code, rate limiting per IP, limiter with a fake clock |
| `test_llm_explainer.py` | Off without a key or without the optional package, what is sent, failures/refusals return nothing, hallucination guard |
| `test_app.py` | Every page and route, CSRF, security headers, oversized requests, save/list/delete, follow-ups, banner, model page, AI summary on demand and escaped, two sessions cannot see or delete each other's results, expiry, privacy page and delete-all |
