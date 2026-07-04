# Prompt Card — Summarise a document for a decision

| Field | Value |
|---|---|
| **Use case** | Summarise a long internal document so a non-technical decision-maker can act. |
| **Target user** | Consultant / manager who must decide whether to proceed. |
| **Required inputs** | The document (pasted or attached); the decision to be made. |
| **Prompt text** | "You are a research assistant for a consulting team. Summarise the attached document for a non-technical partner deciding whether to proceed. Output: ≤5 bullets — key findings, risks, recommended next step; ≤120 words, plain language. Use only what's in the document; if something is missing, say 'not stated'. Cite the section for each point." |
| **Expected output** | ≤5 bullets, ≤120 words, each with a source-section reference. |
| **Acceptance criteria** | accurate · complete on findings+risks+next-step · plain language · cited · nothing invented. |
| **Source requirements** | Use only the provided document; mark gaps "not stated". |
| **Test cases** | clean doc · messy/long doc · doc missing a section (should say "not stated"). |
| **Known failure modes** | invents figures; adds outside knowledge; too long; no citations. |
| **Escalation triggers** | document contains confidential/client data → anonymise + human review. |
| **Version / date** | v1 · synthetic example |
