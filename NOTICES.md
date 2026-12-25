# Third-party notices

## pstack (MIT)

`pstack/` is pstack by Lauren Tan, from https://github.com/cursor/plugins/tree/main/pstack (MIT, text in `pstack/LICENSE`), synced to upstream commit a19705b9 (pstack 0.15.51).

## mattpocock/skills (MIT)

Copied from https://github.com/mattpocock/skills at 688f28b (v1.3.2), flattened into `pstack/skills/`: `ask-matt`, `diagnosing-bugs`, `grill-with-docs`, `triage`, `improve-codebase-architecture`, `setup-matt-pocock-skills`, `matt-tdd`, `to-spec`, `to-tickets`, `wayfinder`, `implement`, `implement-spec`, `prototype`, `research`, `domain-modeling`, `codebase-design`, `code-review`, `pr`, `retro`, `wizard`, `grill-me`, `grilling`, `handoff`, `matt-teach`, `to-questionnaire`, `wait-what`, `writing-for-agents`. License text is appended to `pstack/LICENSE`. `in-progress` and `misc` skills are not included.

Changes: `tdd` → `matt-tdd` and `teach` → `matt-teach` (folder, `name:` and references to them). Added an H1 to `code-review`, `implement-spec`, `to-spec` and `wayfinder` for the tree generator. Skill tool calls between these skills use the `dx:` prefix.

## Local changes (2026-11-28, synced with upstream 2026-12-05)

- Plugin renamed `pstack` → `dx`, version 2.2.0, homepage and repository point to this repo (`pstack/plugin.json`, `pstack/.cursor-plugin/plugin.json`). Author stays Lauren Tan.
- Added my own skills: `pstack/skills/sdd` and `pstack/skills/notes-tracker`, plus a "dx additions" section in `pstack/README.md` listing them.
- Root marketplaces list only `dx`.
- Added Matt Pocock's skills (above). Everything else in `pstack/`, `scripts/` and `schemas/` is unchanged from upstream.
