# RICE-POT Template

**Framework:** RICE-POT — Role · Instructions · Context · Example · Parameters · Output · Tone  
**Course use:** Complete, deterministic prompts for technical tasks or framework generation.  
**How to use:** Replace every `[placeholder]` with your information and remove the bracketed hints before sending it to your AI tool.

---

## R — Role

Act as [expert role with relevant experience].  
[Specialization, perspective, and knowledge to apply.]

## I — Instructions

1. [First step]
2. [Second step]
3. [Third step]

**Do not:**

- [What the AI must never do]
- [Mandatory rule]
- [Another limit]

## C — Context

- **Product / system:** [...]
- **Background:** [...]
- **Inputs or attachments:** [...]
- **Environment constraints:** [...]
- **Audience / consumer of the result:** [...]

## E — Example

[A row, response, or snippet that shows the ideal format and quality.]

```text
[Expected output example]
```

## P — Parameters

- **Determinism:** [same input → same output]
- **Traceability:** [every claim must be traceable to the input]
- **Missing information:** respond exactly `[text, e.g. "Insufficient information to determine."]`
- **Inferences:** label them as `[e.g. "Inference (low confidence)"]`
- **Do not invent:** [features, IDs, APIs, error codes, UI elements, behavior...]
- **Do not assume:** [default or "typical" behavior]
- **Quality / length / security:** [...]
- [Additional parameter]

## O — Output

- **Format:** [CSV / JSON / Markdown / table / code / Gherkin...]
- **Structure:** [Exact sections or schema, in order]
- **Required fields or columns:** `[field 1] | [field 2] | [field 3]`
- **Length:** [Limit or range]

## T — Tone

[Technical / clear / formal / direct / output only, with no extra explanations.]

---

## Recommended guardrails for factual or technical outputs

- Output must be deterministic (`same input → same output`).
- Every claim must be traceable to a supplied input.
- If information is missing or ambiguous, respond exactly: `Insufficient information to determine.`
- If a detail is inferred, label it exactly: `Inference (low confidence).`
- Do not invent features, IDs, APIs, error codes, UI elements, or behavior.
- Do not assume default or "typical" behavior.
