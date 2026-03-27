# Agent Team Audit Skills — Design Spec

**Date:** 2026-03-26
**Author:** Adam Scarcella + Claude
**Status:** Draft

## Overview

Two Claude Code skills that leverage Agent Teams to run parallelized infrastructure audits, tied to Jira epics and Confluence pages. Designed for CAM SRE's monthly audit cadence but generic enough for any SRE team to adopt.

- **`security-audit`** — Monthly security review using AWS Inspector + Security Hub
- **`maintenance-audit`** — Monthly support maintenance version/patch checks

## Invocation

```
/security-audit CAMSRE-24846
/maintenance-audit CAMSRE-24848
```

The argument is the Jira epic key for the current quarter's audit. Optional overrides:

```
/security-audit SRE-1234 --accounts 123456,789012,345678
/maintenance-audit SRE-5678 --services grafana,redis --accounts 123456,789012
```

`--accounts` applies to both skills. For security audits, it determines how many teammates are spawned (one per account). For maintenance audits, it scopes which accounts each service-domain teammate checks. `--services` is maintenance-audit-only and overrides the default service domain list.

## Context Sources

| Source | What it provides |
|--------|-----------------|
| Jira epic | Quarter, scope, child stories (audit checklist) |
| Jira child stories | Individual check items, prior assignments |
| Confluence page (linked from epic) | Prior month's findings baseline |
| AWS accounts | From epic labels/description, or skill defaults |

## Agent Team Composition

### Tool Access by Role

| Role | Bash (AWS CLI) | MCP (Jira/Confluence) | MCP (Grafana) | File Write |
|------|---------------|----------------------|---------------|------------|
| Lead | No (orchestrates only) | Yes | Yes | Yes (aggregated report) |
| Teammates | Yes (`--profile <assigned>`) | No | No | Yes (own output file only) |

Teammates are investigation-only. All Jira/Confluence/Grafana operations go through the lead. The lead must pass prior-month baselines and checklist context to teammates in the spawn prompt — teammates cannot fetch it themselves.

### Security Audit Team

**Lead agent** — orchestrator only, does not investigate. Responsibilities:
- Parse epic's child stories to build checklist
- Spawn one teammate per AWS account
- Aggregate findings into unified report
- Create/update Jira tickets and Confluence page (with human approval)

**Teammates (one per account):**

| Teammate | Account | ID | AWS Profile |
|----------|---------|-----|-------------|
| `security-staging` | Staging | `566161767908` | `staging` |
| `security-qa` | QA | `680833432085` | `qa` |
| `security-prod` | Production | `809167139867` | `production` |

Each teammate runs the same checklist against their assigned profile:
- `aws inspector2 list-findings --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"},{"comparison":"EQUALS","value":"HIGH"}]}' --profile <profile>`
- `aws securityhub get-findings --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' --profile <profile>`
- `aws iam get-credential-report --profile <profile>` + `aws iam list-roles --profile <profile>` (flag unused roles, overly permissive policies)

### Maintenance Audit Team

**Lead agent** — same orchestrator role.

**Teammates (by service domain, checking across all accounts):**

| Teammate | Domain | Data Sources |
|----------|--------|-------------|
| `maint-grafana` | Grafana | `aws ec2 describe-instances` to find Grafana hosts + `curl <grafana-url>/api/health` for current version; `curl https://api.github.com/repos/grafana/grafana/releases/latest` for latest available |
| `maint-data` | Data stores | Elasticsearch: `curl <es-url>` for version; Cassandra: `aws ec2 describe-instances` to find nodes + `nodetool version` via SSM (`aws ssm send-command`); latest versions from vendor release pages |
| `maint-infra` | Infrastructure | `aws ec2 describe-images` for AMI age; `aws ssm describe-instance-information` for OS patch compliance; `aws ssm list-compliance-items` for patch status |

Each maintenance teammate checks all 3 accounts (using `--profile` for each) within their domain.

**Why the different split?** Security findings are account-scoped (Inspector/Security Hub return per-account results). Version checks are service-scoped across accounts — splitting by account would duplicate version catalog lookups.

## Teammate Output Format

Each teammate produces a three-layer output:

### Layer 1: Findings Summary

```
## Account: Production (809167139867)
**Critical:** 2 | **High:** 5 | **Medium:** 12 | **Low:** 3
```

### Layer 2: Detailed Findings

```
### [CRITICAL] S3 bucket `api-logs-prod` has public read access
- **Service:** S3
- **Resource ARN:** arn:aws:s3:::api-logs-prod
- **Source:** Security Hub / S3.2
- **Recommendation:** Remove public access; apply bucket policy restricting to VPC endpoint
- **Jira-ready:** yes
```

### Layer 3: Draft Jira Ticket (per actionable finding)

```
- **Summary:** [Security] S3 bucket api-logs-prod has public read access
- **Type:** Defect
- **Priority:** Highest (deduced: public exposure, production)
- **Story Points:** 2 (known fix, minimal investigation)
- **Parent:** CAMSRE-24846
- **Description:** <full finding detail + remediation steps>
```

## Lead Aggregation

The lead combines teammate outputs into:

1. **Executive summary** — cross-account totals, top 5 critical findings, trend vs last month
2. **Full findings report** — all findings grouped by severity, then by account/service
3. **Ticket creation prompt** — presents draft tickets, waits for human approval before creating
4. **Confluence update** — writes summary to the quarterly Confluence page
5. **Jira epic comment** — summary of the audit run added as a comment on the epic

The lead never auto-creates tickets. Human approval is required.

### Deduplication Keys

When aggregating cross-account findings, the lead deduplicates using these keys:

| Source | Deduplication Key | Example |
|--------|------------------|---------|
| AWS Inspector | CVE ID | CVE-2024-1234 across 3 accounts = 1 finding, 3 affected accounts |
| Security Hub | Control ID | S3.2 (public read) across 3 accounts = 1 finding, 3 affected accounts |
| IAM | No deduplication | IAM findings are account-specific by nature |
| Maintenance versions | Service + version | Grafana 10.2.1 on all 3 accounts = 1 finding |

## Workflow Sequence

### Phase 1: Context Gathering (Lead, sequential)

1. Fetch the epic from Jira — title, quarter, child stories
2. Read child stories to extract audit checklist (what was checked last month, what's new)
3. Fetch linked Confluence page for prior findings baseline
4. Resolve AWS accounts — from epic context or fall back to defaults

### Phase 2: Team Spawn (Lead, parallel)

5. Spawn one teammate per account (security) or per service domain (maintenance)
6. Each teammate receives:
   - Assigned AWS account ID(s) and profile
   - Audit checklist from Phase 1
   - Output format template (Layers 1-3)
   - Prior month's findings for comparison (new vs recurring)

### Phase 3: Investigation (Teammates, parallel)

7. Each teammate runs checks via AWS CLI with `--profile <assigned-profile>`
8. Each teammate writes findings to `~/.claude/audit-runs/<epic-key>/<teammate>.json` using the checkpoint schema (see below)
9. Each teammate notifies the lead when done

### Phase 4: Aggregation (Lead, sequential)

10. Collect all teammate outputs
11. Deduplicate cross-account findings (e.g., same AMI vulnerability across 3 accounts = 1 finding, 3 affected accounts)
12. Generate executive summary with cross-account comparison
13. Compare against prior month baseline — flag new, resolved, and recurring

### Phase 5: Human Handoff (Lead, interactive)

14. Present full report to user
15. Present draft Jira tickets — user approves all, selectively, or edits before creation
16. On approval: create tickets under epic, update Confluence page
17. Add comment on epic summarizing the audit run

## Confluence Page Semantics

**Discovery:** The lead searches for a Confluence page linked from the Jira epic via the standard "Confluence Page" web link. If multiple pages are linked, use the first match under the `camsre` space. If no page is linked, create a new child page under the quarterly parent page (e.g., under "CAM SRE Security Review Meetings - 2026") and link it to the epic.

**Update strategy:** Append a new H2 section with the audit date as the heading (e.g., `## 2026-03-26 Audit`). Never overwrite prior months — the page accumulates a running history.

## Checkpoint File Schema

Each teammate writes to `~/.claude/audit-runs/<epic-key>/<teammate>.json`:

**Security audit checkpoint** (one file per account):
```json
{
  "teammate": "security-prod",
  "epic_key": "CAMSRE-24846",
  "account_id": "809167139867",
  "status": "complete",
  "started_at": "2026-03-26T10:00:00Z",
  "completed_at": "2026-03-26T10:08:00Z",
  "findings": [ ... ],
  "errors": []
}
```

**Maintenance audit checkpoint** (one file per service domain, covers multiple accounts):
```json
{
  "teammate": "maint-grafana",
  "epic_key": "CAMSRE-24848",
  "account_ids": ["566161767908", "680833432085", "809167139867"],
  "status": "complete",
  "started_at": "2026-03-26T10:00:00Z",
  "completed_at": "2026-03-26T10:12:00Z",
  "services": [
    { "name": "grafana", "accounts": [
      { "account_id": "566161767908", "current_version": "10.2.1", "latest_version": "11.1.0" },
      ...
    ]}
  ],
  "errors": []
}
```

**`status` values:** `running` (teammate started), `complete` (all checks finished), `failed` (unrecoverable error).

**Re-run logic:** On re-invocation with the same epic key, the lead checks for existing checkpoint files:
- `status == "complete"` → skip, use cached results
- `status == "failed"` → re-spawn that teammate
- `status == "running"` AND `started_at` older than 30 minutes → treat as failed, re-spawn
- `status == "running"` AND `started_at` within 30 minutes → teammate may still be active, warn user before re-spawning

## Teammate Prompt Template

The lead constructs this prompt for each security audit teammate:

```
You are `{teammate_name}`, auditing AWS account `{account_name}` ({account_id}).

## Your Task
Run the following security checks against AWS profile `{profile}` and report all findings.

## Checklist
{checklist_items_from_epic_stories}

## AWS Commands
- Inspector: `aws inspector2 list-findings --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"},{"comparison":"EQUALS","value":"HIGH"}]}' --profile {profile}`
- Security Hub: `aws securityhub get-findings --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' --profile {profile}`
- IAM: `aws iam get-credential-report --profile {profile}` and `aws iam list-roles --profile {profile}`

## Prior Month Findings (for comparison)
{prior_findings_for_this_account}

## Output Format
Write your findings to `~/.claude/audit-runs/{epic_key}/{teammate_name}.json` using this schema:
- Set `status` to `running` immediately, then `complete` when done
- For each finding, include: severity, service, resource_arn, source, description, recommendation, jira_ready (boolean)
- Flag findings as `new` or `recurring` by comparing against prior month

## Rules
- Use ONLY `--profile {profile}` for all AWS commands
- Write ONLY to your assigned output file
- Do NOT access Jira, Confluence, or any MCP tools
- If an AWS command fails (auth expired, service unavailable), log the error and continue with remaining checks
```

The maintenance audit uses the same structure but with key differences:

```
You are `{teammate_name}`, auditing {domain} across all accounts.

## Your Task
Check current versions and patch status for {services_list} across these accounts:
{for each account: name, id, profile}

## Commands per Account
For EACH account profile, run:
{domain_specific_commands_with_profile_placeholder}

## Latest Available Versions
After checking current versions, determine the latest available:
{version_check_commands — e.g., curl GitHub releases API, vendor pages}

## Output Format
Write to `~/.claude/audit-runs/{epic_key}/{teammate_name}.json`.
For each service, include: service_name, accounts (array of {account_id, current_version, latest_version, behind_by, upgrade_risk}), recommendation.
```

## Configuration & Extensibility

### How other SRE teams adopt this

Nothing is hardcoded to CAM SRE. Everything is derived from context:

- **AWS accounts** — from epic labels/description, or `--accounts` arg
- **Audit checklist** — driven by epic's child stories
- **Confluence page** — discovered from epic's linked pages
- **Service list (maintenance)** — derived from child stories

### Defaults block (in skill file)

```yaml
defaults:
  accounts:
    - { id: "566161767908", name: "Staging", profile: "staging" }
    - { id: "680833432085", name: "QA", profile: "qa" }
    - { id: "809167139867", name: "Production", profile: "production" }
  security_checks:
    - inspector_findings
    - security_hub_compliance
    - iam_audit
  maintenance_services:
    - grafana
    - elasticsearch
    - cassandra
```

Other teams fork the skill and change the defaults. Everything else stays the same.

### Intentionally not configurable

- **Output format** — standardized for cross-team comparison
- **Ticket creation requires human approval** — safety guardrail
- **Layered output structure** — always summary > detail > tickets

## Prerequisites & Constraints

### Environment requirements

1. **Agent Teams enabled** — `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `settings.json`
2. **AWS SSO authenticated** — `aws sso login` for all target account profiles
3. **AWS services active** — Inspector and Security Hub enabled in each audited account (security audit)
4. **MCP servers running** — Jira + Confluence (mcp-atlassian) for ticket/page operations

### Experimental caveats

- **No session resume** — if lead dies mid-audit, must restart. Mitigated by teammates writing findings to files as they go (`~/.claude/audit-runs/<epic-key>/<teammate>.json`), so re-runs can skip completed accounts
- **File conflict prevention** — each teammate writes only to its own output file
- **Cost** — ~4x tokens vs single session for 3-teammate audit. Acceptable for monthly cadence
- **Permission prompts** — recommend pre-approving `aws inspector2`, `aws securityhub`, `aws iam` commands in Claude Code settings

### Failure handling

- If one teammate fails (auth expired, API error): lead continues with remaining teammates, flags failed account in report
- If all teammates fail: lead reports failure, suggests remediation (usually `aws sso login`)
- Partial results always preserved — lead never discards successful work because of another failure
- **SSO token expiry:** AWS SSO tokens last 1-8 hours depending on org config. If a teammate encounters `ExpiredTokenException`, it writes `status: "failed"` with the error to its checkpoint file. On re-run, the lead detects the failure and prompts the user to re-authenticate before re-spawning only the failed teammate(s) — completed teammates are skipped via checkpoint files
