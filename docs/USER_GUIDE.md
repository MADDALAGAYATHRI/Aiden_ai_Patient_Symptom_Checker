# User guide

[README](../README.md) · [Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [User guide](USER_GUIDE.md) · [API](API.md) · [Testing](TESTING.md) · [Model card](MODEL_CARD.md) · [Datasheet](DATASHEET.md)

Every feature, step by step, with inputs to try. The README has the short version.

1. Open the home page and type symptoms separated by commas (for example
   `fever, chills, body aches`), or pick them from the symptom list. Everyday phrases
   such as "tummy ache" or "throwing up" are mapped to the model's terms.
   You can filter the symptom list, or start from one of the examples in the sidebar (**Try an example**).
   Write it the way you would say it: "no fever but chills" or "without cough" are understood, and a
   typo such as "hedache" is offered a correction. Anything negated or corrected is shown on an
   **Is this what you meant?** page first, and nothing is checked until you confirm or edit it.
2. Choose **Check symptoms** to see ranked conditions with confidence bars. Each condition
   says which of your symptoms drove it ("Mostly because of: chills, body aches").
3. If the top matches are close, **Help narrow it down** asks up to three yes/no questions and
   says why each is asked. *Yes* adds the symptom; *No* records that you don't have it. Both
   re-check the result and the page says what changed. Try `fever, cough` (Influenza 48% vs
   COVID-19 45%): *Yes* to chills gives Influenza 97%; *No* to chills makes COVID-19 the top match (71%).
4. Say **how bad it feels** (mild, moderate, severe, or not sure). The **Who to see** card names
   the kind of doctor for the top condition and how soon (for example a throat infection points to
   an ENT specialist, a migraine to a neurologist), and mentions other specialists for organ-specific
   symptoms such as blurred vision. A severe symptom such as high fever or chest pain makes the
   case severe whatever you selected. If you leave severity as "Not sure" the advice is "see a doctor",
   never self-care: only an explicit "Mild" earns self-care wording.
   The optional **More details** (how long, how it started, severity 1-10, age group) can only raise
   the care level (a baby under 1 or an adult 65+ is never advised self-care), and the page lists what raised it ("Raised because: fever for 4 days"). Try `fever, cough,
   body aches` + Mild + 4 days, or `severe headache` + Sudden.
5. If you enter an urgent combination (for example `chest pain, shortness of breath`), a red
   **Get urgent medical help** banner appears above the results, whatever the model predicts.
6. If the symptoms together fit no known condition (for example `nosebleed, itching, loss of
   smell`) the page says the combination is unusual and ranks nothing, rather than guessing.
7. Choose **Save result** to keep a copy, or **Print or save as PDF**. **Saved results** lists
   them, filters them by symptom or condition (works with or without JavaScript), opens a
   detail page with the full ranking, deletes them, and exports everything as **CSV** or **JSON**.
   Add a result to a named **diary episode** when you save it: **Diary** shows a day-by-day timeline
   of how your symptoms changed. A saved result can also be downloaded as **FHIR-style JSON**
   (illustrative, not a validated FHIR profile).
   Saved results are private to your browser and expire after 30 days; **Privacy and your data**
   (footer, `/privacy`) says exactly what is stored and has a confirmed **Delete all my data** button.
8. **How the model works** (`/model`) shows the model comparison, per-condition precision,
   recall and F1, a colour-coded confusion matrix, a reliability table showing whether "70% confident"
   is right about 70% of the time, and the model's intended use and limitations.
9. With `ANTHROPIC_API_KEY` set, the results page offers **Get an AI-generated summary**: a
   2-3 sentence plain-language explanation of the result, clearly labelled as AI-generated.
