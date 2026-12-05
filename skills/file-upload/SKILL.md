---
name: file-upload
description: Upload any local file—such as a screenshot, screen recording, log, document, Markdown file, config, build artifact, or archive—to the user's public file host and return a permanent public URL. Use when the user asks to upload a file or when a public file URL is needed for a pull request description.
---

# File upload

Upload screenshots and screen recordings directly to GitHub with `gh --attach`. GitHub hosts the attachment and displays it in the PR. No file-host token or separate upload step needed.

Check `gh pr edit --help` for `--attach` before uploading. If it is missing, update GitHub CLI to a version that supports it. Use an authenticated account with write access to the target repository. Uploads support GitHub.com and GHE.com, but not GitHub Enterprise Server or GitHub App tokens.

## Upload

Append a screenshot or recording to an existing PR:

```bash
gh pr edit <pr-number-or-url> --attach './screenshot.png#Description of the screenshot'
gh pr edit <pr-number-or-url> --attach ./recording.mp4
```

- Without a body flag, the existing PR description stays intact and the attachment is appended.
- Repeat `--attach` for multiple files, up to 50 per command.
- Supported files are `png`, `jpg`, `jpeg`, `gif`, `webp`, `svg`, `mp4`, `mov`, and `webm`. This flow does not upload logs, documents, configs, or archives, or provide a standalone public file host.
- Put image alt text after `#` and quote the whole argument. Videos cannot take alt text.
- If an upload fails, inspect the PR before retrying. Earlier attachments may already have been saved even when the command exits with an error. Retry only the missing files.

## Use the attachment in GitHub

To place attachments within a PR description, write the complete body to a temporary Markdown file and reference the local files where they belong:

```markdown
![Updated login screen](./screenshot.png)

![Screen recording](./recording.mp4)
```

Then upload with that body:

```bash
gh pr edit <pr-number-or-url> --body-file pr-body.md --attach ./screenshot.png --attach ./recording.mp4
```

`--body-file` replaces the description, so preserve the existing text when adding to a PR. Attachment paths and Markdown paths resolve from the directory where `gh` runs. GitHub CLI rewrites matching references to the uploaded URLs.

Images display inline. A video on its own line renders as a player. No GIF preview needed.

`--attach` also works with `gh pr create` and `gh pr comment`, and the equivalent issue commands. Include attachments in the create command when opening a PR.

Read back the saved body with `gh pr view <pr-number-or-url> --json body --jq .body` if you need the attachment URLs. Use the URLs GitHub returned directly.

Only if an attachment command fails or behaves unexpectedly, consult [Attaching files with GitHub CLI](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli), reading the section relevant to the failure. This troubleshooting-only guidance applies to attachment documentation consulted for this skill. It does not restrict reading GitHub CLI docs for other tasks.
