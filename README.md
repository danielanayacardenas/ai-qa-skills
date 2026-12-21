# AI QA Skills

Agent skills and prompt templates for AI-assisted quality assurance.

## Contents

| Item | Description |
| --- | --- |
| [`skills/ricepot-prompt`](skills/ricepot-prompt/SKILL.md) | Agent skill that turns rough input into a ready-to-use RICE-POT prompt. |
| [`templates/RICE-POT.md`](templates/RICE-POT.md) | Role · Instructions · Context · Example · Parameters · Output · Tone — deterministic prompts for technical tasks. |
| [`templates/CLEAR.md`](templates/CLEAR.md) | Context · Limits · Examples · Action · Review — scoped, consistent test cases. |
| [`templates/STAR.md`](templates/STAR.md) | Situation · Task · Action · Result — test plans from requirements and context. |

## Install the skill

With the [skills](https://skills.sh) CLI, globally:

```sh
npx skills add danielanayacardenas/ai-qa-skills -g
```

Or copy it manually:

```sh
git clone https://github.com/danielanayacardenas/ai-qa-skills.git
cp -r ai-qa-skills/skills/ricepot-prompt ~/.agents/skills/
```

`~/.agents/skills/` is shared by Agent Skills-compatible harnesses such as OpenCode and Codex. For Claude Code, copy the folder to `~/.claude/skills/`; OpenCode also reads `~/.config/opencode/skills/`.

## Usage

Give the skill a short or rough prompt:

> `@ricepot-prompt` Write a prompt for testing the checkout flow.

If the input is too short or ambiguous, the skill asks 1–3 clarifying questions first. Otherwise it returns only the finished prompt, structured as:

- **R — Role**
- **I — Instructions**
- **C — Context**
- **E — Example**
- **P — Parameters**
- **O — Output**
- **T — Tone**

The result is specific, imperative, self-contained, and written in the input's language.

## Templates

The `templates/` folder contains full fill-in-the-blank prompt templates. Replace every `[placeholder]` with your details and remove the bracketed hints before sending the prompt to your AI tool.

## License

MIT — see [LICENSE](LICENSE).
