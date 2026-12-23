---
name: prompt-router
description: "Trigger: prompt routing, prompt engineering, prompt creation, STAR, CLEAR, RICE-POT. Route internally to the right framework and output a ready-to-use prompt."
license: MIT
metadata:
  author: "danielanayacardenas"
  version: "1.0.0"
---

# Prompt Router

## Activation Contract

Use when the user asks to create, improve, or structure a prompt, or invokes `prompt-router`.

## Hard Rules

- Route internally within this skill; do not invoke or require other skills.
- Ask all needed questions until the request and context are clear.
- Suggest missing details for approval before use; never assume or infer.
- Output only a specific, imperative, self-contained prompt in the input's language.

## Decision Gates

| Request type | Framework | Reference |
| --- | --- | --- |
| Complex, specific work (risk analysis, bug hunting) | RICE-POT | `references/ricepot-prompt.md` |
| Simple tasks | STAR | `references/star-prompt.md` |
| Content creation | CLEAR | `references/clear-prompt.md` |

## Execution Steps

1. Classify the request using the decision table.
2. Read only the matching reference file and follow its instructions.
3. Ask all needed questions; suggest missing details for approval.
4. Return only the ready-to-use prompt in the input's language.

## Output Contract

Return only one ready-to-use prompt using the selected framework, with no extra commentary.

## References

- `references/ricepot-prompt.md` — RICE-POT instructions.
- `references/star-prompt.md` — STAR instructions.
- `references/clear-prompt.md` — CLEAR instructions.
- `assets/RICE-POT.md`, `assets/STAR.md`, `assets/CLEAR.md` — fill-in-the-blank templates.
