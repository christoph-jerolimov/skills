---
name: best-of-backstage-pr-triage
description: Triage open pull requests in the christoph-jerolimov/best-of-backstage GitHub repository — auto-merge PRs whose checks are all green (comment, squash-merge, delete branch), hold green PRs that mention "backstage" in the title for manual review, and report failing PRs in a table showing which jobs failed. Use this whenever the user asks to triage, clean up, check, process, or merge PRs in best-of-backstage, asks what is failing or safe to merge in that repo, or mentions handling its Renovate/dependency-update PRs — even if they don't say the word "triage".
---

# best-of-backstage PR Triage

Triage all open pull requests in `christoph-jerolimov/best-of-backstage` using the `gh` CLI:
green PRs get auto-merged (unless their title mentions "backstage"), everything else is reported.

## Prerequisites

The `gh` CLI must be authenticated. If a `gh` call fails with an authentication error, stop and
ask the user to run `gh auth login` — don't try to work around it.

## Dry-run mode

If the user asks for a dry run, a preview, or says not to change anything: perform every step
**except** commenting, merging, and branch deletion. The report uses "Would auto-merge" instead
of "Auto-merged". Everything else (fetching, classification, the failure table) is identical.
When in doubt about whether the user wants real merges, treat it as a dry run and say so —
merging is irreversible, previewing is free.

## Step 1: Fetch open PRs

```bash
gh pr list --repo christoph-jerolimov/best-of-backstage --state open --limit 100 \
  --json number,title,isDraft,mergeable,url,headRefName,statusCheckRollup
```

`statusCheckRollup` contains one entry per check; the result is in `conclusion` (check runs)
or `state` (commit statuses) — read whichever is set.

## Step 2: Classify each PR

Apply these rules in order (first match wins):

1. **Draft** (`isDraft: true`) → *Skipped (draft)*. Drafts are work in progress, never touch them.
2. **Any check failed** (`FAILURE`, `ERROR`, `CANCELLED`, `TIMED_OUT`) → *Failing*.
   Record the names of the failed checks — that's the "which job failed" column of the report.
3. **Any check still running** (`PENDING`, `IN_PROGRESS`, `QUEUED`), or **no checks at all** →
   *Pending*. A PR with no completed green checks is not proven safe; never merge it just
   because nothing has failed *yet*.
4. **All checks green** and the title contains "backstage" (case-insensitive) → *Manual review*.
   These touch the Backstage framework itself and the user wants to review them personally.
5. **All checks green**, title does not mention "backstage" → *Auto-merge*.

## Step 3: Auto-merge the green PRs

Skip this entire step in dry-run mode. For each PR classified *Auto-merge*:

1. Leave a comment explaining the automation, so the PR history shows why it merged without review:

   ```bash
   gh pr comment <number> --repo christoph-jerolimov/best-of-backstage \
     --body "Automatically merged because all status checks are green. ✅"
   ```

2. Squash-merge and delete the branch:

   ```bash
   gh pr merge <number> --repo christoph-jerolimov/best-of-backstage --squash --delete-branch
   ```

If a merge fails (merge conflict, branch protection, race with another merge), don't retry and
don't fall back to a different merge method — move the PR to the *Failing/blocked* part of the
report with the error message, and continue with the remaining PRs.

## Step 4: Report

End with this report in the chat (omit empty sections):

```markdown
## PR triage: best-of-backstage

### ✅ Auto-merged            <!-- dry run: "Would auto-merge" -->
- #320 [Update announcements plugin](url)

### 👀 Green, held for manual review (title mentions "backstage")
- #999 [Update backstage monorepo to v1.x](url)

### ❌ Failing checks
| PR | Title | Failed jobs |
|----|-------|-------------|
| [#225](url) | Update yarn monorepo to v4.16.0 | build (22.x), build (24.x) |

### ⏳ Pending / skipped
- #998 checks still running
- #997 draft
```

If there are no open PRs at all, just say so — don't fabricate an empty table.
