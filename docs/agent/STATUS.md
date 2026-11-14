# STATUS — current session handoff

Last updated: 2026-11-14
Commit: 704b01f
Branch: main
Working tree: clean at scaffold time (verify with `git status --short`)
Updated by: opencode — agent memory scaffold bootstrap
Review rule: read this first, then verify it against the tree. Overwrite it before you finish.

## One-line state

The agent memory scaffold was added on top of `704b01f`. No product code
changed in this bootstrap; any claim below is a pointer, not a fresh test result.

## What is true now

- Repository purpose: StoryBridge Curriculum-to-Culture Lesson Agent: one English Language curriculum objective in, one culturally grounded, teacher-reviewable lesson out. Client app with Base44 server functions; no database and no stored lessons.
- Entry points: `src/pages/Studio.jsx` — four-step studio; `base44/functions/` — server-only Qloo + lesson generation; `base44/shared/` — Qloo client and lesson schema/prompts.
- Current state authority: this file.

## In-flight work

None. The working tree was clean when the scaffold was committed.

## Verification recorded

- Scaffold is documentation only; no product tests were run during bootstrap.
- `npm install` — not run (install).
- `npm run build` — not run (build).
- `npm run lint` — not run (lint).
- `npm run typecheck` — not run (typecheck).

## Open risks / blockers

- Qloo calls must stay server-side in `base44/functions/`; never move the key or raw call into the browser.

## Next safe action

1. Run the verify command(s) in `START_HERE.md` and confirm they pass on this commit.
2. Then make the scoped change and record the real result here.
