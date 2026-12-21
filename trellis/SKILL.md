---
name: trellis
description: Design, plan, review, and execute a feature too large for one session, using durable documents, independent review, and small commits.
disable-model-invocation: true
---

# Trellis

Trellis takes a large feature from rough idea to shipped code. It keeps the design, the plan, and the reasons behind both in the repo, so work survives across sessions and the user stays in control of the decisions that are theirs.

If the request would fit comfortably in one session, say so and suggest doing it directly or in plan mode. Continue with Trellis if the user still wants it.

## Modes

Infer the mode from the user's wording. Ask only if two modes would lead to materially different work.

| The user wants to… | Mode | Read |
|---|---|---|
| Start or develop a design; settle its open questions | design | [planning.md](references/planning.md) |
| Turn a design into sprints; detail or re-slice a sprint | plan | [planning.md](references/planning.md) |
| Get an independent read on a design, plan, or diff | review | [review.md](references/review.md) |
| Build some or all of a sprint | execute | [execution.md](references/execution.md) |

Read the reference for the current mode, plus the project's own conventions (`CLAUDE.md`, `AGENTS.md`, or equivalent). Do what was asked, then stop: finishing a design does not start a plan, and finishing a plan does not start coding. When the user asks for several modes at once ("review it and fix what you find", "plan the next sprint and build it"), carry on through them.

## Files

Everything lives in one feature directory chosen by the user, called `<root>` here:

```
<root>/
├── design.md        what the system is, and why
├── plan.md          sprint list, shared constraints, risks
├── log.md           decisions and discoveries, newest last
└── NN-<topic>.md    one per sprint, written when that sprint is next
```

If the user names a file, its parent directory is `<root>`. Each fact has one home; link to it instead of repeating it.

**Plans from the earlier Trellis** use `overview.md`, `decisions.md`, `status.md`, and `progress.md`. Work with those files as they are: `overview.md` serves as `plan.md`, and `decisions.md` as `log.md`. Keep existing progress lists accurate, but don't add new bookkeeping. Convert the layout only if the user asks.

## Principles

**The user owns consequential choices.** Those are product behavior, scope, cost, security and privacy posture, public contracts, data that is hard to migrate, and anything expensive to reverse. Present the real options, recommend one, and wait. Settle routine choices yourself from the code and conventions, and log the ones a later reader would ask about. Never present your own choice as the user's.

**Test risky assumptions before building on them.** If the design depends on how an outside tool, API, platform, or existing subsystem behaves, find out by running something. A ten-minute experiment is worth more than several rounds of planning around a guess.

**Detail only what is next.** Later sprints will change because of what earlier ones teach. Give them an outcome and their dependencies, nothing more.

**Documents describe the present.** When a decision changes, replace the old text everywhere it appears. The log and git hold the history.

**Write as little as does the job.** Leave out any section, table, or entry that a future reader wouldn't miss. If the paperwork is growing faster than the understanding, cut it.

**Review with fresh eyes, in proportion to risk.** A reviewer who hasn't seen the author's reasoning finds different problems. Spend that effort where mistakes are costly.

## User instructions

If present, apply `~/.trellis/instructions.md`, then `<repo>/.trellis/instructions.md`, then what the user says in this conversation. Later sources win. Pass anything relevant to subagents, which cannot see this conversation.

## Ending a turn

Tell the user what changed, what was learned, any choices you made for them that they might want to reverse, and the most useful next step. Keep it short; they can open the files.
