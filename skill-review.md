# Skill Review — Self-Improving Skills Loop

Review all feedback memories, CLAUDE.md rules, and slash commands to find patterns, detect stale/broken rules, and suggest targeted amendments. This is the lightweight self-improving skills loop.

## Step 1: Gather All Skills & Feedback

Read every relevant source:

### Feedback memories (the "observe" layer)
- Read ALL files in the project memory directory (`.claude/projects/*/memory/`)
- Read the global memory index (MEMORY.md)
- Read all feedback-type memory files linked from MEMORY.md

### Active skills (slash commands)
- Read ALL `.md` files in `~/.claude/commands/` (user-level commands)
- Read ALL `.md` files in any project-level `.claude/commands/` directory

### Rules & instructions
- Read the global `~/CLAUDE.md` if it exists
- Read any project-level `CLAUDE.md` in the current working directory

## Step 2: Inspect — Find Patterns

Analyze everything you gathered and look for:

1. **Recurring feedback** — Same correction given multiple times (sign that the rule isn't strong enough or is missing)
2. **Stale rules** — Rules in CLAUDE.md that reference tools, patterns, or projects that no longer exist
3. **Conflicting rules** — Two rules that contradict each other
4. **Missing rules** — Feedback memories that should have been promoted to CLAUDE.md rules but weren't
5. **Underperforming skills** — Slash commands that have known failure modes based on feedback
6. **Redundant entries** — Duplicate or near-duplicate memories/rules
7. **Outdated project info** — Project entries in memory that may no longer be active

## Step 3: Produce the Review Report

Write the report directly in the conversation. Format:

### Severity System
- **A (Amend Now):** Rule is actively causing problems or feedback keeps recurring — fix immediately
- **P (Promote):** Feedback should be elevated to a CLAUDE.md rule or skill update
- **S (Stale):** Rule or memory is outdated and should be removed or updated
- **I (Insight):** Pattern worth noting but no action needed yet

### Report Format

```
## Skill Review Report — [Date]

### Summary
- Total findings: X
- Amend Now (A): X
- Promote (P): X
- Stale (S): X
- Insights (I): X

### Amend Now (A)
A1. [Source: file/rule] — What's wrong
    Evidence: Which feedback memories or patterns support this
    Suggested amendment: Specific change to make

### Promote (P)
P1. [Source: feedback memory] — What should become a rule
    Pattern: How many times / in what context this came up
    Suggested rule: Draft the CLAUDE.md entry or skill update

### Stale (S)
S1. [Source: file/rule] — Why it's outdated
    Action: Remove / update / merge with X

### Insights (I)
I1. [Pattern] — Observation
    Note: Why this might matter later
```

## Step 4: Offer Amendments

After presenting the report, ask the user which amendments to apply:
- **Batch A:** All "Amend Now" fixes
- **Batch P:** All "Promote" items
- **Batch S:** All "Stale" cleanups
- **All:** Apply everything
- **Custom:** User picks specific items

When implementing amendments:
- For CLAUDE.md changes: edit the specific section, keep it concise
- For memory updates: edit or remove the specific memory file, update MEMORY.md index
- For skill updates: edit the slash command `.md` file with the fix
- After each change, briefly note what was changed and why

## Rules

- Never invent problems — only flag what the evidence supports
- Be specific — quote the exact rule/memory and the exact issue
- Keep suggestions concise and actionable — no essays
- Don't suggest adding things that can be derived from code (architecture, file paths, etc.)
- If there are no issues found, say so — don't pad the report
- This command is read-only by default — only make changes after user approval
