---
name: maintenance-audit
description: Run a monthly support maintenance audit using Agent Teams — spawns parallel version/patch checks across service domains (Grafana, data stores, infrastructure), tied to a Jira epic. Produces a layered findings report with draft Jira tickets for approval.
---

# Maintenance Audit

Run a parallelized support maintenance audit across service domains using Agent Teams. Reads scope from a Jira epic, spawns one teammate per service domain, aggregates findings, and writes back to Jira/Confluence.

**Arguments available as:** $ARGUMENTS
- Epic key: `CAMSRE-24848` — audit services linked to this epic
- Epic key + overrides: `CAMSRE-24848 --accounts 566161767908:staging,680833432085:qa --services grafana,redis`

---

## Defaults

```yaml
accounts:
  - { id: "566161767908", name: "Staging", profile: "boomi-mashery-staging-ReadOnlyAccess" }
  - { id: "680833432085", name: "QA", profile: "boomi-mashery-saas-qa-ReadOnlyAccess" }
  - { id: "809167139867", name: "Production", profile: "boomi-mashery-production-ReadOnlyAccess" }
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

**1a.** Fetch epic and child stories via `mcp__mcp-atlassian__jira_get_issue` and `mcp__mcp-atlassian__jira_search` with JQL:

```
parent = <EPIC_KEY> AND issuetype in (Story, Task) AND status NOT IN (Done, Closed, Cancelled, Rejected) ORDER BY rank
```

Child story summaries become the **maintenance checklist**.

**1b.** Fetch linked Confluence page for prior month's version baseline. Use `mcp__mcp-atlassian__confluence_get_page` to read page content. Parse the most recent H2 section for prior version data.

**1c.** Resolve accounts (from `--accounts` or defaults).

**1d.** Resolve service domains (from `--services` override or defaults). If `--services` is provided, only spawn teammates whose domain includes a requested service.

**1e.** Check for checkpoint files in `~/.claude/audit-runs/<EPIC_KEY>/`:
- `"status": "complete"` → ask user whether to reuse cached results
- `"status": "failed"` or `"status": "running"` older than 30 min → flag for re-run
- No directory → create it: `mkdir -p ~/.claude/audit-runs/<EPIC_KEY>/`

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
aws ec2 describe-instances \
  --filters "Name=tag:Service,Values=grafana" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" \
  --profile {profile} --output json

If no tag filter works, try: Name=tag:Name,Values=*grafana* or Name=tag:Name,Values=*Grafana*.

### Check current version (per instance)
curl -sk https://{instance_ip}:3000/api/health

The response includes "version": "X.Y.Z".

If curl doesn't work (Grafana not directly accessible), try the Grafana MCP tool if available, or check the AMI name/tags for version info.

### Check latest available version
curl -s https://api.github.com/repos/grafana/grafana/releases/latest | python3 -c "import sys,json; print(json.load(sys.stdin)['tag_name'])"

## Prior Month Versions
{prior_version_data_or_"No prior data available"}

## Output Format
Write to ~/.claude/audit-runs/{epic_key}/maint-grafana.json:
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
Set status to running immediately, then complete when done.

## Rules
- Use ONLY --profile {profile} for all AWS commands
- Write ONLY to ~/.claude/audit-runs/{epic_key}/maint-grafana.json
- Do NOT access Jira, Confluence, or any MCP tools
- Do NOT modify any infrastructure — this is read-only
- If you get ExpiredTokenException, write status "failed" and stop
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
# Find ES instances
aws ec2 describe-instances \
  --filters "Name=tag:Service,Values=elasticsearch" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" \
  --profile {profile} --output json

# Check version (per instance)
curl -sk https://{instance_ip}:9200/ | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('version',{}).get('number','unknown'))"

### Cassandra — find nodes and check version via SSM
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

### Latest available versions
# Elasticsearch (check OpenSearch if applicable)
curl -s https://api.github.com/repos/elastic/elasticsearch/releases/latest | python3 -c "import sys,json; print(json.load(sys.stdin)['tag_name'])"

# Cassandra
curl -s https://api.github.com/repos/apache/cassandra/tags | python3 -c "import sys,json; tags=json.load(sys.stdin); print(tags[0]['name'] if tags else 'unknown')"

## Output Format
Write to ~/.claude/audit-runs/{epic_key}/maint-data.json using the same schema as maint-grafana, with entries for each service (elasticsearch, cassandra).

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

Flag AMIs older than 90 days.

### OS Patch Compliance via SSM
aws ssm describe-instance-information \
  --filters "Key=PingStatus,Values=Online" \
  --query "InstanceInformationList[].[InstanceId,PlatformName,PlatformVersion]" \
  --profile {profile} --output json

aws ssm list-compliance-items \
  --filters "Key=ComplianceType,Values=Patch" "Key=Status,Values=NON_COMPLIANT" \
  --profile {profile} --output json

## Output Format
Write to ~/.claude/audit-runs/{epic_key}/maint-infra.json:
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
