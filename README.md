# dixon07marino-skills

Personal skill marketplace for Claude Code with one plugin, `dx`. Commands are `/dx:<skill>`.

`dx` is [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT), taken fresh from upstream, plus [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT) and two skills of my own: `/dx:sdd` and `/dx:notes-tracker`. See `NOTICES.md` for credits and local changes.

## Install

```
claude plugin marketplace add Dixon07Marino/dixon07marino-skills
claude plugin install dx@dixon07marino-skills
```

Then run `/reload-plugins` inside Claude Code.

## Layout

- `pstack/`: source of truth for the plugin (skills, agents, docs). My skills are `pstack/skills/sdd` and `pstack/skills/notes-tracker`; Matt's are listed in `NOTICES.md`.
- `harness/pstack/claude-code/`: generated Claude Code tree that the marketplace installs. Do not edit by hand. After changing `pstack/`, run `node scripts/generate-pstack-harness-trees.mjs`.
- `scripts/`: upstream validation (`validate-plugins.mjs`, `check-pstack-docs.mjs`) and the tree generator.
- `NOTICES.md`: third-party credits and local changes.

## Update

Edit `pstack/`, regenerate, bump `version` in `pstack/plugin.json`, commit and push. Then:

```
claude plugin marketplace update dixon07marino-skills
claude plugin update dx@dixon07marino-skills
```

## Syncing with upstream

Upstream is `cursor/plugins`. To pull Lauren's latest pstack, check out `pstack/`, `scripts/` and `schemas/` from `upstream/main`, put `pstack/skills/sdd`, `pstack/skills/notes-tracker` and Matt's skills (listed in `NOTICES.md`) back, restore his license at the end of `pstack/LICENSE` and the two README sections in `pstack/README.md`, reapply the `dx` name in `pstack/plugin.json` and `pstack/.cursor-plugin/plugin.json`, then regenerate.
