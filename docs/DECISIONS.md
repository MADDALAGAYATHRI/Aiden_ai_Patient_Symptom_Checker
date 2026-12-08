# Key decisions and trade-offs

[README](../README.md) · [Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [User guide](USER_GUIDE.md) · [API](API.md) · [Testing](TESTING.md) · [Model card](MODEL_CARD.md) · [Datasheet](DATASHEET.md)

The README lists the main decisions in short. This page has the full reasoning for each one, including what was measured and what each choice costs.

- **Naive Bayes over something heavier.** The data is small, binary and synthetic. NB is fast,
  needs no tuning and is easy to explain. The trade-off is that it assumes symptoms are
  independent, which on real data can make it **overconfident** when several symptoms fit one
  profile. On this synthetic data the independence assumption holds by construction, so the
  calibration step below actually finds it slightly *under*-confident. Either way a score means
  "matches this profile closely", not "this is the chance you are ill". The results page says so.
- **Thresholds, not guesses.** Conditions under 5% are hidden. If the best candidate is under
  20%, or none of the symptoms are recognised, the user sees an explanation instead of a
  misleading ranking (`NoPredictionError`, `UnrecognisedSymptomsError`).
- **Separation of concerns.** Input parsing has no ML dependency, the model wrapper knows nothing
  about Flask, and the routes are thin. Each layer is tested on its own.
- **Server-side recompute on save (and on summary).** These endpoints re-validate and re-predict
  from the symptom text. Scores sent by the browser are never trusted or stored.
- **Works without JavaScript.** The symptom picker, filters, examples and print button are
  progressive enhancements over plain forms.
- **Explanations from the model itself, not a separate explainer.** Naive Bayes scores a
  condition by adding log P(symptom | condition) for every entered symptom. For each entered
  symptom we show that term minus log of the *average* P(symptom | other conditions): a
  log-likelihood ratio. Positive means "this symptom points to this condition more than to a
  typical alternative". It is exact for this model, costs one numpy operation and needs no
  extra library (SHAP/LIME would be heavier and approximate). It only works for estimators
  with per-feature log probabilities; for others `explain` returns nothing and the line is hidden.
- **Follow-up questions by likelihood spread.** For the top 3 conditions we ask about the
  unentered symptoms whose P(symptom | condition) differs most between them. Expected
  information gain is the more principled choice, but it needs the posterior for both answers
  of every candidate; the spread is one line, easy to verify, and with Naive Bayes picks the same
  kind of symptom (strongly tied to some leaders, not others). With one candidate left, no
  questions are asked. The ruled-out list lives in a hidden form field (validated against the
  vocabulary), so the server stays stateless. **A "No" is evidence, an unmentioned symptom is not.**
  MultinomialNB ignores symptoms you did not mention, so on its own a "No" would change nothing
  (that was a bug: the buttons looked broken). An explicit "No" now multiplies each condition by
  1 - P(symptom present | condition), using the fitted training counts with add-one smoothing,
  then renormalises: a Bayes update, like adding the symptom but in the other direction. Unmentioned
  symptoms stay neutral. Example: *No* to chills drops Influenza from 48% to 16% because 73% of its
  patients have chills. Trade-off: the update assumes the user's "No" is reliable, and a
  wrongly denied symptom can sink the right condition.
- **A rule layer beside the model, not inside it.** The model only measures similarity to demo
  profiles: it has no idea of urgency, it can be confidently wrong, and it has no class for
  emergencies such as a heart attack (`chest pain, shortness of breath` ranks Hypertension
  first). Safety should never depend on one statistical component, so a small, auditable list of
  red-flag combinations in `safety.py` runs *before* the model and its banner shows even if
  prediction fails. Rules are plain data, a test checks every rule symptom exists in the model
  vocabulary (so a typo cannot silently disable a rule), and the rules are illustrative, not a
  validated triage protocol.
- **Specialist recommendations as data, not model output.** Which doctor to see is a lookup from
  the top condition (plus organ-specific symptoms such as blurred vision), and how soon depends on
  severity: red-flag alert means urgent care first, severe means soon, moderate means a GP visit in
  a few days, mild or unknown means watch and wait. Like the safety rules it is auditable, tested
  against the model's vocabulary (a test fails if a condition has no specialist) and does not depend
  on the ML model's confidence. A few symptoms (high fever, chest pain, shortness of breath, severe
  headache) force "severe" whatever the user selected, because people under-report. The mapping and
  wording are illustrative, not a clinical referral pathway; the top condition may be wrong, which
  is why the GP is always the fallback in the advice.
- **Per-condition metrics and a model card.** Overall accuracy hides which conditions fail.
  The detailed metrics use the model fitted on the training split only (the final refit on all
  data has seen the test rows). The weakest condition is Hypertension (F1 0.48 with partial
  reporting): only 16 of 40 test cases are found, and the most common misses go to Anemia and
  Migraine (5 each). In the generator Hypertension has no strong signature symptom (none above
  0.5), and its headache, dizziness, fatigue and blurred vision also appear in the Anemia and
  Migraine profiles. The confusion matrix is an HTML table whose colour comes from CSS classes
  (`cm-0`..`cm-5`), because the CSP forbids inline styles.
- **CSV export guarded against formula injection.** A cell starting with `=`, `+`, `-`, `@`, tab or
  carriage return is prefixed with `'` so Excel/Sheets show it as text. Symptom input is already
  whitelisted, but the guard sits at the output boundary so it also covers condition names and any
  future field. The filter runs in Python over the list (fine at demo scale; a large store would
  use a parameterised SQL query).
- **API without the form CSRF token, with a different defence.** CSRF abuses a victim's cookies.
  The API reads no session or cookie and changes no data, and it accepts only
  `Content-Type: application/json`. A cross-site page cannot send that without a CORS preflight,
  which fails because the app sends no CORS headers. Trade-off: the endpoint is public and
  unauthenticated (authentication is out of scope), so it is rate-limited instead.
- **A small rate limiter instead of a dependency.** `RateLimiter` keeps a deque of timestamps per
  IP (sliding window, thread lock, injectable clock for tests) and drops expired keys so memory
  stays bounded. Trade-offs: counters live in one process (reset on restart, not shared between
  workers; production would use Redis or similar), and behind a reverse proxy every client shares
  the proxy's IP unless `ProxyFix` is configured.
- **Optional GenAI summary, kept outside the decision path.** The ML model and the rules make
  every decision; the LLM only rewords the finished result for a patient.
  - *Privacy:* it is off without `ANTHROPIC_API_KEY`, and even then a call happens only when the
    user clicks the button, which says what will be sent. The prompt contains only recognised
    symptom names and our model's output; unrecognised free text is never sent, and the app has
    no personal data to send.
  - *Hallucination:* the system prompt forbids new diagnoses and treatment advice; a summary that
    names any of our conditions outside the result is discarded; refused or truncated answers are
    dropped; the text is labelled "AI-generated summary", auto-escaped, and shown below the real
    results, never instead of them. The guard cannot catch a condition outside our 15 names, which
    is why the label and the disclaimer stay.
  - *Reliability:* 20-second timeout, no retries, and any error returns nothing, so the page works
    exactly as without a key. Model `claude-opus-5-5` at low effort (the output is three
    sentences), with the API's server-side fallback in case the request is declined.
  - *On demand, not on every check:* it would otherwise add latency and cost to every request and
    send data the user did not ask to share.
- **One gunicorn worker in Docker.** The rate limiter, and the session key if `SECRET_KEY` is not
  set, live in process memory, so several workers would not share them; threads handle
  concurrency instead.
- **Vignette evaluation and why under-triage is the safety metric.** `tests/vignettes.json` holds 55
  hand-written cases (16 emergency, 11 urgent, 15 see-a-doctor, 13 self-care; 15 of them use duration,
  onset, score or age) that go through `service.run_check`, exactly as the app does. Accuracy treats a
  too-cautious answer and a too-relaxed one as equally wrong, which hides the difference that matters:
  telling someone with an emergency to rest at home can hurt them, while telling someone with a
  cold to see a doctor only costs time. So `scripts/evaluate_vignettes.py` reports **under-triage**
  (advice less urgent than the case needs) separately from over-triage, and a test fails if any
  emergency case is not triaged as an emergency. The first run found five real under-triaged cases
  (no rule for fever with a severe headache and light sensitivity, none for swelling with wheezing,
  and an unset severity was read as "mild" = self-care). I fixed the rules, not the vignettes: two
  new red-flag rules, and an unset severity now means "see a doctor". **Limits:** I wrote the
  vignettes while knowing the rules, so a 100% pass is a regression guard, not independent
  validation, and none of this is clinically validated.
- **Details can only raise the care level.** Duration, onset and a 1-10 score are optional
  (`context.py` validates them). `ContextRule`s in `safety.py` are plain data, and a rule must have an
  onset, duration or score condition (otherwise it belongs in the red-flag list; the constructor
  refuses it). The care level is the maximum of the base level and every rule that fires, so leaving
  a field blank or entering a low value cannot lower it; a test checks this for every vignette across
  a grid of details and for each field filled in on top of others. Only rules that actually lifted the
  level are listed ("Raised because: fever for 4 days"). All thresholds (fever 3 days, score 7 and 9,
  vomiting 2 days, a week of any symptom) are **illustrative, not clinical**.
- **Private by default, expiring by default.** Saved results used to be shared by everyone using the
  database. Each browser now gets a random server-generated id inside the signed session cookie
  (`privacy.py`; never derived from input), and every query filters on it, so another session gets a
  404 even when guessing ids. Rows are purged after `RETENTION_DAYS` (30) whenever saved data is
  touched, and **Delete all my data** (CSRF-protected, needs a ticked box so it works without
  JavaScript) removes only the caller's rows. A migration adds the owner column to existing
  databases without deleting rows: old ownerless rows are unreachable and expire with the rest.
  Trade-offs: if `SECRET_KEY` is unset it is random per process, so a restart orphans everyone's
  rows until they expire; clearing cookies loses access to your own saved results (that is the
  price of having no accounts); the id is signed, not encrypted, so a user can read their own.
- **Calibration by temperature scaling, with an honest verdict.** Predictions are rescaled by one
  number T (probabilities to the power 1/T, renormalised), fitted on out-of-fold predictions on the
  training split with symptoms randomly hidden, and compared with the uncalibrated model on the
  held-out partial-reporting split; it is kept only if log loss improves. Result: log loss 0.587 to
  0.576, expected calibration error 0.047 to 0.023, T = 0.83. T keeps the ranking, so explanations,
  follow-up questions and the "No" update are unaffected; sklearn's `CalibratedClassifierCV` was
  considered but wraps the model and would hide the Naive Bayes counts those features use. **This
  only calibrates the model to my data generator, not to reality**; the `/model` page says so next to
  the reliability table, which is itself not perfect (the 80-90% bin is right 76% of the time).
- **Abstain on unusual combinations, and be honest about how weak the guard is.** With two or more
  symptoms, the best-fitting condition's mean log P(symptom present | condition) is compared with a
  threshold set at the 1% quantile of realistic (partially reported) training inputs. Below it the
  app ranks nothing and says the combination is unusual; red flags and the care level still apply, and
  it never reads as self-care. Measured: it flags about 2% of realistic held-out inputs but only about
  23% of 2,000 random symptom sets, so it is a coarse guard, not a reliable out-of-distribution
  detector. A single symptom is never "a combination". A model file saved before calibration is
  retrained instead of used silently.
- **Interpreting free text, and why a confirm step.** People write "no fever but chills" and
  "hedache". `interpret.py` splits on commas and "but", reads a leading negation word (no, not,
  without, never had, don't have...), splits a negated list ("no fever or cough") and keeps symptom
  names that contain "and" whole ("cold hands and feet"). Typos get up to three `difflib` suggestions
  (similarity 0.75, words of 4+ letters). The risk with any such parser is a silent wrong guess, so
  nothing is applied silently: negations and corrections appear on a confirm page, the user must pick
  each correction (radio buttons with no default, `required`), and the server re-derives the
  offered (typo, choice) pairs itself, so a forged correction is ignored and an unconfirmed typo is left
  out. A symptom entered both as present and absent counts as present, so negation can never hide a red
  flag. **Trade-off:** clean input with nothing to interpret goes straight to results (its "Based on"
  line already shows how it was read), so the confirm step is "whenever the reading differs from the
  words", not on every check, to avoid a pointless extra click. Unrecognised words with no suggestion
  are reported on the results page as before. English only, and "no" negation is a fixed list of
  phrases, not language understanding.
- **Age can only raise caution, and never reweights the model.** The age group joins the same
  `ContextRule`s as duration and score (a rule may now be conditioned on an age band), so the care
  level is still a maximum. A small table hides conditions that are very unlikely for an age group
  (Type 2 Diabetes and Hypertension under 1: **illustrative, not clinical**). It only *removes* entries,
  never recomputes or renormalises the rest (a test checks the remaining scores are identical), and the
  page lists what was hidden. There is no real data to justify reweighting. The age group is used for
  the check and not stored with saved results. **Sex is deliberately not collected:** none of the 15
  conditions is sex-specific, so it would change nothing, and pregnancy advice is something the project
  must not give.
- **Diary = a name on saved rows.** An episode is an optional, validated name (letters, digits,
  spaces, hyphen, apostrophe, full stop; 40 characters; compared case-insensitively) stored on the
  existing saved-result row, so session ownership, 30-day expiry and delete-all work with no new
  code, and a migration adds the column to existing databases. The timeline groups entries by UTC day,
  shows an accessible symptom-by-day matrix and what was new or no longer reported, and uses the
  spelling first used. Trade-off: because entries expire after 30 days, a long episode loses its
  oldest days, and days are UTC, not local.
- **FHIR export: shaped like FHIR, honest about not being validated.** One `Observation` per symptom
  (preliminary, survey, `valueBoolean`) and one `Condition` per suggestion with
  `verificationStatus` **unconfirmed** and a note that the score is not a probability of illness, in a
  collection `Bundle` with deterministic ids. No SNOMED/ICD/LOINC codes are invented (the symptom names
  have no validated mapping, so everything is plain `text`), there is no `Patient` (no identity is
  stored), and the bundle and each resource are tagged "illustrative, not a validated FHIR profile".
  `validate_bundle` checks the structure documented in `fhir.py` and nothing more: it is not a FHIR
  validator. Values are JSON-encoded, so hostile text stays data.
- **Accessibility checks, and what they are not.** `tests/a11y.py` is a small standard-library HTML
  auditor run over 15 rendered page states (including the urgent banner, confirm step and error pages):
  language, title, one `h1`, heading order, landmarks, a working skip link, an accessible name for every
  control, label and `aria-describedby` targets, duplicate ids, table headers, radio groups in a
  fieldset, no positive `tabindex`, no inline script or style. The real colour tokens in `style.css` are
  checked against WCAG AA (4.5:1). A test feeds it 17 deliberate defects to prove it finds them. I did
  not use Playwright with axe-core: it needs a browser download and an npm package, and a dependency-free
  check is runnable by anyone. **It is not axe**: it cannot judge focus order, rendered contrast or
  screen-reader behaviour, so keyboard tab order was also checked by hand in Chrome.
- **Property-based tests found a real bug, and one honest exception.** With `hypothesis` (dev-only,
  `requirements-dev.txt`; the tests skip if it is missing) the parsers and validators are checked to
  raise only `SymptomInputError` for any text, `csv_safe` output never starts with a formula
  character, calibration keeps the ranking, and the **rule-based care level never decreases as symptoms
  or details are added**. It immediately found an under-triage: when extra symptoms made a case an
  "unusual combination", the no-prediction path ignored severity and dropped an "urgent" case to "see
  a doctor". The level for an unassessed case is now never below what severity and red flags imply
  (`referrals.base_urgency`, `service.rule_level`). It also showed the *statistical* unusual-combination
  guard is not monotonic: adding a symptom can make a case assessable again, and for a user who chose
  Mild that means self-care instead of the "could not assess" floor of "see a doctor". The rule level
  itself did not fall. I documented that exception and test it rather than weaken the property, and a
  mutation check confirmed the property tests fail when the rules are deliberately made non-monotonic.
  The load test (`scripts/load_test_api.py`) runs against a real in-process server and shows the rate
  limiter allows exactly its quota under concurrency.
- **Logs that cannot hold what a user typed.** `events.py` writes one JSON line per event from a fixed
  allowlist (check completed, red flag fired, no prediction and why, confirm shown, saved, data
  deleted, API status, model loaded). A field value may only be a number, a boolean or a short
  identifier-like token (a rule id, a care level); anything else, including any free text, is replaced
  with `<redacted>` and the field is named, so user text cannot reach the logs even by mistake, and
  logging never raises. A test pushes a distinctive word through the web routes and the API and checks
  it appears in no log record. Each trained model gets a stable version (a hash of the dataset, settings
  and scikit-learn version); `/healthz` reports it with uptime and every saved result is stamped with it.
  Trade-off: counts and codes are less useful for debugging than the actual input, on purpose.
- **Generated docs that cannot drift, and an API contract test.** `scripts/build_docs.py` writes the
  datasheet and model card from the real dataset, generator profiles and `metrics.json`, and a test fails
  if the committed files differ from what it would write. The OpenAPI description is JSON (PyYAML is not
  a dependency) and a contract test checks that every documented status is actually returned with a body
  that validates against its schema, every documented request field is accepted, and no response has an
  undocumented field.
- **Model file not committed.** `*.joblib` is git-ignored and rebuilt on demand (at build time in
  Docker), so a pickle built with one scikit-learn version is never loaded by another.
  `metrics.json` is committed.

## Safety and limitations

HealthTrack AI is a **demo on synthetic data**. It is not a medical device and gives no diagnosis,
treatment, medication or dosing advice.

- **Safety does not depend on the model.** Red-flag rules and the duration/onset/score rules run on
  their own and can only raise the care level; "self-care" is only ever shown when the user explicitly
  chose Mild and nothing raised it. When nothing can be assessed the advice is "see a doctor".
- **The rules are illustrative, not clinical.** Every threshold and combination was written for this
  demo, with no clinical validation. The vignette set was written by the same author as the rules.
- **Details, age and negations can only make advice more cautious.** Negations and typo
  corrections are never applied without confirmation, and a symptom entered both ways counts as present.
- **One documented exception to "more input never lowers urgency".** The rule-based level never
  falls. But the statistical "unusual combination" guard is not monotonic: adding a symptom can turn a
  case that could not be assessed (floor: see a doctor) into an assessable one, which for a user who chose
  Mild is self-care. Found by property testing; see the decisions.
- **No reassurance wording** and no medication advice appear anywhere. The optional AI summary can
  only reword an already-computed result and cannot decide triage.
- **Confidence is not probability of illness.** Scores are calibrated to the synthetic generator only.
- **Unusual combinations are declined**, but the guard is coarse (about 2% of realistic inputs and
  23% of random ones).
- **Never built, on purpose:** treatment or dosing advice, collecting sex (no condition here is sex-specific), paediatric or pregnancy advice, LLM-decided
  triage, translated red-flag text, voice input, location lookup, or logging symptom text.

## Limitations

- The dataset is synthetic, so the model reflects the profiles written in the generator and
  not real epidemiology. Do not use it for real health decisions.
- 50 symptoms and 15 conditions only; unrecognised symptoms are reported and ignored. There is no
  ear, eye or general body-pain symptom, so those cannot be recognised yet.
- Negation and typo reading is English-only and rule-based. The typo cut-off is a judgement call: a
  genuinely different symptom that happens to look like a known one would be offered as a correction
  (never applied without a click), and a badly mangled word gets none.
- The FHIR export is illustrative: it is not validated against any FHIR profile or server, and carries
  no clinical codes.
- Diary days are UTC and entries expire with everything else after 30 days.
- A saved result stores the symptoms and the ranked scores the user saw, but not the follow-up answers,
  severity or other details behind them (the privacy page promises those are not kept). So "Run this
  check again" starts from the symptoms alone and can give different scores, and a saved result does
  not repeat the urgent warning. The saved page says so.
- The JSON API takes a list or a comma-separated string only. Unlike the web form it does not read
  "fever and cough" or negations; such a phrase is returned as unrecognised with a 422.
- The accessibility checks are structural and dependency-free; they are not axe-core and do not test a
  screen reader or rendered focus behaviour. Playwright/axe was deliberately not added.
- Logs record counts and codes only, which makes some debugging harder, by design.
- The OpenAPI file is JSON, not YAML, and is checked against the API by tests but not by an external
  OpenAPI validator.
- The hand-written symptom profiles were cross-checked against DDXPlus (itself synthetic, not real patients) for
  four conditions: most shared symptoms agree closely, 11 of 28 differ by 0.25 or more (for example my Common Cold
  and Bronchitis profiles omit fever). The gaps are listed in `docs/CROSSCHECK_DDXPLUS.md` and the profiles were
  deliberately not retuned. The raw DDXPlus files are git-ignored and not distributed here.
- The vignette results (100%, 0% under-triage) come from cases written alongside the rules: they
  protect against regressions but are not evidence of real-world safety.
- Calibration and the reliability table describe the synthetic generator, not real patients.
- The UI was exercised in Chrome at 1280px (symptom filter, examples, check, explanations, yes/no
  follow-ups by mouse and keyboard, red-flag banner, save, saved-list filter, saved detail, model page,
  AI summary button and its failure message; no CSP violations or horizontal overflow). After the
  redesign, eight page states (home, validation error, results, urgent banner, no prediction, confirm
  step, saved list, model page) were re-rendered with headless Chrome at 1280px, and the home and
  results pages inside a 390px-wide frame for the phone layout. Exports and every API status code were checked with curl against the
  running server. It has not been tested in other browsers or with a screen reader.
- Verified in CI (GitHub Actions, every push): `ruff check`, `ruff format --check`, and the full test
  suite on Python 3.10 and 3.12. Not verified: `docker build` (Docker is not installed on the
  development machine; the container's gunicorn command was run locally instead) and the AI summary
  with a real API key (the error path was exercised against the real API with an invalid key).
