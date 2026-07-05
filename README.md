# AI Enablement Toolkit

A small demonstration toolkit for **reliable, reusable AI enablement**: the kind of artifacts an internal AI Centre of Excellence may produce when moving from ad hoc prompting to tested, documented AI workflows.

- **`prompt-quality-coach/`** - instructions and a knowledge file for a custom assistant / Custom GPT that turns a vague AI request into a structured, safer, reusable prompt card.
- **`templates/`** - a prompt-card template and a failure-pattern log template.
- **`examples/`** - worked prompt cards, including a higher-risk example with human-in-the-loop guardrails.
- **`index.html`** - an interactive 9-step AI use-case enablement workflow. Enable GitHub Pages to view it live.

## Design Principle

Built in the same **rules + knowledge + validation** pattern as my [llm-cv-tailoring-engine](https://github.com/snowwhiteman42/llm-cv-tailoring-engine):

> **Reliability is the constraint; usefulness is the objective.** A prompt is not "done" until it is tested, documented, and safe, and a human owns any high-stakes decision.

## What It Demonstrates

- Prompt engineering
- Output validation
- Prompt libraries and living exemplars
- Custom-assistant configuration
- Guardrails and human-in-the-loop review
- Failure-pattern tracking
- Knowledge capture for AI adoption

## Suggested Custom GPT Setup

1. Create a new GPT in ChatGPT.
2. Paste `prompt-quality-coach/instructions.md` into the GPT instructions field.
3. Upload `prompt-quality-coach/knowledge.txt` as a knowledge file.
4. Add conversation starters such as:
   - "Turn this vague AI request into a prompt card."
   - "Evaluate this prompt for clarity, risk, and missing guardrails."
   - "Create test cases for this AI workflow."
   - "Log this model failure as a reusable failure pattern."
5. Test the GPT with the examples in `examples/`.

## Important Notes

This is a demonstration portfolio project, not a production system and not compliance, legal, security, or privacy advice. Examples are synthetic and contain no confidential data.

This repository is independent and is not affiliated with, endorsed by, or representative of any employer, client, or selection process.

## License

MIT
