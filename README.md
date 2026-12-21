# AI QA Skills

Agent skills and prompt templates for AI-assisted QA and prompt engineering.

## Contents

| Item | Description |
| --- | --- |
| [`prompt-router`](prompt-router/SKILL.md) | Main and only entry skill. Routes complex/specific work to `ricepot-prompt`, simple tasks to `star-prompt`, and content creation to `clear-prompt`. |
| [`ricepot-prompt`](ricepot-prompt/SKILL.md) | Turns input into a ready-to-use RICE-POT prompt: Role, Instructions, Context, Example, Parameters, Output, Tone. |
| [`star-prompt`](star-prompt/SKILL.md) | Turns input into a ready-to-use STAR prompt: Situation, Task, Action, Result. |
| [`clear-prompt`](clear-prompt/SKILL.md) | Turns input into a ready-to-use CLEAR prompt: Context, Limits, Examples, Action, Review. |
| [`ricepot-prompt/RICE-POT.md`](ricepot-prompt/RICE-POT.md) | Fill-in-the-blank RICE-POT template (Role, Instructions, Context, Example, Parameters, Output, Tone). |
| [`clear-prompt/CLEAR.md`](clear-prompt/CLEAR.md) | Fill-in-the-blank CLEAR template for scoped test cases. |
| [`star-prompt/STAR.md`](star-prompt/STAR.md) | Fill-in-the-blank STAR template for test plans. |

## How routing works

`prompt-router` is the main skill. Start with it:

- Complex, specific work (e.g. risk analysis, bug hunting) -> loads `ricepot-prompt`
- Simple tasks -> loads `star-prompt`
- Content creation -> loads `clear-prompt`

All skills ask all needed questions until the request and context are clear. Missing details are only suggested for approval; nothing is assumed or inferred.

Only `prompt-router` is exposed to the model for automatic invocation. `ricepot-prompt`, `star-prompt`, and `clear-prompt` set `disable-model-invocation: true`, so they are called only through `prompt-router`.

## Install the skills

With the [skills](https://skills.sh) CLI, globally:

```sh
npx skills add danielanayacardenas/ai-qa-skills -g
```

Or copy them manually:

```sh
git clone https://github.com/danielanayacardenas/ai-qa-skills.git
cp -r ai-qa-skills/prompt-router ai-qa-skills/ricepot-prompt ai-qa-skills/star-prompt ai-qa-skills/clear-prompt ~/.agents/skills/
```

`~/.agents/skills/` is shared by Agent Skills-compatible harnesses such as OpenCode and Codex. For Claude Code, copy the folders to `~/.claude/skills/`; OpenCode also reads `~/.config/opencode/skills/`.

## Usage

In OpenCode, start with the main skill:

> `@prompt-router` Do a risk-based analysis of the checkout flow.

`prompt-router` picks the best prompt technique and calls `ricepot-prompt`, `star-prompt`, or `clear-prompt` internally.

## Templates

Each prompt skill includes its fill-in-the-blank template next to `SKILL.md`:

- [`ricepot-prompt/RICE-POT.md`](ricepot-prompt/RICE-POT.md)
- [`star-prompt/STAR.md`](star-prompt/STAR.md)
- [`clear-prompt/CLEAR.md`](clear-prompt/CLEAR.md)

Replace every `[placeholder]` with your details and remove the bracketed hints before sending the prompt to your AI tool.

## License

MIT — see [LICENSE](LICENSE).
