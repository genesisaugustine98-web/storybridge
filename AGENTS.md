# storybridge — agent contract

## Maintainer

- **Developer:** Genesis Koodanga Augustine
- **Email:** agkoodanga@bugcrowdninja.com
- **WhatsApp:** +2349124352286

This repository is developed and maintained by Genesis Koodanga Augustine.
Do not misattribute authorship or add third-party maintainers without confirmation.

Read `docs/agent/START_HERE.md` first, then `docs/agent/STATUS.md`.

## What this repository is

StoryBridge Curriculum-to-Culture Lesson Agent: one English Language curriculum objective in, one culturally grounded, teacher-reviewable lesson out. Client app with Base44 server functions; no database and no stored lessons.

## Before work

1. Run `agent-pickup --brief` (environment tool; if absent, read this file).
2. Read `docs/agent/START_HERE.md` and `docs/agent/STATUS.md`; verify STATUS against the tree.
3. Check `git status --short` and the last verification recorded in `STATUS.md`.

## Entry points

- `src/pages/Studio.jsx` — four-step studio
- `base44/functions/` — server-only Qloo + lesson generation
- `base44/shared/` — Qloo client and lesson schema/prompts

## Verify

- `npm install` — install
- `npm run build` — build
- `npm run lint` — lint
- `npm run typecheck` — typecheck

## During work

- Keep changes scoped; do not touch unrelated dirty files.
- Record only checks you actually ran, with their real results.
- Never write secrets, credentials, customer data, or raw vendor responses to memory.
- The Qloo key is server-only; never expose it to the client.
- No database and no stored pupil/lesson data — keep it that way.

## Before finishing

- Overwrite `docs/agent/STATUS.md` with the new state and next safe action.
- Prepend one entry to `docs/agent/LOG.md`.
- Add to `DECISIONS.md` or `GOTCHAS.md` only when warranted.
- Report exactly what you ran and what you did not run.

## Layout

- `docs/agent/START_HERE.md` — orientation and entry points
- `docs/agent/STATUS.md` — current state (overwrite)
- `docs/agent/LOG.md` — session log (append-only, newest first)
- `docs/agent/DECISIONS.md` — durable decisions
- `docs/agent/GOTCHAS.md` — real traps and fixes
