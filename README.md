# prompting

Reusable instructions for AI assistants (mainly Claude): pick one, paste it into your project instructions or chat, then add your task and project context.

## Structure

```text
.
├── README.md
├── LICENSE            # GPL-3.0
├── generalpc.md       # current general-purpose instruction (Indonesian-friendly, Sonnet 5.5)
├── TOP/               # curated, active instructions
└── archive/           # older prompts, kept for reference
```

## Start here

[`generalpc.md`](generalpc.md) is the default pick. It covers code, GitHub push, connected apps, web fetch, text humanizing, explanations, and slides. A PARAMS block at the top can be edited or deleted line by line.

## TOP

| File | Notes |
| --- | --- |
| [`Aclaude-agent-general`](TOP/Aclaude-agent-general) | General version of the agent instruction, same family as `generalpc.md` |
| [`A-claude-agent`](TOP/A-claude-agent) | Baseline dev agent, no cross-chat memory |
| [`Aclaude-best-without-claude.md`](TOP/Aclaude-best-without-claude.md) | Memory kept outside the repo (PROJECT STATE), nothing extra committed |
| [`Awesome-claude-ultimate`](TOP/Awesome-claude-ultimate) | Memory in `CLAUDE.md` inside the repo |
| [`Awesome-instructions-ultimate`](TOP/Awesome-instructions-ultimate) | `CLAUDE.md` memory plus resilience for cut-off chats |
| [`Agent-dev`](TOP/Agent-dev) | Dev agent instruction |
| [`dev-agent`](TOP/dev-agent) | Dev agent instruction, full version |
| [`dev-agent-lite`](TOP/dev-agent-lite) | Dev agent instruction, lighter |
| [`dev-agent-sharp-lite`](TOP/dev-agent-sharp-lite) | Dev agent instruction, sharper and lighter |
| [`static website project hosted on GitHub`](<TOP/static website project hosted on GitHub>) | Building and maintaining a static website on GitHub |

## Archive

Older prompts, no longer maintained: [`archive/`](archive/) (`devmodec.md`, `generalv2pctop.md`, `genpc3topen.md`, `ROLE SENIOR SOENG.md`, `template use for projects.md`).

## Quick start

1. Open the instruction that matches your task.
2. Copy it into your AI tool's project instructions or chat.
3. Edit or delete the PARAMS lines you don't need.
4. Add your goal, project details, and constraints.

Prompts are starting points, not guarantees. Specific context and clear goals give better results.

## License

Released under the [GNU GPL v3.0](LICENSE).
