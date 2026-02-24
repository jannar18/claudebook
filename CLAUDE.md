# Claudebook

Julianna's learning journal and daily log. This repo is the single place where sessions, progress, and lessons are tracked across all projects.

## Directory Structure

| Directory | Purpose | Naming |
|-----------|---------|--------|
| `daily/` | Daily session notes — what was worked on, what was learned, blockers | `YYYY-MM-DD.md` |
| `conversations/` | Full conversation exports or detailed session write-ups | `YYYY-MM-DD-topic-slug.md` |
| `guides/` | Reference material and tutorials built during learning | Descriptive name, e.g. `js-react-syntax-reference.md` |
| `docs/` | Stable, long-term documentation — things that have graduated from notes | Descriptive name |

## Daily Notes

**When:** At the end of every session, or when switching projects mid-day, write a daily note.

**File:** `daily/YYYY-MM-DD.md`

**If a note already exists for today, append to it** (don't overwrite). Multiple sessions in one day = multiple entries in the same file.

**Format:**

```markdown
# YYYY-MM-DD

## Session 1 (approx time or context)

### What I worked on
- Brief bullet points of tasks and projects touched

### What I learned
- New concepts, patterns, or tools encountered
- "Aha" moments worth remembering

### What's still confusing
- Things that didn't fully click
- Questions to revisit

### Blockers / Next steps
- What stopped progress
- What to pick up next time
```

### What makes a good daily note
- **Honest over polished.** "I don't understand X" is more useful than skipping it.
- **Specific over vague.** "Learned that `useEffect` cleanup runs before the next effect" beats "learned about React hooks."
- **Short is fine.** A 5-line note that exists beats a detailed note that doesn't.

## Conversations

For longer sessions worth preserving in detail — especially teaching moments, deep dives, or debugging sagas. These are richer than daily notes and capture the back-and-forth.

## Guides

Reference material built during learning. These should be things worth coming back to — syntax cheat sheets, concept explanations, workflow guides.

## Self-Improvement

When something is learned that would help across all projects (not just this repo), consider whether it belongs in:
- **This repo's daily note** — if it's session-specific
- **A guide in this repo** — if it's a reusable reference
- **`~/.claude/CLAUDE.md`** — if it's a universal agent behavior or workflow pattern
- **A project's own CLAUDE.md** — if it's specific to that codebase
