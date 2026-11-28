# great-white-frontend

Two skills for building websites by hand — no framework, no build step, no bundler.

| Skill | What it is | Size |
|---|---|---|
| [`vanilla-frontend-builder/`](vanilla-frontend-builder/) | The working standard. Design tokens, layout primitives, accessible form validation, debugging loop, pre-flight gate. | ~10k tokens |
| [`frontend-course-notes/`](frontend-course-notes/) | Full course notes — every concept from the ground up, plus a timestamp index. Reference material, not the ruleset. | ~32k tokens |

Both follow the [Agent Skills Open Standard](https://agentskills.io), so they load in Claude Code, OpenAI Codex, and OpenCode from the same directory. Nothing in either is Claude-specific.

## Installing

Clone the repo, then link the skill you want into your agent's skill directory:

```bash
git clone https://github.com/Jatintanwar999/great-white-frontend.git
```

**Claude Code** reads `~/.claude/skills/`. **Codex** reads `~/.codex/skills/`. **OpenCode and any other agent on the standard** read `~/.agents/skills/`. Point whichever you use at the skill folder:

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\vanilla-frontend-builder" -Target "C:\path\to\great-white-frontend\vanilla-frontend-builder"
```

```bash
ln -s /path/to/great-white-frontend/vanilla-frontend-builder ~/.agents/skills/vanilla-frontend-builder
```

A copy works too — the skills have no dependencies and no absolute paths.

## Which one to use

Use **vanilla-frontend-builder**. It is the one that changes what an agent writes: tokens before components, mobile-first queries, real `<button>` nav toggles instead of the checkbox hack, class toggling instead of `element.style`, inline errors instead of `alert()`.

Use **frontend-course-notes** when you want the long explanation — what a tag is, how the box model works, why `Number("")` is `0`. It is a textbook. The builder is a standard.

## Structure

```
vanilla-frontend-builder/
├── SKILL.md                          100 lines — rules and workflow
└── references/
    ├── design-tokens.md              reset, :root, layout, states
    ├── interactive-patterns.md       DOM, events, validation, nav toggle
    └── verification-checklist.md     debugging loop, pre-flight gate

frontend-course-notes/
├── SKILL.md                          hub and routing table
└── references/
    ├── html.md  css.md  js.md
    └── timestamps.md
```

`SKILL.md` stays short on purpose. The agent loads it on activation and pulls a reference file only when the task needs one — ~1.5k tokens for the hub instead of 10k for everything.

## The rules, briefly

1. Tokens in `:root` before components — no raw hex below it.
2. Mobile-first `min-width` queries; `clamp()` type; `100dvh`, never `100vh`.
3. `class` for CSS, `id`/`data-*` for JavaScript. Never crossed over.
4. Class toggling for state — never `element.style`.
5. `:focus-visible` always; `outline: none` is a bug.
6. Errors inline in `role="alert"`, never `alert()`.
7. `.trim()`, check empty, then `Number()` — `Number("")` is `0`.
8. Maths on numbers, `.toFixed(2)` on the last render only.
9. `min-width: 0` on flex children that refuse to shrink.

MIT.
