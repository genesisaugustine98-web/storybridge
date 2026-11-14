# Start here — storybridge

1. Run `agent-pickup --brief`.
2. Read `STATUS.md` for current state and the next safe action.
3. Read the entry points below before editing.
4. If memory and code disagree, verify in the tree and fix `STATUS.md`.

## What this is

StoryBridge Curriculum-to-Culture Lesson Agent: one English Language curriculum objective in, one culturally grounded, teacher-reviewable lesson out. Client app with Base44 server functions; no database and no stored lessons.

## Entry points

- `src/pages/Studio.jsx` — four-step studio
- `base44/functions/` — server-only Qloo + lesson generation
- `base44/shared/` — Qloo client and lesson schema/prompts

## Verify / run

```bash
npm install
npm run build
npm run lint
npm run typecheck
```

## Source of truth

`docs/agent/STATUS.md` is the only current-state document. Verify it against the tree.

Keep this file short. It is a router, not a transcript.
