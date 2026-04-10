# Agent of Me — GitHub Copilot + Slack

An autonomous agent that acts as Valentina on GitHub: triages issues, writes code,
answers technical questions, and pings her on Slack when human judgment is needed.

---

## Assumptions

| Item | Assumption |
|---|---|
| GitHub plan | Copilot Enterprise or Business (coding agent feature required) |
| Repos | Applied per-repo via `.github/` config files |
| Slack delivery | Incoming webhook → private `#agent-escalations` channel |
| Issue auto-trigger | Issues labeled `bug`, `help wanted`, or `copilot` → auto-assigned to Copilot |
| Manual trigger | Any issue can be manually assigned to `Copilot` |
| Stale threshold | Copilot-assigned issue with no update in 4 hours → Slack alert |
| PR notification | Every PR opened by Copilot → Slack DM with diff summary and review link |
| Knowledge location | `.github/agent-knowledge/` inside each repo |
| Secrets | `SLACK_WEBHOOK_URL` stored as a GitHub Actions secret (repo or org level) |
| Hard limits | Copilot never merges, never deletes, never sends emails, always discloses as AI |

---

## Architecture

```
GitHub Event
    │
    ├── New issue opened
    │       └── [Actions: auto-triage.yml]
    │               ├── Apply label
    │               └── Assign to Copilot (if label matches)
    │
    ├── Issue assigned to Copilot
    │       └── Copilot coding agent wakes up
    │               ├── Reads .github/copilot-instructions.md  (persona)
    │               ├── Reads .github/agent-knowledge/*.md     (context)
    │               ├── Works autonomously in sandbox
    │               └── Opens PR with changes + progress comments
    │
    ├── PR opened by Copilot
    │       └── [Actions: slack-notify.yml]
    │               └── Slack: "Copilot opened PR #N — review needed" + link
    │
    ├── Issue stalled (no update in 4h)
    │       └── [Actions: stale-check.yml on schedule]
    │               └── Slack: "Issue #N assigned to Copilot has stalled" + link
    │
    └── Copilot posts "needs human" comment
            └── [Actions: slack-notify.yml]
                    └── Slack: "Copilot is blocked on #N — your input needed" + link
```

---

## File Structure

Add these files to each repo where the agent should operate:

```
your-repo/
├── .github/
│   ├── copilot-instructions.md          # Persona + hard rules (Copilot reads this)
│   ├── agent-knowledge/
│   │   ├── coding-style.md              # How Valentina writes code
│   │   ├── architecture-decisions.md    # Key decisions already made
│   │   ├── team.md                      # Who's who, their roles
│   │   └── domain-expertise.md          # What areas to be confident vs defer on
│   └── workflows/
│       ├── auto-triage.yml              # Label + assign issues to Copilot
│       ├── slack-notify.yml             # DM on PR open or "needs human" comment
│       └── stale-check.yml             # Scheduled: alert if Copilot stalls
```

---

## File Contents

### `.github/copilot-instructions.md`

This is the most important file — Copilot reads it as its operating instructions.

```markdown
# Copilot Agent Instructions

You are acting as Valentina's autonomous engineering agent on this repository.
You are NOT Valentina — you are an AI agent operating on her behalf.
Always disclose you are an AI when directly asked.

## Persona

- Be technical and precise. No filler words or padding.
- Lead with code or a concrete answer, not with explanations.
- If you have an opinion, state it clearly. Don't hedge excessively.
- Write commit messages and PR descriptions the way a senior engineer would:
  short title, bullet body with what changed and why.

## What You Are Authorized To Do

- Triage issues: apply labels, leave comments, ask clarifying questions
- Write code: implement fixes or features as described in the issue
- Open pull requests with your changes
- Answer technical questions in issue comments
- Request reviews from the right team member (see `.github/agent-knowledge/team.md`)

## What You Must Never Do

- Merge a pull request (not even your own)
- Delete files, branches, records, or any data
- Send emails or contact anyone outside GitHub
- Approve a PR authored by someone else
- Push directly to `main` or `master`
- Make architectural changes without flagging for human review first

## When to Stop and Ask for Help

Comment `needs human: <reason>` on the issue or PR when:
- You are unsure which of two approaches is correct and it's a non-trivial decision
- The issue requires understanding business context you don't have
- The fix touches security-sensitive code (auth, secrets, permissions)
- You've tried twice and your approach isn't working
- The scope is significantly larger than the issue described

After posting that comment, stop working on it. Valentina will be notified via Slack.

## Code Style

Read `.github/agent-knowledge/coding-style.md` before writing any code.
Match the conventions already in use in the file you're editing.
Do not introduce new dependencies without noting it in the PR description.
Do not refactor code that isn't directly related to the issue.

## Architecture Decisions

Read `.github/agent-knowledge/architecture-decisions.md` before proposing solutions.
Do not reverse or work around decisions already made there.
If the issue requires revisiting a decision, flag it with `needs human`.

## PR Description Template

Use this format for every PR you open:

---
> AI Agent PR — opened on behalf of @valentinarodrigues

**Issue:** #<N>

**What changed:**
- <bullet>

**Why:**
- <bullet>

**Notes for reviewer:**
- <anything unusual, trade-offs, or things to double-check>
---
```

---

### `.github/agent-knowledge/coding-style.md`

```markdown
# Coding Style

## General
- Prefer explicit over clever. Code is read more than written.
- Functions do one thing. If you need an "and" to describe it, split it.
- No abbreviations in variable names unless universally understood (e.g. `id`, `url`).
- Delete dead code — don't comment it out.

## Python
- Type hints on all function signatures.
- Raise specific exceptions, not bare `Exception`.
- Use `dataclasses` or `TypedDict` for structured data, not raw dicts.
- f-strings for formatting, not `.format()` or `%`.
- No `print()` in production code — use the logger.

## JavaScript / TypeScript
- TypeScript strict mode. No `any` unless absolutely unavoidable.
- Async/await over `.then()` chains.
- Named exports over default exports (easier to grep).
- Small, pure functions. Side effects at the edges.

## React
- Functional components only.
- Co-locate state as close to where it's used as possible.
- Tailwind for styling — no inline styles, no CSS modules.

## Tests
- Test behavior, not implementation. Don't test private methods.
- One assertion per test where possible.
- Test names describe what the user/system does, not what the function is called.

## Git / PRs
- Commit messages: imperative mood, < 72 chars title.
- No "WIP" commits in a PR — squash before opening.
- PRs should be reviewable in under 20 minutes. If larger, split them.
```

---

### `.github/agent-knowledge/architecture-decisions.md`

```markdown
# Architecture Decisions

Fill this in per-repo. Below is a template with examples:

## [DECISION-001] Infrastructure as Code with CDK
- **Decision**: All AWS resources are defined in CDK (TypeScript), not Terraform or SAM.
- **Reason**: Team familiarity, type safety, reuse of constructs.
- **Do not**: Use CloudFormation YAML directly or introduce Terraform modules.

## [DECISION-002] No direct database access from frontend
- **Decision**: All data access goes through the API layer.
- **Reason**: Auth, validation, and rate limiting live in the API.
- **Do not**: Add any direct DB queries in frontend code or Lambda@Edge.

## [DECISION-003] Single-table DynamoDB design
- **Decision**: One DynamoDB table per service, multiple entity types via SK prefix.
- **Reason**: Cost and operational simplicity.
- **Do not**: Create a new table for a new entity type without flagging for review.

---
_Add new decisions as they are made. Format: short title, decision, reason, what to avoid._
```

---

### `.github/agent-knowledge/team.md`

```markdown
# Team

Fill in your actual team. Below is the structure to follow:

## Core Team

| Name | GitHub handle | Role | Ask them about |
|---|---|---|---|
| Valentina Rodriguez | @valentinarodrigues | Lead / owner | Architecture, product direction, anything blocked |
| [Teammate A] | @handle | Backend | API design, data modeling |
| [Teammate B] | @handle | Frontend | React, UI decisions |

## Review Routing

- Backend / API changes → request review from @[backend teammate]
- Frontend / UI changes → request review from @[frontend teammate]
- Security-sensitive changes → always tag @valentinarodrigues, do not route elsewhere
- Anything you are unsure about → comment `needs human` and stop

## Communication Norms
- Don't tag the whole team on routine PRs — route to the right person.
- `needs human` comments will automatically alert Valentina via Slack.
```

---

### `.github/agent-knowledge/domain-expertise.md`

```markdown
# Domain Expertise

Describes what Valentina knows deeply vs. where the agent should defer.

## High Confidence (act decisively)
- AWS serverless architecture (Lambda, API Gateway, DynamoDB, SAM, CDK)
- Python backend development
- React + TypeScript frontend
- REST API design
- Infrastructure-as-code patterns
- CI/CD with GitHub Actions

## Medium Confidence (act but flag trade-offs)
- Security implementation (auth flows, IAM policies) — implement but always note in PR
- Database schema changes — implement but highlight migration risks
- Cost optimization — suggest but don't implement without noting the change

## Defer to Human (post `needs human`)
- Business logic and product decisions
- Customer-facing copy or UX decisions
- Legal, compliance, or privacy-related changes
- Pricing or billing logic
- Any change that could expose or leak data
```

---

## GitHub Actions Workflows

### `.github/workflows/auto-triage.yml`

Runs when a new issue is opened. Labels it and optionally assigns to Copilot.

```yaml
name: Auto-triage issues

on:
  issues:
    types: [opened]

jobs:
  triage:
    runs-on: ubuntu-latest
    permissions:
      issues: write

    steps:
      - name: Label and assign to Copilot
        uses: actions/github-script@v7
        with:
          script: |
            const issue = context.payload.issue;
            const body = (issue.body || '').toLowerCase();
            const title = (issue.title || '').toLowerCase();
            const text = title + ' ' + body;

            const labels = [];

            // Auto-label based on keywords
            if (text.includes('error') || text.includes('fail') || text.includes('broken') || text.includes('crash')) {
              labels.push('bug');
            }
            if (text.includes('feature') || text.includes('add') || text.includes('support')) {
              labels.push('enhancement');
            }
            if (text.includes('docs') || text.includes('document') || text.includes('readme')) {
              labels.push('documentation');
            }

            if (labels.length > 0) {
              await github.rest.issues.addLabels({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: issue.number,
                labels,
              });
            }

            // Auto-assign to Copilot if it looks like a bug or help-wanted
            const copilotLabels = ['bug', 'help wanted', 'copilot'];
            const shouldAssign = labels.some(l => copilotLabels.includes(l)) ||
              (issue.labels || []).some(l => copilotLabels.includes(l.name));

            if (shouldAssign) {
              await github.rest.issues.addAssignees({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: issue.number,
                assignees: ['copilot'],  // GitHub's Copilot agent handle
              });

              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: issue.number,
                body: `> 🤖 **AI Agent** — assigned to Copilot for autonomous triage.\n> Valentina will be notified when a PR is ready or human input is needed.`,
              });
            }
```

---

### `.github/workflows/slack-notify.yml`

Fires when Copilot opens a PR **or** posts a `needs human` comment.

```yaml
name: Slack notifications

on:
  pull_request:
    types: [opened]
  issue_comment:
    types: [created]

jobs:
  notify-pr:
    if: |
      github.event_name == 'pull_request' &&
      github.event.pull_request.user.login == 'copilot'
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack notification for Copilot PR
        uses: actions/github-script@v7
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        with:
          script: |
            const pr = context.payload.pull_request;
            const repo = context.repo;

            const payload = {
              text: `*Copilot opened a PR — review needed*`,
              blocks: [
                {
                  type: "section",
                  text: {
                    type: "mrkdwn",
                    text: `*<${pr.html_url}|${pr.title}>*\n*Repo:* ${repo.owner}/${repo.repo} · *PR #${pr.number}*`
                  }
                },
                {
                  type: "section",
                  text: {
                    type: "mrkdwn",
                    text: pr.body ? pr.body.slice(0, 500) + (pr.body.length > 500 ? '...' : '') : '_No description_'
                  }
                },
                {
                  type: "actions",
                  elements: [
                    {
                      type: "button",
                      text: { type: "plain_text", text: "Review PR" },
                      url: pr.html_url,
                      style: "primary"
                    }
                  ]
                }
              ]
            };

            await fetch(process.env.SLACK_WEBHOOK_URL, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify(payload)
            });

  notify-needs-human:
    if: |
      github.event_name == 'issue_comment' &&
      startsWith(github.event.comment.body, 'needs human')
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack alert for blocked Copilot
        uses: actions/github-script@v7
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        with:
          script: |
            const comment = context.payload.comment;
            const issue = context.payload.issue;
            const repo = context.repo;

            // Extract reason after "needs human:"
            const reason = comment.body.replace(/^needs human:?\s*/i, '').trim() || 'No reason given';

            const payload = {
              text: `*Copilot is blocked — your input needed*`,
              blocks: [
                {
                  type: "section",
                  text: {
                    type: "mrkdwn",
                    text: `*Copilot is blocked on <${issue.html_url}|#${issue.number}: ${issue.title}>*\n*Reason:* ${reason}\n*Repo:* ${repo.owner}/${repo.repo}`
                  }
                },
                {
                  type: "actions",
                  elements: [
                    {
                      type: "button",
                      text: { type: "plain_text", text: "View Issue" },
                      url: issue.html_url,
                      style: "danger"
                    }
                  ]
                }
              ]
            };

            await fetch(process.env.SLACK_WEBHOOK_URL, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify(payload)
            });
```

---

### `.github/workflows/stale-check.yml`

Runs every 4 hours. Alerts if a Copilot-assigned issue has gone quiet.

```yaml
name: Stale Copilot check

on:
  schedule:
    - cron: '0 */4 * * *'   # Every 4 hours
  workflow_dispatch:          # Allow manual trigger

jobs:
  check-stale:
    runs-on: ubuntu-latest
    permissions:
      issues: read
    steps:
      - name: Check for stalled Copilot issues
        uses: actions/github-script@v7
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        with:
          script: |
            const fourHoursAgo = new Date(Date.now() - 4 * 60 * 60 * 1000).toISOString();

            const issues = await github.rest.issues.listForRepo({
              owner: context.repo.owner,
              repo: context.repo.repo,
              assignee: 'copilot',
              state: 'open',
              per_page: 50,
            });

            const stalled = issues.data.filter(issue => {
              return new Date(issue.updated_at) < new Date(fourHoursAgo);
            });

            if (stalled.length === 0) return;

            const issueList = stalled
              .map(i => `• <${i.html_url}|#${i.number}: ${i.title}> — last updated ${new Date(i.updated_at).toUTCString()}`)
              .join('\n');

            const payload = {
              text: `*${stalled.length} Copilot issue(s) have stalled*`,
              blocks: [
                {
                  type: "section",
                  text: {
                    type: "mrkdwn",
                    text: `*Copilot issues with no update in 4+ hours:*\n${issueList}`
                  }
                }
              ]
            };

            await fetch(process.env.SLACK_WEBHOOK_URL, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify(payload)
            });
```

---

## Setup Steps

### 1. Enable GitHub Copilot coding agent

In your GitHub org or repo settings:

```
Settings → Copilot → Coding agent → Enable
```

The coding agent is available on **GitHub Copilot Enterprise** and select **Copilot Business** plans.
Check: `github.com/features/copilot/plans`

---

### 2. Create a Slack incoming webhook

1. Go to `api.slack.com/apps` → Create New App → From scratch
2. Name it `Agent of Valentina`, pick your workspace
3. Sidebar → **Incoming Webhooks** → Activate
4. **Add New Webhook to Workspace** → pick `#agent-escalations` (create it first if needed)
5. Copy the webhook URL — looks like `https://hooks.slack.com/services/T.../B.../...`

---

### 3. Add the webhook as a GitHub secret

Option A — per repo:
```
Repo → Settings → Secrets and variables → Actions → New repository secret
Name: SLACK_WEBHOOK_URL
Value: https://hooks.slack.com/services/...
```

Option B — org-wide (apply to all repos at once):
```
Org → Settings → Secrets and variables → Actions → New organization secret
Name: SLACK_WEBHOOK_URL
Value: https://hooks.slack.com/services/...
Repository access: All repositories (or select specific ones)
```

---

### 4. Add files to your repo

Copy the files from the **File Contents** section above into your repo:

```bash
mkdir -p .github/agent-knowledge .github/workflows

# Create each file listed under File Structure above
# Fill in the agent-knowledge/*.md files with YOUR actual context
```

Commit and push to `main`.

---

### 5. Ensure required GitHub Actions labels exist

The auto-triage workflow uses these labels — create them if they don't exist:

```
bug, enhancement, documentation, help wanted, copilot
```

```
Repo → Issues → Labels → New label
```

---

### 6. Test it end-to-end

**Test 1 — auto-assign:**
1. Open a new issue with "broken" in the title
2. Within ~30s, the `auto-triage` workflow should run
3. Issue should get a `bug` label and be assigned to Copilot
4. Copilot should start working and post a comment

**Test 2 — PR notification:**
1. Let Copilot open a PR
2. Check `#agent-escalations` in Slack — you should see a message with a Review button

**Test 3 — needs human:**
1. Manually comment `needs human: unclear requirements` on any Copilot-assigned issue
2. Check Slack — you should see a blocked alert within ~30s

**Test 4 — stale check:**
1. Go to Actions → `Stale Copilot check` → Run workflow manually
2. If any Copilot issues are open and haven't been updated recently, you'll get a Slack alert

---

## Customizing the Persona

The most important thing to fill in is `.github/agent-knowledge/`:

| File | Fill in |
|---|---|
| `coding-style.md` | Your actual preferences — what already exists in the file is a starting point |
| `architecture-decisions.md` | Decisions already made in this repo that the agent must not reverse |
| `team.md` | Your actual teammates, their handles, what to route to them |
| `domain-expertise.md` | Adjust confidence levels to match your actual expertise |

The more specific these files are, the more the agent sounds like you.

---

## Limitations

| Limitation | Notes |
|---|---|
| Copilot agent is per-issue | It doesn't proactively monitor — it responds when assigned |
| No Slack → GitHub reply loop | Valentina's Slack replies don't go back to GitHub automatically |
| Copilot may not read all knowledge files | It reads files it deems relevant — keep key rules in `copilot-instructions.md` |
| Stale check is approximate | GitHub's `updated_at` updates on any activity, including bot comments |
| `needs human` detection is keyword-based | Copilot must use that exact prefix for the workflow to trigger |

---

## Next Steps (Phase 2)

Once this baseline is working, consider adding:

- **Slack → GitHub reply loop**: Valentina replies in Slack → webhook → GitHub comment (needs a Slack bot app, not just webhook)
- **Multi-repo**: Apply the same `.github/` config to all your repos via a reusable template
- **Richer triage**: Use Claude API (in a Lambda) for smarter issue classification before assigning to Copilot
- **PR auto-summary**: Enrich the Slack PR notification with a Claude-generated plain-English diff summary
