---
name: github-list-work
description: Use when the user wants to list, show, find, or check their GitHub pull requests or issues — open PRs, open issues, assigned PRs, assigned issues, or any combination. Trigger on phrases like "show my PRs", "list my issues", "what am I assigned to on GitHub", "open pull requests", "my GitHub work", "what issues do I have", or any request to see GitHub activity.
---

# GitHub: List Work

Use `gh search` to list PRs and issues across all repositories.

## Commands

### Open PRs (authored by you)
```bash
gh search prs --author "@me" --state open
```

### Open Issues (authored by you)
```bash
gh search issues --author "@me" --state open
```

### PRs assigned to you
```bash
gh search prs --assignee "@me" --state open
```

### Issues assigned to you
```bash
gh search issues --assignee "@me" --state open
```

## Default Behavior

When asked for "my PRs and issues" or a general overview, run all four commands and present them grouped by category:

1. **Open PRs** (authored)
2. **Open Issues** (authored)
3. **Assigned PRs**
4. **Assigned Issues**

Skip empty sections. If a section has no results, omit it from the output.

## Output Format

Present results as a markdown table per section:

| Repo | # | Title | Labels | Updated |
|------|---|-------|--------|---------|

Sort by updated date (most recent first — `gh search` returns this by default).

## Filtering Options

Add flags as needed based on user request:

| Goal | Flag |
|------|------|
| Specific repo | `--repo owner/repo` |
| Specific label | `--label "bug"` |
| Limit results | `--limit 20` |
| Closed items | `--state closed` |
| Mentions you | `--mentions "@me"` |

## Quick Reference

| Request | Commands to run |
|---------|----------------|
| "my open PRs" | authored PRs only |
| "my open issues" | authored issues only |
| "what am I assigned to" | assigned PRs + assigned issues |
| "show my GitHub work" | all four commands |
| "PRs and issues in repo X" | all four with `--repo X` |
