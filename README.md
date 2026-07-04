# ai-enablement-toolkit

A small toolkit for **reliable, reusable AI enablement** — the artifacts an internal AI Centre of Excellence actually produces:

- **`prompt-quality-coach/`** — instructions + knowledge for a custom assistant (a "Custom GPT") that turns a vague AI request into a structured, safe, **reusable prompt card** with guardrails.
- **`templates/`** — a **prompt-card** template and a **failure-pattern log** template.
- **`examples/`** — worked prompt cards, including a **higher-risk** one showing human-in-the-loop guardrails.
- **`index.html`** — an interactive **"AI Use-Case Enablement Workflow"** (9 steps). *(Enable GitHub Pages to view it live.)*

## Design principle
Built in the same **rules + knowledge + validation** pattern as my [llm-cv-tailoring-engine](https://github.com/snowwhiteman42/llm-cv-tailoring-engine):

> **Reliability is the constraint; usefulness is the objective.** A prompt isn't "done" until it's tested, documented, and safe — and a human owns any high-stakes decision.

## What it demonstrates
Prompt engineering · output validation · prompt libraries / living exemplars · custom-assistant configuration · guardrails & human-in-the-loop · knowledge capture.

## Note
A demonstration toolkit built with AI-assisted development — **not** a production system. Examples are synthetic; no confidential data.

## License
MIT
