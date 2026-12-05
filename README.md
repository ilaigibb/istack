# istack

ilai's global agent instructions and skills. Laid out like Theo's fleet repo
and forked from [tstack](https://github.com/t3dotgg/tstack).

```
CLAUDE.md          global instructions for Claude Code
GEMINI.md          global instructions for Antigravity
AGENTS.md          how to work in this repo
skills/universal/  skills every agent gets (list in its README)
```

## Install

Skills and the Claude instructions read straight from this checkout, so edits apply right away.

- `~/.claude/CLAUDE.md` is one line, `@~/istack/CLAUDE.md`, which Claude Code
  imports.
- `~/.gemini/GEMINI.md` is a copy of `GEMINI.md`, because Antigravity does not
  resolve `@` imports. Copy it again after editing. (A symlink would need
  Windows Developer Mode.)
- Each `skills/universal/<name>` folder is linked into `~/.claude/skills/`.
- Antigravity loads `skills/universal` through `~/.gemini/config/skills.json`
  (`{"entries": [{"path": "C:\\Users\\ilai\\istack\\skills\\universal"}]}`).
  It skips junctions on Windows.

## Update from tstack

```bash
git fetch upstream
git merge upstream/main
```

tstack keeps skills in `skills/<name>`. Git follows the move to
`skills/universal/` when merging, so upstream edits still land.

## License

[MIT](LICENSE)
