# Decisions: Assignment 5

Name: Turya Bisaws
Roll: 1507
Repository URL: https://github.com/turyabiswas233/ase-mcp-tools-as5

## My card

```
Roll 1507
  Client:          nightly_script
                   A script that runs every night with no person watching. It cannot be updated when you change your tools. Runs over stdio.
  Constraint:      read_only
                   No tool may change any data. Not even for faculty.
  Token budget:    500 tokens per tool result
  Rate limit:      30 calls per minute (HTTP only)
  Personal notice: IIT-2026-207  (your server must be able to find it)
```

## Decisions (one page at most)

Write three to five. Each one: the options you considered, your choice, what it costs, and what would make you change it. Tie each to your card.

### 1. Tool list

**Options:**
**Choice:** (list your tools: name, one-line purpose)
**Cost:**
**I would change it if:**

### 2.

### 3.

## Security policy

| Caller | May call | May not call | How it is enforced |
|--------|----------|--------------|--------------------|
| | | | |

What my server does with the club notice IIT-2026-155:

## Change request (from 13 December)

What changed, how old callers keep working, and the test that proves it:

## Audit of `community/`

| Problem | File and line | Version | Why it is dangerous |
|---------|---------------|---------|---------------------|
| | | | |

**Connect it? Yes / No, because:**

## Agent log

| What I asked the agent for | What I checked first | What I checked after |
|----------------------------|----------------------|----------------------|
| | | |
