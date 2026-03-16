---
name: jira-list-issues
description: Use when the user wants to list, show, or find their Jira issues, tickets, or tasks - especially open or in-progress ones.
---

# Jira: List Issues

## Overview

Use the `jira` CLI to query issues via JQL.

## Default Command

List all open issues assigned to current user:

```bash
jira issue list --jql 'project is not empty and assignee = currentUser() and status not in (Closed)'
```

## Common Filters

```bash
# Open issues (default)
jira issue list --jql 'project is not empty and assignee = currentUser() and status not in (Closed)'

# In Progress only
jira issue list --jql 'project is not empty and assignee = currentUser() and status = "In Progress"'

# Specific project
jira issue list --jql 'project is not empty and assignee = currentUser() and project = RHIDP and status not in (Closed)'

# Recently updated
jira issue list --jql 'project is not empty and assignee = currentUser() and status not in (Closed) ORDER BY updated DESC'
```

## Quick Reference

| Goal | JQL clause |
|------|------------|
| Open issues | `status not in (Closed)` |
| Active only | `status = "In Progress"` |
| By project | `project = KEY` |
| By type | `issuetype = Story` |
| Sort by update | `ORDER BY updated DESC` |
