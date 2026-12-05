---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in two delegates to help with the user's request, usually for review
or feedback: Claude Opus and Gemini Neon, both at high reasoning effort. If
the user's instructions name other council members, use those instead.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If a member is unavailable, report it instead of
substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only, but let them run and test the code and ask you
questions. Collect their responses and summarize the useful findings,
disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10, where 1 means
throw it away and 10 means there is no reason not to merge. If the user gives a
rubric ("how likely is ilai to be happy with this", or several scores), score
that instead.

A number after council is the bar: "council 9" means the work is not done
until every delegate scores 9 or higher. With no number, the bar is 8.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| Gemini Neon | 8/10 | 10/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh
review after. Stop when every delegate meets the bar. Fix only real bugs
between rounds; nits do not earn another round.

Stop after 3 rounds even if the bar is not met, and also stop early when a
round makes no progress (scores flat, the same findings again) or the diff has
grown well past what the request needs. Report the scores, what is still
open, and why you stopped. The user decides from there.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.
