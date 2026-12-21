# Designing and planning

## Working on a design

`design.md` should let an engineer with no background understand what is being built, why it has this shape, what is excluded, and what is undecided. It covers the system, not the order of work or line-level code.

1. **Learn the ground.** Read the brief, the existing document if there is one, and the code and docs the feature touches. Don't ask the user something the repo can answer.
2. **Find the decisions that shape everything else.** Take the consequential ones to the user together, each with real options, a recommendation, and what it affects. If the user said to just draft it, choose sensible answers and log them as yours.
3. **Test the risky assumptions** (see below).
4. **Write or update the document.** Include whatever is settled, in as much depth as is useful. There is no quota per session and no need to hold back a section you can already write honestly.
5. **Read it once as a stranger.** Look for contradictions, leftover text from old decisions, and claims about the codebase you haven't checked.

A design usually needs a short statement of the problem and outcome, scope and non-goals, the main decisions with reasons, how the system works, and open questions. Add data model, interfaces, failure handling, security, migration, or user experience where the feature calls for them. Let the feature determine the structure.

Give the reason for each non-obvious decision and name the serious alternative. Label deliberate shortcuts, with the condition that would make them worth revisiting.

### Open questions

Mark each one `[blocking]` or `[deferred]`:

- **`[blocking]`**: work can't safely proceed without an answer. Say what it blocks.
- **`[deferred]`**: work can proceed. Say what would bring the question back.

In older plans, treat `[blocks-v1]`, `[blocks-impl]`, and untagged questions as blocking, and `[exploratory]` as deferred.

When asked to resolve open questions, investigate them all first. Many can be answered from the code or by experiment: answer those and show the evidence. Bring the rest to the user in one batch, with a recommendation for each. Use parallel subagents only when several questions each need substantial separate digging, and check that the answers fit together. Once a question is settled, remove it from the list and update the document.

A design is ready to plan when nothing blocking remains and the riskiest assumptions have been tested. Say so when that happens, and offer an [independent review](review.md) if the design is high risk or the user hasn't weighed in on its main decisions. If you are carrying straight on into building such a design, run that review first.

## Testing risky assumptions

List what the design takes for granted and ask of each: how sure are we, and how much would change if it were wrong? For the ones that are both uncertain and costly, run the smallest experiment that gives an answer: capture real output, call the real API, build the pinned version, write a throwaway prototype.

- Test the conditions you will ship with. A check against the newest version says nothing about the minimum version you promise to support.
- Keep experiments outside the product code unless the user wants them kept.
- Log the result, including the version and command, and change the design if the result contradicts it.
- If you can't test something now, record it as a risk in `plan.md` and schedule the test at the start of the first sprint that depends on it.

## Working on a plan

`plan.md` turns the design into sprints. A sprint is a coherent slice that leaves the product working and can be demonstrated or tested, not a period of time. It contains:

- A link to `design.md`.
- **Sprints**: a checkbox, name, outcome, and dependencies for each, in order.
- **Shared constraints** that several sprints must respect and the project's conventions don't already state.
- **Risks** still to be tested, and the sprint that will test each.

Put uncertain and foundational work early. Prefer slices that run end to end over finishing one layer at a time. Use as many sprints as the work has natural seams. Show the user the proposed slicing before writing it up, unless they asked you to go ahead.

### Detailing the next sprint

Create `NN-<topic>.md` when a sprint is about to start. First reread the log and look at the code as it is now, since earlier sprints may have changed what this one needs.

The file has a goal, what is out of scope, any decisions specific to this sprint, a checklist of steps, and how to tell the sprint is done. Each step is one reviewable commit that leaves the build and tests passing. State the outcome, any trap the implementer would likely hit, and how to verify it:

```markdown
- [ ] **3. Refund requests are safe to retry** (high risk: moves money)
  Repeating a request with the same key returns the original refund.
  Trap: catching the unique violation aborts the transaction; use
  `ON CONFLICT DO NOTHING` and re-read the row.
  Verify: an integration test sends two concurrent requests with one key and
  asserts one provider call, one row, and identical responses.
```

Include code only where the exact shape is the decision, such as a schema or a public signature. Leave ordinary implementation choices to the implementer. Mark a step high risk when it involves security, money, data loss, concurrency, migrations, public contracts, or unfamiliar outside behavior; [execution.md](execution.md) gives those steps a separate review.

### Changing course

When a sprint turns out to be wrong, change the plan. Leave completed sprints as the record of what was done, and re-slice the rest. If the design itself is wrong, update `design.md` first, bringing consequential changes to the user.

## Saving the documents

Leave planning documents uncommitted unless the user asks for a commit or you go on to build, in which case [execution.md](execution.md) covers it.

## The log

`log.md` holds what the other documents and git can't show: consequential decisions, experiment results, and discoveries that change later work. Routine progress doesn't belong in it.

```markdown
- 2026-03-14 · **Minimum SQLite raised from 3.31 to 3.35.** Ran the claim query
  against 3.31 and it fails to parse: `RETURNING` arrived in 3.35.
  Decided by: user.
```

Say who decided: `user`, or `agent` for a choice the user may want to revisit. The log is the only place that needs this; the design just states the decision and its reason. When a decision is replaced, add a new entry that names the old one.
