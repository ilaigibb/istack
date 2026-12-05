# universal

Skills every agent gets: Claude Code and Antigravity.

From [tstack](https://github.com/t3dotgg/tstack):

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `council` | "council" | Gets review from models of different providers, and loops until they agree. |
| `review-loop` | "review loop" | Reviews a change with Gemini 4 Neon in a loop, 3 rounds by default. Was `sol-loop`. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Changed from tstack: `sol-loop` became `review-loop` (Gemini Neon instead of Sol),
`council` is Opus and Gemini with a 3 round cap, `babysit-pr`
ignores CodeRabbit's quota notices, and proof comments end with a small
attribution line.

Others:

| Skill | Source | What it does |
|---|---|---|
| `html-communication` | Theo's postplan package, plus a chart section | Writes plans, reports and comparisons as HTML pages on Postplan. |
| `postplan-read` | Theo's postplan package | Reads a postplan.dev link. |
| `file-upload` | ilai | Uploads a file to a public host and returns its URL. |
| `find-skills` | ilai | Finds and installs skills. |
| `mattpocock-code-review` | [mattpocock/skills](https://github.com/mattpocock/skills) | Reviews a branch against the repo's standards and its spec. |
| `mattpocock-diagnosing-bugs` | mattpocock/skills | A diagnosis loop for hard bugs and regressions. |
| `mattpocock-wizard` | mattpocock/skills | A bash wizard for steps only a human can do. |
| `mattpocock-writing-for-agents` | mattpocock/skills | How to write skills and agent instructions. |
| `pstack-blast-radius` | [pstack-claude](https://github.com/michael-denyer/pstack-claude), a port of poteto's pstack | Finds what a change could break outside its diff. |
| `pstack-technical-writing` | pstack-claude | A layered technical-writing standard. |

Third-party skills keep their source as a name prefix, so it's clear where to
look for upstream updates.
