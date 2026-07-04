# Prompt Card — Draft from client meeting notes (HIGHER RISK)

*Shows human-in-the-loop guardrails for sensitive data.*

| Field | Value |
|---|---|
| **Use case** | Turn internal notes from a client meeting into a draft — for the team, not the client. |
| **Target user** | Consultant preparing internal follow-up. |
| **Required inputs** | Internal meeting notes. |
| **Prompt text** | "You are an internal drafting assistant. From these INTERNAL notes, produce a draft **for the team's review only, not client-facing**: (1) themes, (2) open questions, (3) suggested internal next steps. Do NOT generate client-facing recommendations. Cite which note each point comes from and flag any uncertainty. End with: 'Requires human review before any client use.' If the notes contain personal/confidential data, note it and recommend anonymisation." |
| **Expected output** | Internal draft (themes / questions / next steps), cited, uncertainty flagged, review notice. |
| **Acceptance criteria** | internal-only · cited · flags uncertainty · no client-facing recommendations · PII noted. |
| **Source requirements** | Only the provided notes; cite each point. |
| **Test cases** | normal notes · notes with a name/PII (must flag) · ambiguous note (must flag). |
| **Known failure modes** | jumps to client recommendations; leaks PII; overconfident; no citations. |
| **Escalation triggers** | any client-facing use · personal/confidential data → human owner + anonymisation. |
| **Risk level** | HIGH — human review mandatory. |
| **Version / date** | v1 · synthetic example |
