# save-session

Save a structured summary of this session to project memory.

## Instructions

Generate a session summary and save it. Follow these steps exactly:

### Step 1: Analyze the session

Review the entire conversation and identify:
- **What was accomplished** — files created/modified, features built, bugs fixed, research done
- **Decisions made** — architectural choices, trade-offs, approach selections and WHY
- **Unresolved items** — open questions, blocked tasks, things to investigate
- **Discoveries** — surprising findings, non-obvious behaviors, things worth remembering
- **Current state** — what's done, what's in progress, what's next

### Step 2: Write the summary

Create a file at `.claude/memory/sessions/{timestamp}.md` where `{timestamp}` is the current date and time in `YYYY-MM-DD_HH-MM` format.

Use this template:

```markdown
---
date: {ISO date}
description: {one-line summary of the session}
---

## What was accomplished
- {bullet points}

## Decisions
- {decision}: {rationale}

## Unresolved
- {item}

## Discoveries
- {finding}

## Current state
{brief paragraph on where things stand}

## Next steps
- {what should happen next}
```

Keep each section concise. Omit a section entirely if it has no entries — don't include empty sections. The summary should be useful to a future session that needs to pick up where this one left off.

### Step 3: Update the index

Append a line to `.claude/memory/sessions/INDEX.md`:
```
- [{timestamp}]({timestamp}.md) — {one-line description}
```

Create the INDEX.md file if it doesn't exist, with a `# Session Summaries` header.

### Step 4: Confirm

Tell the user what was saved and where.
