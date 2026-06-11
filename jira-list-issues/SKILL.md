---
name: jira-list-issues
description: Use when the user wants to list, show, or find their Jira issues, tickets, or tasks - especially open or in-progress ones.
---

# Jira: List Issues

## Overview

Use the `acli jira` CLI to query issues via JQL.

## Default Command

List all open issues assigned to current user:

```bash
acli jira workitem search --jql 'assignee = currentUser() and status not in (Closed)'
```

## Common Filters

```bash
# Open issues (default)
acli jira workitem search --jql 'assignee = currentUser() and status not in (Closed)'

# In Progress only
acli jira workitem search --jql 'assignee = currentUser() and status = "In Progress"'

# Specific project
acli jira workitem search --jql 'assignee = currentUser() and project = RHIDP and status not in (Closed)'

# Recently updated
acli jira workitem search --jql 'assignee = currentUser() and status not in (Closed) ORDER BY updated DESC'
```

## UI team filters

```bash
# Minor bugs in backlog from the UI team
acli jira workitem search --jql 'project = RHDHBUGS and type = Bug and status = Backlog and priority = Minor and team = "ec74d716-af36-4b3c-950f-f79213d08f71-2176"'
```

## Quick Reference

| Goal | JQL clause |
|------|------------|
| Open issues | `status not in (Closed)` |
| Active only | `status = "In Progress"` |
| By project | `project = KEY` |
| By type | `issuetype = Story` |
| Sort by update | `ORDER BY updated DESC` |

| Team | Team ID |
|------|---------|
| UI   | `team = "ec74d716-af36-4b3c-950f-f79213d08f71-2176"` |

# Jira sprints

The current sprint for the UI team is 3289 (Jira ID: 47580). The next sprint will be 3290 and is not available in Jira yet.

The sprints and their Jira sprint IDs.

| Sprint name | Sprint ID |
|-------------|-----------|
| UI 3285 | 47580 |
| UI 3286 | 47572 |
| UI 3287 | 47578 |
| UI 3288 | 47594 |
| UI 3289 | 47608 |

```bash
# To see all workitems of one sprint use this cli. The board should be always 9736 and the sprint should be changed based on the known sprint names id mapping table.
acli jira sprint list-workitems --board 9736 --sprint 47580
```
