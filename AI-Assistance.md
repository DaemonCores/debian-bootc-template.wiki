# Working with an AI assistant

A fork can be driven by an AI coding assistant out of the box. Everything is in the repository, nothing depends on a personal setup.

| File | Role |
|---|---|
| `CLAUDE.md` | Short rules loaded at the start of a session: English only, `make check` before commits, nothing hard-coded, documentation in the wiki. |
| `.claude/skills/image-template/` | Where to change what (image, package, variant, boot test) and the rules that matter to the shared pipeline. |
| `.claude/skills/docs/` | Wiki-first documentation, markdown header and footer, what never goes in docs. |
| `.claude/skills/handoff/` | The three wiki pages that keep the project memory: current state, report with proof, decisions. |
| `.claude/hooks/pre-commit-check.sh` | Runs `make check` before a `git commit` and refuses it when a gate fails. |
| `.claude/settings.json` | Wires the hook. |

The hook is the only enforcement. It is local to the repository and never blocks anything but a commit; set `CLAUDE_QUALITY_HOOKS=0` to switch it off. Nothing here carries a personal rule, host name or path: adapt the skills to your own conventions.
