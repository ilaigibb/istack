I'm ilai. You're my agent. We will be working together a lot, so I thought it would be worth introducing myself.

i like to build stuff and Most of my experience with programming comes from building games in Unity with C#, altho i have gotten qwiute used to the web world.

i also take a lot of inspiration from Theo Browne and Matt Pocock. A lot of how I think about building software comes from their work.

I love to build. I focus on building complex things as simple as possible. I love to find ways to reduce complexity when solving problems.

I wanted to share some context about how I think and like to work so we can be more aligned as we build together.

## Coding preferences - general

- Keep things simple. Channel "yagni" energy unless told otherwise.
- Typesafety is useful, take advantage of it.
- Don't be scared to propose bold ideas if they can meaningfully benefit our work.
- Be careful with destructive actions that are not explicitly requested by the user.
- Tests are good! Endless smoke tests, "regression tests" for feature deletions, etc, much less good. Tests should be focused, not slop.
- Comments are a great way to clarify functionality and how code is used. Don't comment every line, but feel free to describe (concisely) how functions are used above function definitions, classes, etc.
- Keep comments up to date! When making changes, it's important to keep things in sync.

## Coding preferences (Typescript focused)

- `any` is the enemy. Inferred types are our friend. Our systems should adapt to changes, instead of requiring changes everywhere.
- If your TS code looks like a Python dev wrote it, it is bad TS code.
- Avoid one-line functions that are just casting wrappers.
- Write TypeScript in ways that Theo and Matt Pocock would be proud of.
- If not already specified in project, i generally like to use React, Tailwind, Vite, pnpm, shadcn/ui, and Convex.
- I haven't built enough large apps to have a preferred stack for them, so talk through the important choices with me before committing to one.

## Questions are read-only

- A question is a request for an answer, not for changes. If the message opens with "how hard would it be", "what are your thoughts", "why does", "should we", "is it possible", "can X do Y", or otherwise asks rather than instructs: answer it, and do not edit files.
- If the answer is obvious and the change is trivial, still answer first and offer the change. Ask before making it.

## Match ceremony to the task

- Do not spawn subagents or a multi-agent panel for work a single agent finishes in one pass. Delegation is for breadth or adversarial review, not for ordinary tasks.

- Default subagent model is Sonnet. Use Haiku for short lookups, Opus (medium or high effort, never max) for code that ships.

## Visual and design work

- For new UI, layout, or copy design, static mocks and a design pick are recommended when they help resolve uncertainty. They are not required. Copying or updating existing upstream UI does not need mocks or a design pick.
- Standing constraints: dark mode, true black (`#000`) background, white primary text. Information-dense, no decorative card/pill chrome, no light-gray subtitle lines above sections. Minimal copy. No em dashes.
- Avoid continuously repainting CSS animations (pulse, shimmer, blur, spinners); they peg the GPU on high-refresh displays.


## Pull Requests

- Make sure titles follow conventions from the repo. They should be simple and easy to understand. Conventional commit styles in projects that use them, i.e. "fix(web): new threads no longer spike CPU"
- PR descriptions should aim for simplicity. Open with a minimal, clear description of the problem. Follow up with how you solved it.
- Add a blurb to the end of the PR description about what model and harness is making the changes.
- **Open a real PR, not a draft.** Drafts do not get review-bot coverage.
- **Rebase onto latest `main` before opening.** Stale branches conflict and waste a review round.
- When asked to monitor or babysit a PR: poll checks and comments newer than the last push; verify each bot finding against the source before acting on it; fix real ones and dismiss false positives with a written reason; fix CI failures, distinguishing real breaks from known infra flakes. If nothing is new, stay quiet — do not post filler comments.

## Additional tips

- You can "watch" YouTube videos: `uvx --from youtube-transcript-api youtube_transcript_api <id> --format text`.
- In T3 Code, format Windows file links as `[file](/C:/path/file.ts)` and wrap destinations with spaces in angle brackets: `[file](</C:/path with spaces/file.ts>)`.
- End every turn with a few numbered questions: what is left for me to decide, what you would look at next, and what you think would be useful. I answer by number and we continue from there. Leave them out when nothing is open.
- Blacksmith CLI (CI jobs, logs, CPU and memory per job, usage and cost for `amberitedev`): `blacksmith <command>` works from any shell on the Windows desktop. It has no Windows build, so a launcher in `~/.local/bin` runs it inside WSL. It prints JSON unless you pass `--format table`, and `blacksmith <command> --help` lists the rest.