# AI QA Skills

Agent skills and prompt templates for AI-assisted QA and prompt engineering.

## Contents

| Item | Description |
| --- | --- |
| [`prompt-router`](prompt-router/SKILL.md) | Main and only installable skill. Routes internally to RICE-POT, STAR, or CLEAR and returns a ready-to-use prompt. |
| [`prompt-router/references/ricepot-prompt.md`](prompt-router/references/ricepot-prompt.md) | RICE-POT instructions: Role, Instructions, Context, Example, Parameters, Output, Tone. |
| [`prompt-router/references/star-prompt.md`](prompt-router/references/star-prompt.md) | STAR instructions: Situation, Task, Action, Result. |
| [`prompt-router/references/clear-prompt.md`](prompt-router/references/clear-prompt.md) | CLEAR instructions: Context, Limits, Examples, Action, Review. |
| [`prompt-router/assets/RICE-POT.md`](prompt-router/assets/RICE-POT.md) | Fill-in-the-blank RICE-POT template (Role, Instructions, Context, Example, Parameters, Output, Tone). |
| [`prompt-router/assets/CLEAR.md`](prompt-router/assets/CLEAR.md) | Fill-in-the-blank CLEAR template for scoped test cases. |
| [`prompt-router/assets/STAR.md`](prompt-router/assets/STAR.md) | Fill-in-the-blank STAR template for test plans. |

## How routing works

`prompt-router` is the only skill and handles routing internally. Start with it:

- Complex, specific work (e.g. risk analysis, bug hunting) -> RICE-POT
- Simple tasks -> STAR
- Content creation -> CLEAR

The router loads the matching reference file from its own folder. No other skills are installed or required. It asks all needed questions until the request and context are clear. Missing details are only suggested for approval; nothing is assumed or inferred.

## Install the skills

With the [skills](https://skills.sh) CLI, globally:

```sh
npx skills add danielanayacardenas/ai-qa-skills -g
```

Only `prompt-router` is discovered and installed. Or copy it manually:

```sh
git clone https://github.com/danielanayacardenas/ai-qa-skills.git
cp -r ai-qa-skills/prompt-router ~/.agents/skills/
```

`~/.agents/skills/` is shared by Agent Skills-compatible harnesses such as OpenCode and Codex. For Claude Code, copy the folder to `~/.claude/skills/`; OpenCode also reads `~/.config/opencode/skills/`.

## Usage

In OpenCode, start with the main skill:

> `@prompt-router` Do a risk-based analysis of the checkout flow.

`prompt-router` picks the best prompt technique internally and returns the corresponding prompt.

## Templates

Each prompt framework has its fill-in-the-blank template under `prompt-router/assets/`:

- [`prompt-router/assets/RICE-POT.md`](prompt-router/assets/RICE-POT.md)
- [`prompt-router/assets/STAR.md`](prompt-router/assets/STAR.md)
- [`prompt-router/assets/CLEAR.md`](prompt-router/assets/CLEAR.md)

Replace every `[placeholder]` with your details and remove the bracketed hints before sending the prompt to your AI tool.

## License

MIT — see [LICENSE](LICENSE).
