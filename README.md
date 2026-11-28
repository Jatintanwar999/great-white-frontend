# great-white-frontend

Two agent skills for building websites by hand. No framework, no build step.

## Which one

| | [vanilla-frontend-builder](vanilla-frontend-builder/SKILL.md) | [frontend-course-notes](frontend-course-notes/SKILL.md) |
|---|---|---|
| What it is | A ruleset | A reference |
| Changes | What the agent writes | What you understand |
| Hub size | ~1.6k tokens | ~2k tokens |
| All files | ~10k tokens | ~32k tokens |
| Use when | Writing or reviewing HTML, CSS, JS | Learning or teaching a concept |

Start with the builder. The notes are the long explanation behind its rules: what a tag is, how the box model works, why `Number("")` is `0`.

## Install

```bash
git clone https://github.com/Jatintanwar999/great-white-frontend.git
```

Each agent reads its own skills folder. Link the skill into the one you use.

Windows:

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\vanilla-frontend-builder" -Target "C:\path\to\great-white-frontend\vanilla-frontend-builder"
```

macOS and Linux:

```bash
ln -s /path/to/great-white-frontend/vanilla-frontend-builder ~/.agents/skills/vanilla-frontend-builder
```

| Agent | Reads |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` |
| OpenCode and others | `~/.agents/skills/` |

A copy works as well as a link. Neither skill has dependencies or absolute paths.

## The rules

Nine, taken from [vanilla-frontend-builder/SKILL.md](vanilla-frontend-builder/SKILL.md):

1. No frameworks and no build step. React, Vue, Svelte, Tailwind, Bootstrap, jQuery, bundlers: none.
2. No raw values below `:root`. Hardcoded hex, odd pixels and one-off shadows are bugs.
3. No `element.style` for state. Toggle `.is-invalid`, `.is-open`, `.active`.
4. No `outline: none`. Replace it with `:focus-visible`, never delete it.
5. No colour-only signalling. 4.5:1 for body text, 3:1 for large text and UI edges.
6. No `alert()`. Errors go inline in `role="alert"`, success in a `role="status"` banner.
7. No maths on raw strings. `.trim()`, check for empty, then `Number()`.
8. No desktop-first queries. `min-width` only.
9. No duplicated component blocks. Extract the pattern on the second copy.

## Layout

```
vanilla-frontend-builder/
  SKILL.md                        102 lines
  references/
    design-tokens.md              reset, :root, layout, states
    interactive-patterns.md       DOM, events, validation, nav toggle
    verification-checklist.md     debugging loop, pre-flight gate

frontend-course-notes/
  SKILL.md                        hub and routing table
  references/
    html.md  css.md  js.md
    timestamps.md                 chapter index
```

`SKILL.md` loads on activation and pulls one reference only when the task needs it. That split is the point: 1.6k tokens for the hub, not 10k.

Both follow the [Agent Skills Open Standard](https://agentskills.io). Nothing in either is Claude-specific.
