---
name: security-audit
description: Run a monthly security audit using Agent Teams — spawns parallel AWS Inspector + Security Hub + IAM checks across accounts, tied to a Jira epic. Produces a layered findings report with draft Jira tickets for approval.
---

# Security Audit

Run a parallelized security audit across AWS accounts using Agent Teams. Reads scope from a Jira epic, spawns one teammate per account, aggregates findings, and writes back to Jira/Confluence.

**Arguments available as:** $ARGUMENTS
- Epic key: `CAMSRE-24846` — audit accounts linked to this epic
- Epic key + accounts override: `CAMSRE-24846 --accounts 566161767908:staging,680833432085:qa`

---

## Defaults

```yaml
accounts:
  - { id: "566161767908", name: "Staging", profile: "boomi-mashery-staging-ReadOnlyAccess" }
  - { id: "680833432085", name: "QA", profile: "boomi-mashery-saas-qa-ReadOnlyAccess" }
  - { id: "809167139867", name: "Production", profile: "boomi-mashery-production-ReadOnlyAccess" }
security_checks:
  - inspector_findings
  - security_hub_compliance
  - iam_audit
```

---

## Step 0: Parse Input

Parse `$ARGUMENTS`:

| Pattern | Detection | Action |
|---|---|---|
| Matches `^[A-Z]+-\d+$` | Epic key only | Use epic key, use default accounts |
| Contains `--accounts` | Epic key + accounts override | Parse `id:profile` pairs (e.g., `123456:staging,789012:qa`) |

If `--accounts` values are bare IDs (no `:profile`), attempt to match against the defaults block. If no match, error: "Unknown account {id} — please provide as `id:profile` (e.g., `566161767908:staging`)."

If no arguments, prompt: "Please provide a Jira epic key (e.g., `CAMSRE-24846`)."

---

## Step 1: Context Gathering

**1a. Fetch the epic and its children:**

Use `mcp__mcp-atlassian__jira_get_issue` to fetch the epic. Then use `mcp__mcp-atlassian__jira_search` with JQL:

```
parent = <EPIC_KEY> AND issuetype in (Story, Task) AND status NOT IN (Done, Closed, Cancelled, Rejected) ORDER BY rank
```

Extract from child stories:
- Summary of each story → becomes the **audit checklist**
- Any story descriptions with specific checks → add to checklist detail

**1b. Fetch Confluence baseline:**

Use `mcp__mcp-atlassian__jira_get_issue` on the epic and look for remote links / web links pointing to Confluence. If found, use `mcp__mcp-atlassian__confluence_get_page` to read the page content.

Parse the most recent H2 section (prior month's audit) to extract **prior findings** for comparison.

If no Confluence page is linked, note this — the lead will create one during aggregation.

**1c. Resolve accounts:**

If `--accounts` was provided, use those. Otherwise use the defaults block above.

**1d. Check for checkpoint files:**

Check `~/.claude/audit-runs/<EPIC_KEY>/` for existing checkpoint files:
- If a file exists with `"status": "complete"`, report: "Found cached results for [teammate]. Use these? (y/n)"
- If `"status": "failed"` or `"status": "running"` with `started_at` older than 30 minutes, flag for re-run.
- If no checkpoint directory exists, create it: `mkdir -p ~/.claude/audit-runs/<EPIC_KEY>/`

---

## Step 2: Spawn Agent Team

Create an agent team with one teammate per account. Use the Agent tool to spawn each teammate.

**Teammate spawn prompt template:**

For each account, spawn a teammate with this prompt:

```
You are `security-{account_name_lowercase}`, auditing AWS account `{account_name}` ({account_id}).

## Your Task
Run the following security checks against AWS profile `{profile}` and report all findings.

## Checklist
{checklist_items_extracted_from_epic_stories}

## AWS Commands

### 1. Inspector Findings (Critical + High)
aws inspector2 list-findings \
  --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"},{"comparison":"EQUALS","value":"HIGH"}]}' \
  --profile {profile} \
  --output json

If results are paginated (nextToken present), continue fetching until all results are collected.

### 2. Security Hub Compliance Failures
aws securityhub get-findings \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --profile {profile} \
  --max-items 200 \
  --output json

If results are paginated, continue fetching.

### 3. IAM Audit
aws iam generate-credential-report --profile {profile}
# Wait for completion, then:
aws iam get-credential-report --profile {profile} --output json
aws iam list-roles --profile {profile} --output json

Flag: roles not used in 90+ days, policies with "Effect": "Allow", "Action": "*", "Resource": "*".

## Prior Month Findings (for comparison)
{prior_findings_json_for_this_account_or_"No prior findings available"}

## Output Format
1. First, create the output file and set status to running:
   Write to ~/.claude/audit-runs/{epic_key}/security-{account_name_lowercase}.json:
   {"teammate":"security-{account_name_lowercase}","epic_key":"{epic_key}","account_id":"{account_id}","status":"running","started_at":"{iso_timestamp}","findings":[],"errors":[]}

2. As you complete each check, append findings to your working list.

3. For each finding, use this structure:
   {
     "severity": "CRITICAL|HIGH|MEDIUM|LOW",
     "service": "S3|IAM|EC2|...",
     "resource_arn": "arn:aws:...",
     "source": "Inspector|SecurityHub|IAM",
     "source_id": "CVE-XXXX-XXXX or control-id (e.g., S3.2)",
     "title": "Short description",
     "description": "Full detail",
     "recommendation": "Remediation steps",
     "jira_ready": true,
     "comparison": "new|recurring"
   }

4. When all checks are complete, update the file with "status": "complete" and "completed_at".

5. If any AWS command fails, log the error in the errors array and continue with remaining checks. Only set "status": "failed" if ALL commands fail.

## Rules
- Use ONLY --profile {profile} for all AWS commands
- Write ONLY to your assigned output file: ~/.claude/audit-runs/{epic_key}/security-{account_name_lowercase}.json
- Do NOT access Jira, Confluence, or any MCP tools
- Do NOT modify any infrastructure — this is read-only
- If you get ExpiredTokenException, write status "failed" with the error and stop
```

Spawn all teammates by calling the Agent tool multiple times in the same response. Claude Code executes concurrent Agent calls in parallel. Do NOT use `run_in_background` (that parameter is for the Bash tool, not Agent).

---

## Step 3: Wait for Teammates

Monitor teammate completion. As each teammate finishes, read their checkpoint file from `~/.claude/audit-runs/<EPIC_KEY>/`.

If any teammate is still running after 15 minutes, check in on them.

---

## Step 4: Aggregate Findings

**4a. Read all checkpoint files:**

```bash
ls ~/.claude/audit-runs/<EPIC_KEY>/security-*.json
```

Read each file and parse the findings arrays.

**4b. Deduplicate cross-account findings:**

| Source | Dedup Key |
|--------|-----------|
| Inspector | `source_id` (CVE ID) |
| Security Hub | `source_id` (control ID, e.g., S3.2) |
| IAM | No dedup (account-specific) |

For duplicates: merge into one finding with `affected_accounts` array.

**4c. Classify findings:**

- **New:** not in prior month baseline
- **Recurring:** matches a prior finding by source_id
- **Resolved:** in prior baseline but not in current findings

**4d. Build executive summary:**

```
## Security Audit — {epic_key} — {date}

### Cross-Account Summary
| Severity | Staging | QA | Production | Total |
|----------|---------|-----|------------|-------|
| Critical | X | X | X | X |
| High | X | X | X | X |
| Medium | X | X | X | X |

### Top 5 Critical Findings
1. ...

### Trend vs Prior Month
- New findings: X
- Recurring: X
- Resolved: X

### Errors / Incomplete Checks
- [any teammate errors]
```

---

## Step 5: Present Report

Present the executive summary to the user, followed by the full findings grouped by severity.

---

## Step 6: Draft Jira Tickets

For each finding where `jira_ready == true`, prepare a draft ticket:

```
- **Summary:** [Security] {title}
- **Type:** Defect
- **Priority:** {deduce from severity + environment: Critical in Prod = Highest, Critical in non-prod = High, etc.}
- **Story Points:** {estimate: 1 for config fix, 2 for known remediation, 3 for investigation needed, 5 for complex fix}
- **Parent:** {epic_key}
- **Description:**
  **Finding:** {description}
  **Source:** {source} / {source_id}
  **Affected Accounts:** {list}
  **Recommendation:** {recommendation}
```

Present all draft tickets and ask:
> "I've prepared {N} draft Jira tickets. Options:
> 1. **Create all** — create all tickets under {epic_key}
> 2. **Review individually** — I'll present each one for approval
> 3. **Skip ticket creation** — just save the report
>
> Which option?"

On approval, use `mcp__mcp-atlassian__jira_create_issue` for each ticket. Use `customfield_10008` for story points in `additional_fields`.

---

## Step 7: Update Confluence

**If a Confluence page was found in Step 1b:**

Use `mcp__mcp-atlassian__confluence_update_page` to append a new H2 section:

```markdown
## {date} Security Audit

### Summary
{executive_summary}

### Findings
{findings_table}

### Tickets Created
{list of created Jira ticket keys with links}
```

**If no Confluence page exists:**

Use `mcp__mcp-atlassian__confluence_create_page` to create a new page as a child of the quarterly parent page (e.g., "CAM SRE Security Review Meetings - Q2CY26"). Link it to the epic.

---

## Step 8: Epic Comment

Add a comment on the epic using `mcp__mcp-atlassian__jira_add_comment`:

```
Security Audit completed {date}.
- Accounts audited: {list}
- Findings: {critical} Critical, {high} High, {medium} Medium
- New since last month: {N}
- Tickets created: {list of keys}
- Full report: {confluence_page_link}
```

---

## Tool Access Rules

| Role | Bash (AWS CLI) | MCP (Jira/Confluence) | MCP (Grafana) | File Write |
|------|---------------|----------------------|---------------|------------|
| Lead (this skill) | No | Yes | Yes (version checks if needed) | Yes (aggregated report) |
| Teammates | Yes (`--profile`) | No | No | Yes (own checkpoint only) |
