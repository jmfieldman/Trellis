# Executing a sprint

Build the steps the user asked for. If they named a sprint without steps, do all of its unchecked steps.

## Before starting

- **Read** the sprint file, the shared constraints in `plan.md`, recent log entries, and the code involved. If the sprint has no steps yet, or has a blocking question, that is planning work: say what is missing, and do it only if the user's request covers it.
- **Check the branch.** Work on a feature branch. If you are on the default branch, create one.
- **Check for existing changes.** Leave the user's uncommitted work alone: don't stash, revert, or commit it. If it overlaps files you need to edit, ask before continuing. The exception is this feature's own documents in `<root>`: commit those first, by themselves.
- **Know the starting point.** Run the project's checks so you can tell existing failures from ones you cause.

## For each step

1. **Implement the outcome the step describes.** If the instructions don't fit the code, follow the intent. Stay within the step; note unrelated problems instead of fixing them.
2. **Verify it.** Run the check the step names, plus the project's relevant tests, type checks, and linters. Confirm that new tests can fail for the reason they exist. Fix the code rather than loosening the test.
3. **Review it** if it is high risk (see below), and fix what is confirmed.
4. **Commit** the code with its checkbox ticked. Stage files by name, and explain the reason in the message when it isn't obvious. Every commit passes the project's hooks and checks. If a step can't pass alone, combine it with the step that completes it; don't use `--no-verify`.

Record a finding in the log only if it changes later work. If it changes this sprint or the plan, update those documents in the same commit. There are no separate execution records: commits, tests, and the checklist are the record.

Continue through the requested steps without checking in, unless you reach a stopping point below.

## Who does the work

Work directly by default. Use a subagent for a step when it is large enough that its details would crowd out the rest of the sprint, and give it the goal, constraints, relevant files, verification, and commit rules. Inspect its diff and results before moving on, because its report is not proof.

Run steps in parallel only when they are independent and each has its own worktree. One session writes to `<root>` at a time.

## When to review

- **High-risk steps:** an independent review before moving on, whether or not the plan marked them. Judge by what the diff does.
- **Other steps:** your own read of the diff and the checks are enough.
- **End of a sprint:** an independent review of the whole sprint's diff, looking for problems between steps. Skip it if every step was already reviewed and the steps barely interact, and say you did.

Dispatch reviews from the main session as [review.md](review.md) describes.

## When to stop and ask

- The goal can't be met without changing the design, or a consequential choice belongs to the user.
- The step needs an edit the project reserves for someone else, or an action with outside effects the user hasn't approved.
- A check still fails after real attempts to understand it, or a required check can't be run here and nothing equivalent can.
- A review shows that the approach is wrong, not just the code.

Leave the work in a clear state and say what is committed, what isn't, what you found, and what you recommend. Don't tick the step.

## Finishing

When the last step is done, run the full checks, confirm the sprint's own definition of done, and do the sprint review. Then tick the sprint in `plan.md`, adjust later sprints if this one changed them, and commit that together with any review fixes. Report anything that couldn't be verified.

Pushing, opening a pull request, merging, and deploying are the user's call.
