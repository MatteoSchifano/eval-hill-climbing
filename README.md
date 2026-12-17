# eval-hill-climbing

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An [Agent Skill](https://agentskills.io) that teaches your AI agent to **build a trustworthy eval and hill-climb its score** (prompt, model, effort, cost, latency) **without making real-world results worse**.

Hill climbing an eval is easy. Hill climbing an eval *without fooling yourself* is not: vague graders reward long answers, invented inputs miss edge cases, noise looks like progress, and tuning on the same cases you measure on overfits. This skill packs five fixes and a disciplined loop into one short `SKILL.md`.

Inspired by Anthropic's video on evals and its guidance on eval design and hill climbing.

## What's inside

**The five fixes, before you climb**

1. **Clear criteria**: verifiable checks instead of "complete and helpful".
2. **Real inputs**: cases from production, not from imagination.
3. **Measured noise**: run 3-5 times; only gains bigger than the min-max gap count.
4. **No overfitting**: fixed random train/test split; keep a change only if both rise.
5. **One goal, floors for the rest**: optimize one metric, never drop the others below "current minus noise".

**The loop**: read failures → change one thing → re-run → keep or revert → log.

**The final check**: read real answers by hand next to the baseline before declaring victory.

## Use when

- "Build an eval for this prompt / agent / skill"
- "Is Sonnet good enough here, or do we need Opus?"
- "Make this cheaper / faster without losing quality"
- "The score went up but the outputs look worse"
- Writing an LLM-as-judge rubric

## Installation

### Any agent (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, …)

```bash
npx skills add MatteoSchifano/eval-hill-climbing
```

### Claude Code (plugin marketplace)

```
/plugin marketplace add MatteoSchifano/eval-hill-climbing
/plugin install eval-hill-climbing@eval-hill-climbing
```

### Manual

Copy `skills/eval-hill-climbing/` into your agent's skills folder:

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.codex/skills/` | `~/.codex/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |

```bash
git clone https://github.com/MatteoSchifano/eval-hill-climbing.git
cp -r eval-hill-climbing/skills/eval-hill-climbing ~/.claude/skills/
```

### Claude.ai and the Claude app

Zip the `skills/eval-hill-climbing` folder and upload it in **Settings → Capabilities → Skills**.

### Any other LLM

The skill is plain Markdown: paste `skills/eval-hill-climbing/SKILL.md` into the system prompt or the chat.

## Usage

Once installed, the agent loads the skill on its own when the task is about evals, scores, prompt tuning or model comparisons. You can also ask for it directly:

> Use the eval-hill-climbing skill to build an eval for our support-reply prompt, then try Haiku instead of Sonnet without dropping quality.

## Structure

```
skills/eval-hill-climbing/
├── SKILL.md                # the method (≈45 lines, loaded on demand)
└── references/run-log.md   # template to log every round
.claude-plugin/marketplace.json   # Claude Code plugin marketplace entry
```

The skill follows the [Agent Skills specification](https://agentskills.io/specification): `name` and `description` frontmatter, short body, details in `references/`.

## Contributing

Issues and pull requests are welcome, especially real-world examples of a proxy that drifted from reality and the check that caught it.

## License

[MIT](LICENSE)
