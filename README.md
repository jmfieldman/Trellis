# Trellis

A manually invoked skill for taking a large feature from rough idea to shipped code with a coding agent. Trellis keeps the design, the plan, and the reasons behind them in your repo, so the work survives across sessions and you keep control of the decisions that matter.

## When to use it

Use Trellis when a feature is too big for one session: several sprints of work, design decisions you want recorded, or risk that deserves independent review.

For anything smaller, ask the agent directly or use its built-in plan mode.

## How it works

Invoke `trellis` and say what you want in plain language.

| Mode | Example |
|---|---|
| **Design** | "Use trellis to design refunds in `docs/features/refunds/`. Here's the brief…" |
| **Plan** | "Turn the refunds design into sprints and detail the first one." |
| **Review** | "Get an independent review of the refunds plan and fix what it finds." |
| **Execute** | "Build sprint 2 of refunds." |

Trellis does what you asked and then stops. Ask for several modes at once and it carries on through them.

Each feature has one directory:

```
docs/features/refunds/
├── design.md        what the system is, and why
├── plan.md          sprint list, shared constraints, risks
├── log.md           decisions and discoveries
└── 01-<topic>.md    one per sprint, written when that sprint is next
```

## What it insists on

- **You make the consequential decisions.** The agent brings options and a recommendation, settles routine choices itself, and marks which decisions were its own.
- **Risky assumptions get tested first.** If the design depends on how something outside it behaves, the agent runs an experiment before planning around it.
- **Only the next sprint is detailed.** Later ones stay as outcomes until earlier work has taught you what they need.
- **Review follows risk.** A reviewer with fresh context checks high-risk steps and each finished sprint, and can run tests.
- **Every commit passes.** Each step is one reviewable commit with the project's checks green.

## Installing

Copy or link the `trellis/` directory into your agent's skills directory. For Claude Code:

```bash
ln -s "$(pwd)/trellis" ~/.claude/skills/trellis
```

The skill is plain Markdown. It uses subagents for independent review; without them, the agent reviews its own work and tells you so.

## Standing instructions

Trellis reads `~/.trellis/instructions.md` for all your projects and `<repo>/.trellis/instructions.md` for one. What you say in the conversation takes priority over both. For example:

> Draft first. Don't wait for me to confirm the framing; I'll react to the file.

## Plans from the earlier version

Trellis still works with plans that use `overview.md`, `decisions.md`, `status.md`, and `progress.md`. It leaves their layout alone unless you ask it to convert them.

## Repository layout

```
trellis/
├── SKILL.md                  modes, files, and principles
├── agents/openai.yaml        disables implicit invocation in Codex
└── references/
    ├── planning.md           designs, sprint plans, and the log
    ├── execution.md          building and committing steps
    └── review.md             arranging and performing reviews
```

## License

See [LICENSE](LICENSE).
