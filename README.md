# SRE Audit Skills

Claude Code Agent Team skills for parallelized AWS security and maintenance audits, tied to Jira epics and Confluence pages.

## Skills

### `/security-audit <EPIC_KEY>`
Monthly security review using AWS Inspector + Security Hub + IAM checks. Spawns one teammate per AWS account, aggregates findings into a layered report with draft Jira tickets for approval.

### `/maintenance-audit <EPIC_KEY>`
Monthly support maintenance version/patch checks. Spawns one teammate per service domain (Grafana, data stores, infrastructure), aggregates version gaps and patch compliance into a report with draft Jira tickets.

## Setup

### 1. Enable Agent Teams
Add to `~/.claude/settings.json`:
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

### 2. Install Skills
Copy the skill directories into your Claude Code skills folder:
```bash
cp -r skills/security-audit ~/.claude/skills/
cp -r skills/maintenance-audit ~/.claude/skills/
```

### 3. Configure AWS SSO Profiles
Both skills default to these profiles (edit the `Defaults` block in each SKILL.md to match your environment):
- `boomi-mashery-staging-ReadOnlyAccess`
- `boomi-mashery-saas-qa-ReadOnlyAccess`
- `boomi-mashery-production-ReadOnlyAccess`

### 4. Authenticate
```bash
aws sso login
```

## Usage

```bash
# Security audit against a Jira epic
/security-audit CAMSRE-24846

# With account overrides
/security-audit SRE-1234 --accounts 123456:my-staging,789012:my-prod

# Maintenance audit
/maintenance-audit CAMSRE-24848

# With service and account overrides
/maintenance-audit SRE-5678 --services grafana,redis --accounts 123456:my-staging
```

## Prerequisites
- Claude Code with Agent Teams enabled (experimental)
- AWS SSO authenticated with ReadOnlyAccess profiles
- AWS Inspector and Security Hub enabled (security audit)
- MCP server: `mcp-atlassian` for Jira/Confluence integration

## Design Documents
- [Design Spec](docs/specs/2026-03-26-agent-team-audit-skills-design.md)
- [Implementation Plan](docs/plans/2026-03-26-agent-team-audit-skills.md)

## Example Output
Smoke test checkpoint files from real audit runs are in `examples/checkpoints/`.
