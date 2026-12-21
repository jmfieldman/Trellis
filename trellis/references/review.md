# Independent review

## Arranging a review

Dispatch a fresh subagent from the main session, not a fork that inherits this conversation. Give it:

- the absolute path to this file, telling it to follow "For the reviewer";
- what to review: file paths, or the exact commit range, or "uncommitted changes" with the relevant files;
- the documents that say what the work should achieve;
- any user instructions that apply;
- the areas of highest risk, if there are any.

Leave out your own conclusions and your defense of the work; they defeat the purpose. One reviewer is normally enough. For work with separate high-stakes concerns, such as security and data migration, use one for each.

If subagents aren't available, review the work yourself and tell the user it was not independent.

## Acting on the findings

Check each finding against the source before acting, because reviewers can be confidently wrong. Then:

- **Confirmed:** fix it, if fixing is in scope. If the user asked only for a review, report it instead.
- **Needs a consequential choice:** take it to the user with a recommendation.
- **Wrong or not worth doing:** drop it, with a brief reason in your report.

After fixing something serious, have the fix reviewed too, since fixes introduce bugs of their own. If a second review still finds serious problems, reconsider the approach and tell the user.

Give the user the findings and what happened to each. Save the review to a file only if they ask or if someone will act on it in another session.

---

## For the reviewer

Find the problems that would matter most if nobody caught them. Read the material and enough of the surrounding code and documents to judge it. Verify claims instead of trusting them, including claims in the plan.

Don't edit the work, the plan, or git history. You may run tests and write small experiments, but put anything you create in a temporary directory outside the repo.

**For a design or plan, ask:**

- What does this assume about the codebase or outside systems, and is it true? Check what you can.
- What happens on failure, retry, concurrent use, partial success, and upgrade from what exists today?
- Do the parts agree with each other, and does each sprint get what it needs from earlier ones?
- What is missing, and what could be removed?
- Are the open questions framed correctly? Recommend an answer where the evidence supports one.

**For a diff, ask:**

- Does it achieve the stated outcome and respect the constraints?
- Which inputs, orderings, or failures break it? Try the promising ones.
- Would the tests fail if the behavior were wrong?
- Does it create security, data, performance, or compatibility problems?
- Does it fit the codebase, and is it simpler than the alternatives?

For each finding, give its location, what goes wrong and under what conditions, how you know (reproduced, read in the code, or suspected), and what you recommend. Rank them:

- **Serious:** breaks the outcome, loses or exposes data, or invalidates the approach.
- **Should fix:** a real defect with limited impact.

Leave out style preferences and minor wording. Mention a documentation mismatch only if it would mislead later work. If you find nothing significant, say so and state what you checked and what you couldn't.
