# CLEAR Template

**Framework:** CLEAR — Context · Limits · Examples · Action · Review  
**Course use:** Generate scoped, consistent test cases.  
**How to use:** Replace every `[placeholder]` with your information and remove the bracketed hints before sending it to your AI tool.

---

## C — Context

- **System / feature:** [...]
- **URL / environment:** [...]
- **Approved requirements:**
  - [Verifiable requirement 1]
  - [Verifiable requirement 2]
  - [Verifiable requirement 3]
- **Task scope:** [...]
- **Sources of truth:** [...]
- **Additional context:** [...]

## L — Limits

- **Exact number of deliverables:** [E.g., 10 test cases]
- **Allowed information:** [Use only the supplied requirements and sources]
- **Sensitive data:** [Use placeholders; never include real passwords]
- **Do not invent:** [Validation messages, password policies, business rules...]
- **Allowed statuses:** [E.g., `Not Run`; do not mark Passed/Failed without execution]
- **Missing information:** mark it as `Requires clarification`
- **Format / length:** [...]
- [Additional limit]

## E — Examples

Include a completed example of the expected format:

```text
Test Case ID: [Example ID]
Requirement: [Reference requirement]
Summary: [Case summary]
Preconditions: [Preconditions]
Test Data: [Test data or placeholders]
Steps:
1. [Step 1]
2. [Step 2]
Expected Result: [Observable result]
Priority: [High / Medium / Low]
Test Type: [Positive / Negative / Boundary]
Status: Not Run
```

**What the AI should imitate from the example:** [Level of detail, wording, format...]

## A — Action

1. [Analyze the requirements and requested coverage]
2. [Generate exactly N distinct cases]
3. [Cover valid, invalid, empty-field, access-control, and other relevant scenarios]
4. [Write numbered steps and observable expected results]
5. [Return the result in the required format]

**Output columns / structure:**  
`[Column 1] | [Column 2] | [Column 3] | [Column 4]`

## R — Review

Before responding, verify that:

- [ ] Each case is traceable to a supplied requirement.
- [ ] The cases are distinct and do not repeat.
- [ ] Expected results describe observable behavior.
- [ ] No case is marked Passed/Failed without execution.
- [ ] Unknown behavior is marked as `Requires clarification`.
- [ ] The required quantity and output format are respected.
- [ ] [Additional review criterion]

**Correction:** if any check fails, [fix it before responding / briefly explain the change].
