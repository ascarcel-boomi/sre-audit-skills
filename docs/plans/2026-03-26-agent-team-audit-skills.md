# Agent Team Audit Skills — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create two Claude Code skills (`security-audit` and `maintenance-audit`) that use Agent Teams to parallelize monthly infrastructure audits tied to Jira epics.

**Architecture:** Each skill is a standalone SKILL.md file in `~/.claude/skills/`. The skill prompt orchestrates an agent team: a lead that reads Jira/Confluence context and spawns teammates, teammates that run AWS CLI checks in parallel, and a lead aggregation phase that produces a layered report and draft Jira tickets for human approval.

**Tech Stack:** Claude Code skills (SKILL.md), Agent Teams (experimental), AWS CLI (Inspector, Security Hub, IAM, EC2, SSM), MCP tools (mcp-atlassian for Jira/Confluence), JSON checkpoint files.

**Spec:** `docs/superpowers/specs/2026-03-26-agent-team-audit-skills-design.md`

---

## File Structure

| File | Responsibility |
|------|---------------|
| `~/.claude/skills/security-audit/SKILL.md` | Security audit skill — context gathering, team spawn, aggregation, reporting |
| `~/.claude/skills/maintenance-audit/SKILL.md` | Maintenance audit skill — same structure, version/patch checks |
| `~/.claude/settings.json` | Enable Agent Teams env var |

No test files — these are prompt-based skills, not code. Validation is manual (invoke the skill against a real Jira epic).

---

### Task 1: Enable Agent Teams

**Files:**
- Modify: `~/.claude/settings.json`

- [ ] **Step 1: Read current settings**

Read `~/.claude/settings.json` to understand existing structure.

- [ ] **Step 2: Add Agent Teams env var (safe merge)**

Use this command to safely merge the new env var without overwriting existing settings:

```bash
python3 -c "
import json, os
path = os.path.expanduser('~/.claude/settings.json')
with open(path) as f: d = json.load(f)
d.setdefault('env', {})['CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS'] = '1'
with open(path, 'w') as f: json.dump(d, f, indent=2)
print('Added CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1')
"
```

**Do NOT overwrite the file.** The existing settings contain `model`, `hooks`, `statusLine`, `enabledPlugins`, and other critical config.

- [ ] **Step 3: Add pre-approved AWS CLI commands**

Add permission patterns for the AWS CLI commands teammates will use, to avoid permission prompt spam during agent team execution:

```bash
python3 -c "
import json, os
path = os.path.expanduser('~/.claude/settings.json')
with open(path) as f: d = json.load(f)
allows = d.setdefault('permissions', {}).setdefault('allow', [])
patterns = [
    'Bash(aws inspector2 *)',
    'Bash(aws securityhub *)',
    'Bash(aws iam *)',
    'Bash(aws ec2 describe-*)',
    'Bash(aws ssm *)',
    'Bash(mkdir -p ~/.claude/audit-runs/*)',
]
for p in patterns:
    if p not in allows:
        allows.append(p)
with open(path, 'w') as f: json.dump(d, f, indent=2)
print('Added', len(patterns), 'permission patterns')
"
```

- [ ] **Step 4: Add audit-runs to gitexcludes**

Prevent checkpoint files from cluttering git status:

```bash
echo 'audit-runs/' >> ~/.claude/.gitignore 2>/dev/null || echo 'audit-runs/' >> ~/.gitexcludes
```

- [ ] **Step 5: Verify**

Run: `cat ~/.claude/settings.json | python3 -m json.tool`
Expected: Valid JSON with the new env var and permission patterns present.

- [ ] **Step 6: Commit**

```bash
cd ~ && git add .claude/settings.json
git commit -m "feat: enable Claude Code Agent Teams and pre-approve AWS CLI commands"
```

---

### Task 2: Create the security-audit skill

**Files:**
- Create: `~/.claude/skills/security-audit/SKILL.md`

This is the largest task. The SKILL.md contains the full orchestration prompt.

- [ ] **Step 1: Create skill directory**

```bash
mkdir -p ~/.claude/skills/security-audit
```

- [ ] **Step 2: Write the SKILL.md file**

Create `~/.claude/skills/security-audit/SKILL.md` with the following content. The file is the entire skill — it must be complete and self-contained.

```markdown
---
name: security-audit
description: Run a monthly security audit using Agent Teams — spawns parallel AWS Inspector + Security Hub + IAM checks across accounts, tied to a Jira epic. Produces a layered findings report with draft Jira tickets for approval.
---

# Security Audit

Run a parallelized security audit across AWS accounts using Agent Teams. Reads scope from a Jira epic, spawns one teammate per account, aggregates findings, and writes back to Jira/Confluence.

**Arguments available as:** $ARGUMENTS
- Epic key: `CAMSRE-24846` — audit accounts linked to this epic
- Epic key + accounts override: `CAMSRE-24846 --accounts 123456,789012`

---

## Defaults

```yaml
accounts:
  - { id: "566161767908", name: "Staging", profile: "staging" }
  - { id: "680833432085", name: "QA", profile: "qa" }
  - { id: "809167139867", name: "Production", profile: "production" }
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
```bash
aws inspector2 list-findings \
  --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"},{"comparison":"EQUALS","value":"HIGH"}]}' \
  --profile {profile} \
  --output json
```
If results are paginated (nextToken present), continue fetching until all results are collected.

### 2. Security Hub Compliance Failures
```bash
aws securityhub get-findings \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --profile {profile} \
  --max-items 200 \
  --output json
```
If results are paginated, continue fetching.

### 3. IAM Audit
```bash
aws iam generate-credential-report --profile {profile}
# Wait for completion, then:
aws iam get-credential-report --profile {profile} --output json
aws iam list-roles --profile {profile} --output json
```
Flag: roles not used in 90+ days, policies with `"Effect": "Allow", "Action": "*", "Resource": "*"`.

## Prior Month Findings (for comparison)
{prior_findings_json_for_this_account_or_"No prior findings available"}

## Output Format
1. First, create the output file and set status to running:
   Write to `~/.claude/audit-runs/{epic_key}/security-{account_name_lowercase}.json`:
   ```json
   {"teammate":"security-{account_name_lowercase}","epic_key":"{epic_key}","account_id":"{account_id}","status":"running","started_at":"{iso_timestamp}","findings":[],"errors":[]}
   ```

2. As you complete each check, append findings to your working list.

3. For each finding, use this structure:
   ```json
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
   ```

4. When all checks are complete, update the file with `"status": "complete"` and `"completed_at"`.

5. If any AWS command fails, log the error in the `errors` array and continue with remaining checks. Only set `"status": "failed"` if ALL commands fail.

## Rules
- Use ONLY `--profile {profile}` for all AWS commands
- Write ONLY to your assigned output file: `~/.claude/audit-runs/{epic_key}/security-{account_name_lowercase}.json`
- Do NOT access Jira, Confluence, or any MCP tools
- Do NOT modify any infrastructure — this is read-only
- If you get `ExpiredTokenException`, write status "failed" with the error and stop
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
```

- [ ] **Step 3: Verify skill is recognized**

Run: `ls -la ~/.claude/skills/security-audit/SKILL.md`
Expected: File exists with the content written above.

- [ ] **Step 4: Commit**

```bash
cd ~ && git add .claude/skills/security-audit/SKILL.md
git commit -m "feat: add security-audit skill using Agent Teams"
```

---

### Task 3: Create the maintenance-audit skill

**Files:**
- Create: `~/.claude/skills/maintenance-audit/SKILL.md`

- [ ] **Step 1: Create skill directory**

```bash
mkdir -p ~/.claude/skills/maintenance-audit
```

- [ ] **Step 2: Write the SKILL.md file**

Create `~/.claude/skills/maintenance-audit/SKILL.md` with the following content:

```markdown
---
name: maintenance-audit
description: Run a monthly support maintenance audit using Agent Teams — spawns parallel version/patch checks across service domains (Grafana, data stores, infrastructure), tied to a Jira epic. Produces a layered findings report with draft Jira tickets for approval.
---

# Maintenance Audit

Run a parallelized support maintenance audit across service domains using Agent Teams. Reads scope from a Jira epic, spawns one teammate per service domain, aggregates findings, and writes back to Jira/Confluence.

**Arguments available as:** $ARGUMENTS
- Epic key: `CAMSRE-24848` — audit services linked to this epic
- Epic key + overrides: `CAMSRE-24848 --accounts 123456,789012 --services grafana,redis`

---

## Defaults

```yaml
accounts:
  - { id: "566161767908", name: "Staging", profile: "staging" }
  - { id: "680833432085", name: "QA", profile: "qa" }
  - { id: "809167139867", name: "Production", profile: "production" }
maintenance_domains:
  - name: grafana
    teammate: maint-grafana
    services: [grafana]
  - name: data
    teammate: maint-data
    services: [elasticsearch, cassandra]
  - name: infra
    teammate: maint-infra
    services: [os-patches, ami-age]
```

---

## Step 0: Parse Input

Parse `$ARGUMENTS`:

| Pattern | Detection | Action |
|---|---|---|
| Matches `^[A-Z]+-\d+$` | Epic key only | Use epic key, default accounts + services |
| Contains `--accounts` | Accounts override | Parse `id:profile` pairs, or match bare IDs against defaults |
| Contains `--services` | Services override | Parse comma-separated service names, map to domains |

If no arguments, prompt: "Please provide a Jira epic key (e.g., `CAMSRE-24848`)."

---

## Step 1: Context Gathering

Same as security-audit Step 1:

**1a.** Fetch epic and child stories via MCP. Child story summaries become the **maintenance checklist**.

**1b.** Fetch linked Confluence page for prior month's version baseline.

**1c.** Resolve accounts (from `--accounts` or defaults).

**1d.** Resolve service domains (from `--services` override or defaults). If `--services` is provided, only spawn teammates whose domain includes a requested service.

**1e.** Check for checkpoint files in `~/.claude/audit-runs/<EPIC_KEY>/`.

---

## Step 2: Spawn Agent Team

Spawn one teammate per **service domain** (not per account). Each teammate checks all accounts.

**Teammate prompt for `maint-grafana`:**

```
You are `maint-grafana`, checking Grafana version and patch status across all accounts.

## Your Task
For each AWS account, determine the current Grafana version deployed and compare against the latest available release.

## Accounts to Check
{for each account:}
- {account_name} ({account_id}), profile: {profile}

## Commands

### Find Grafana instances per account
```bash
aws ec2 describe-instances \
  --filters "Name=tag:Service,Values=grafana" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" \
  --profile {profile} --output json
```
If no tag filter works, try: `Name=tag:Name,Values=*grafana*` or `Name=tag:Name,Values=*Grafana*`.

### Check current version (per instance)
```bash
curl -sk https://{instance_ip}:3000/api/health
```
The response includes `"version": "X.Y.Z"`.

If curl doesn't work (Grafana not directly accessible), try the Grafana MCP tool if available, or check the AMI name/tags for version info.

### Check latest available version
```bash
curl -s https://api.github.com/repos/grafana/grafana/releases/latest | python3 -c "import sys,json; print(json.load(sys.stdin)['tag_name'])"
```

## Prior Month Versions
{prior_version_data_or_"No prior data available"}

## Output Format
Write to `~/.claude/audit-runs/{epic_key}/maint-grafana.json`:
```json
{
  "teammate": "maint-grafana",
  "epic_key": "{epic_key}",
  "account_ids": ["{id1}", "{id2}", "{id3}"],
  "status": "running",
  "started_at": "{iso_timestamp}",
  "services": [
    {
      "name": "grafana",
      "accounts": [
        {
          "account_id": "{id}",
          "account_name": "{name}",
          "current_version": "X.Y.Z",
          "latest_version": "X.Y.Z",
          "behind_by": "N major/minor/patch versions",
          "instances_checked": ["i-xxx"],
          "upgrade_risk": "low|medium|high",
          "upgrade_notes": "changelog highlights relevant to our deployment"
        }
      ],
      "recommendation": "Upgrade to X.Y.Z — contains security fixes for CVE-..."
    }
  ],
  "errors": []
}
```
Set `status` to `running` immediately, then `complete` when done.

## Rules
- Use ONLY `--profile {profile}` for all AWS commands
- Write ONLY to `~/.claude/audit-runs/{epic_key}/maint-grafana.json`
- Do NOT access Jira, Confluence, or any MCP tools
- Do NOT modify any infrastructure — this is read-only
- If you get `ExpiredTokenException`, write status "failed" and stop
```

**Teammate prompt for `maint-data`:**

```
You are `maint-data`, checking data store versions (Elasticsearch, Cassandra) across all accounts.

## Your Task
For each AWS account, determine the current versions of Elasticsearch and Cassandra and compare against latest available.

## Accounts to Check
{for each account:}
- {account_name} ({account_id}), profile: {profile}

## Commands

### Elasticsearch — find clusters and check version
```bash
# Find ES instances
aws ec2 describe-instances \
  --filters "Name=tag:Service,Values=elasticsearch" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" \
  --profile {profile} --output json

# Check version (per instance)
curl -sk https://{instance_ip}:9200/ | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('version',{}).get('number','unknown'))"
```

### Cassandra — find nodes and check version via SSM
```bash
# Find Cassandra instances
aws ec2 describe-instances \
  --filters "Name=tag:Service,Values=cassandra" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,Tags[?Key=='Name'].Value|[0]]" \
  --profile {profile} --output json

# Check version via SSM (per instance)
aws ssm send-command \
  --instance-ids {instance_id} \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["nodetool version"]' \
  --profile {profile} --output json
# Then fetch output:
aws ssm get-command-invocation \
  --command-id {command_id} \
  --instance-id {instance_id} \
  --profile {profile} --output json
```

### Latest available versions
```bash
# Elasticsearch (check OpenSearch if applicable)
curl -s https://api.github.com/repos/elastic/elasticsearch/releases/latest | python3 -c "import sys,json; print(json.load(sys.stdin)['tag_name'])"

# Cassandra
curl -s https://api.github.com/repos/apache/cassandra/tags | python3 -c "import sys,json; tags=json.load(sys.stdin); print(tags[0]['name'] if tags else 'unknown')"
```

## Output Format
Write to `~/.claude/audit-runs/{epic_key}/maint-data.json` using the same schema as maint-grafana, with entries for each service (elasticsearch, cassandra).

## Rules
Same as maint-grafana.
```

**Teammate prompt for `maint-infra`:**

```
You are `maint-infra`, checking OS patches, AMI age, and infrastructure component versions across all accounts.

## Your Task
For each AWS account, check OS patch compliance and AMI freshness.

## Accounts to Check
{for each account:}
- {account_name} ({account_id}), profile: {profile}

## Commands

### AMI Age Check
```bash
# List unique AMIs in use
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[ImageId]" \
  --profile {profile} --output json | python3 -c "import sys,json; print(json.dumps(list(set(i[0] for i in json.load(sys.stdin)))))"

# Check creation date per AMI
aws ec2 describe-images \
  --image-ids {ami_ids} \
  --query "Images[].[ImageId,Name,CreationDate]" \
  --profile {profile} --output json
```
Flag AMIs older than 90 days.

### OS Patch Compliance via SSM
```bash
aws ssm describe-instance-information \
  --filters "Key=PingStatus,Values=Online" \
  --query "InstanceInformationList[].[InstanceId,PlatformName,PlatformVersion]" \
  --profile {profile} --output json

aws ssm list-compliance-items \
  --filters "Key=ComplianceType,Values=Patch" "Key=Status,Values=NON_COMPLIANT" \
  --profile {profile} --output json
```

## Output Format
Write to `~/.claude/audit-runs/{epic_key}/maint-infra.json`:
```json
{
  "teammate": "maint-infra",
  "epic_key": "{epic_key}",
  "account_ids": [...],
  "status": "running",
  "started_at": "...",
  "services": [
    {
      "name": "ami-age",
      "accounts": [
        {
          "account_id": "...",
          "account_name": "...",
          "amis_total": 15,
          "amis_stale": 3,
          "oldest_ami_days": 180,
          "stale_amis": [{"ami_id": "...", "name": "...", "age_days": 180}]
        }
      ],
      "recommendation": "Refresh 3 AMIs older than 90 days"
    },
    {
      "name": "os-patches",
      "accounts": [
        {
          "account_id": "...",
          "non_compliant_instances": 5,
          "non_compliant_patches": [{"instance_id": "...", "patch_id": "...", "severity": "..."}]
        }
      ],
      "recommendation": "5 instances have non-compliant patches — schedule patch window"
    }
  ],
  "errors": []
}
```

## Rules
Same as other teammates.
```

Spawn all teammates by calling the Agent tool multiple times in the same response. Claude Code executes concurrent Agent calls in parallel. Do NOT use `run_in_background` (that parameter is for the Bash tool, not Agent).

---

## Step 3: Wait for Teammates

Monitor teammate completion. Check checkpoint files:

```bash
ls ~/.claude/audit-runs/<EPIC_KEY>/maint-*.json
```

Read each file and check the `status` field. If any teammate is still running after 15 minutes, check in on them.

---

## Step 4: Aggregate Findings

**4a. Read all checkpoint files:**

```bash
ls ~/.claude/audit-runs/<EPIC_KEY>/maint-*.json
```

Read each JSON file: `maint-grafana.json`, `maint-data.json`, `maint-infra.json`.

**4b. Deduplicate:**

| Source | Dedup Key |
|--------|-----------|
| Version checks | Service + version (e.g., Grafana 10.2.1 on all 3 accounts = 1 finding) |
| AMI age | AMI ID (same AMI used across accounts = 1 finding) |
| Patch compliance | No dedup (instance-specific) |

**4c. Classify:**

- **New gap:** service was current last month, now behind
- **Recurring gap:** service was already behind last month and still is
- **Resolved:** service was behind last month, now current

**4d. Build executive summary:**

```
## Maintenance Audit — {epic_key} — {date}

### Version Status
| Service | Staging | QA | Production | Latest | Behind By | Risk |
|---------|---------|-----|------------|--------|-----------|------|
| Grafana | 10.2.1 | 10.2.1 | 10.1.5 | 11.1.0 | 2 minor | Medium |
| Elasticsearch | 8.12.0 | 8.12.0 | 8.11.4 | 8.14.0 | 3 minor | Medium |
| Cassandra | 4.1.3 | 4.1.3 | 4.1.3 | 4.1.4 | 1 patch | Low |

### AMI Health
| Account | Total AMIs | Stale (>90d) | Oldest (days) |
|---------|-----------|-------------|---------------|
| Staging | 12 | 2 | 145 |
| QA | 10 | 1 | 120 |
| Production | 15 | 3 | 180 |

### Patch Compliance
| Account | Compliant | Non-Compliant | Critical Patches Missing |
|---------|----------|---------------|-------------------------|
| Staging | 45 | 3 | 0 |
| QA | 40 | 2 | 0 |
| Production | 50 | 5 | 1 |

### Trend vs Prior Month
- Services upgraded since last month: X
- New version gaps: X
- Unchanged: X

### Errors / Incomplete Checks
- [any teammate errors]
```

---

## Step 5: Present Report

Present the executive summary to the user, followed by detailed per-service breakdown from each teammate's findings.

---

## Step 6: Draft Jira Tickets

For each version gap, stale AMI, or patch compliance issue, prepare a draft ticket:

```
- **Summary:** [Maintenance] Upgrade {service} from {current} to {latest}
- **Type:** Task
- **Priority:** {High if EOL/security-related version gap, Medium if feature gap, Low if minor/patch}
- **Story Points:** {2 for patch application, 3 for minor version upgrade, 5 for major version upgrade}
- **Parent:** {epic_key}
- **Description:**
  **Current Version:** {current} across {accounts}
  **Latest Available:** {latest}
  **Behind By:** {N versions}
  **Upgrade Risk:** {low|medium|high}
  **Changelog Highlights:** {relevant changes}
  **Recommendation:** {upgrade steps}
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

**If a Confluence page was found in Step 1:**

Use `mcp__mcp-atlassian__confluence_update_page` to append a new H2 section:

```markdown
## {date} Maintenance Audit

### Version Matrix
{version_status_table}

### AMI Health
{ami_table}

### Patch Compliance
{patch_table}

### Tickets Created
{list of created Jira ticket keys with links}
```

**If no Confluence page exists:**

Use `mcp__mcp-atlassian__confluence_create_page` to create a new page as a child of the quarterly parent page (e.g., "CAM SRE Support Maintenance Review Meetings - Q2CY26"). Link it to the epic.

---

## Step 8: Epic Comment

Add a comment on the epic using `mcp__mcp-atlassian__jira_add_comment`:

```
Maintenance Audit completed {date}.
- Services checked: {list}
- Accounts audited: {list}
- Version gaps found: {N}
- AMIs stale (>90d): {N}
- Non-compliant patches: {N}
- Tickets created: {list of keys}
- Full report: {confluence_page_link}
```

---

## Tool Access Rules

| Role | Bash (AWS CLI) | MCP (Jira/Confluence) | MCP (Grafana) | File Write |
|------|---------------|----------------------|---------------|------------|
| Lead (this skill) | No | Yes | Yes (version checks if needed) | Yes (aggregated report) |
| Teammates | Yes (`--profile`) | No | No | Yes (own checkpoint only) |
```

- [ ] **Step 3: Verify skill is recognized**

Run: `ls -la ~/.claude/skills/maintenance-audit/SKILL.md`
Expected: File exists.

- [ ] **Step 4: Commit**

```bash
cd ~ && git add .claude/skills/maintenance-audit/SKILL.md
git commit -m "feat: add maintenance-audit skill using Agent Teams"
```

---

### Task 4: Smoke test — security-audit skill

**Files:** None (manual validation)

- [ ] **Step 1: Verify AWS SSO is active**

```bash
aws sts get-caller-identity --profile staging
aws sts get-caller-identity --profile qa
aws sts get-caller-identity --profile production
```

If any fail, run `aws sso login` first.

- [ ] **Step 2: Invoke the skill**

In Claude Code, run:
```
/security-audit CAMSRE-24846
```

- [ ] **Step 3: Verify Phase 1 (Context Gathering)**

Confirm:
- Epic is fetched and child stories are listed
- Confluence page baseline is loaded (or noted as missing)
- Accounts are resolved correctly

- [ ] **Step 4: Verify Phase 2-3 (Team Spawn + Investigation)**

Confirm:
- 3 teammates are spawned (one per account)
- Checkpoint files appear in `~/.claude/audit-runs/CAMSRE-24846/`
- Each teammate writes findings in the expected JSON schema

- [ ] **Step 5: Verify Phase 4-5 (Aggregation + Report)**

Confirm:
- Executive summary is generated with cross-account totals
- Findings are deduplicated where appropriate
- Draft Jira tickets are presented for approval

- [ ] **Step 6: Test ticket creation (approve 1-2 drafts)**

Approve 1-2 tickets and verify they are created in Jira under the correct epic with correct fields (story points via `customfield_10008`, priority, parent).

- [ ] **Step 7: Document any issues**

If anything fails or behaves unexpectedly, note it for iteration. Common issues:
- Permission prompts interrupting flow → add to pre-approved commands
- Pagination not handled → teammate prompt needs adjustment
- SSO expiry → note token lifetime for the team

---

### Task 5: Smoke test — maintenance-audit skill

**Files:** None (manual validation)

- [ ] **Step 1: Invoke the skill**

```
/maintenance-audit CAMSRE-24848
```

- [ ] **Step 2: Verify domain-based teammate split**

Confirm:
- 3 teammates spawned: maint-grafana, maint-data, maint-infra
- Each teammate checks all 3 accounts within their domain
- Checkpoint files appear in `~/.claude/audit-runs/CAMSRE-24848/`

- [ ] **Step 3: Verify version comparison output**

Confirm:
- Version matrix shows current vs latest for each service
- AMI age and patch compliance are reported
- Upgrade risk assessments are reasonable

- [ ] **Step 4: Test ticket creation**

Approve 1-2 maintenance tickets and verify creation in Jira.

- [ ] **Step 5: Document any issues**

Same as security-audit Task 4 Step 7.

---

### Task 6: Update memory and CLAUDE.md

**Files:**
- Modify: `~/.claude/projects/-Users-adamscarcella/memory/MEMORY.md`
- Create: `~/.claude/projects/-Users-adamscarcella/memory/reference_audit_skills.md`

- [ ] **Step 1: Create memory file for the audit skills**

Create `reference_audit_skills.md`:

```markdown
---
name: Agent Team Audit Skills
description: Two Claude Code skills (security-audit, maintenance-audit) using Agent Teams for parallelized monthly infrastructure audits
type: reference
---

- Skills: `~/.claude/skills/security-audit/` and `~/.claude/skills/maintenance-audit/`
- Spec: `docs/superpowers/specs/2026-03-26-agent-team-audit-skills-design.md`
- Plan: `docs/superpowers/plans/2026-03-26-agent-team-audit-skills.md`
- Checkpoint files: `~/.claude/audit-runs/<epic-key>/`
- Requires: Agent Teams enabled (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`), AWS SSO auth, mcp-atlassian MCP server
- Invocation: `/security-audit <EPIC_KEY>`, `/maintenance-audit <EPIC_KEY>`
```

- [ ] **Step 2: Update MEMORY.md index**

Add under the References section:
```
- [Agent Team Audit Skills](reference_audit_skills.md) — security-audit + maintenance-audit skills, checkpoints, prerequisites
```

- [ ] **Step 3: Commit**

```bash
cd ~ && git add .claude/projects/-Users-adamscarcella/memory/reference_audit_skills.md .claude/projects/-Users-adamscarcella/memory/MEMORY.md
git commit -m "docs: add memory reference for agent team audit skills"
```
