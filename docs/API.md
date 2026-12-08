# JSON API

[README](../README.md) · [Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [User guide](USER_GUIDE.md) · [API](API.md) · [Testing](TESTING.md) · [Model card](MODEL_CARD.md) · [Datasheet](DATASHEET.md)

The full description is an OpenAPI 3 document: `healthtrack/openapi.json`, also served at `/api/openapi.json`.
`GET /healthz` reports the model version and uptime.

`POST /api/predict` takes a list or a comma-separated string, plus optional `"severity"`
(`mild`, `moderate`, `severe`), `"duration_value"` with `"duration_unit"` (`hours` or `days`),
`"onset"` (`sudden`, `gradual`) and `"severity_score"` (1-10), and returns the same analysis as the web page:

```bash
curl -s -H 'Content-Type: application/json' \
     -d '{"symptoms": ["fever", "cough"]}' http://127.0.0.1:5050/api/predict
```

```json
{
  "symptoms": {"recognised": ["fever", "cough"], "unrecognised": []},
  "predictions": [
    {"condition": "Influenza", "confidence": 0.4754, "reasons": ["fever", "cough"]},
    {"condition": "COVID-19", "confidence": 0.4475, "reasons": ["fever", "cough"]}
  ],
  "follow_up_questions": ["chills", "loss of smell", "loss of taste"],
  "referral": {"condition": "Influenza", "specialist": "General practitioner (GP)", "urgency": "routine",
               "severity": null, "advice": "Book a GP appointment in the next few days."},
  "care_level": "routine",
  "alerts": [],
  "disclaimer": "Demo trained on synthetic data. Not medical advice or a diagnosis."
}
```

| Status | When |
|---|---|
| 200 | Prediction made (red-flag `alerts` and `urgent_advice` included when triggered) |
| 400 | Invalid JSON, missing or wrongly typed `symptoms`, an invalid `severity`, duration, onset or score, or symptoms that fail validation |
| 413 | Body over 16 KB |
| 415 | Body is not `application/json` |
| 422 | Valid input but no prediction (nothing recognised, too uncertain, or an unusual combination); body still carries `symptoms` and `alerts` |
| 429 | More than 30 requests per minute from one IP; see the `Retry-After` header |
