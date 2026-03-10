---
name: linear
description: Use when managing Linear issues - creating, listing, updating, closing, or syncing issues. Trigger on any mention of Linear, issue tracking, or task management with Linear.
---

# Linear API Skill

Manage Linear issues via GraphQL API using `curl`. No SDK, no MCP, zero dependencies.

## Security — NEVER Expose the API Key

**CRITICAL:** The API key must NEVER appear in Claude's context window.

- NEVER use `Read`, `cat`, `echo`, or `print` on the key file or env var
- NEVER include the literal key value in any tool call, output, or variable assignment
- ALL API calls MUST use `$LINEAR_API_KEY` — the shell resolves it, not Claude
- If the env var is not set, tell the user to add `export LINEAR_API_KEY="lin_api_..."` to their shell profile

## API Basics

- **Endpoint:** `POST https://api.linear.app/graphql`
- **Auth:** `Authorization: $LINEAR_API_KEY` (no `Bearer` prefix for personal keys)
- **Content-Type:** `application/json`

## Commands

### `/linear` — Quick status

Show recent issues assigned to the viewer.

### `/linear add <title>` — Create issue

Create with minimal friction. Optionally include description, priority, labels.

### `/linear list [filters]` — List issues

Filter by team, status, priority, label, assignee.

### `/linear update <ID> [fields]` — Update issue

Change state, priority, assignee, title, description, labels.

### `/linear close <ID>` — Close issue

Mark as the team's first "completed" workflow state.

### `/linear bootstrap` — First-time setup

Fetch teams, workflow states, labels, projects. Cache to `~/.linear-skill-config.json`.

## Config & Bootstrapping

On first use (or when config is missing), run bootstrap automatically:

```bash
# 1. Verify API key works
QUERY='{"query": "{ viewer { id name } }"}'
curl -s -X POST -H "Content-Type: application/json" -H "Authorization: $LINEAR_API_KEY" --data "$QUERY" https://api.linear.app/graphql

# 2. Fetch teams
QUERY='{"query": "{ teams { nodes { id name key } } }"}'

# 3. Fetch workflow states (per-team!)
QUERY='{"query": "{ workflowStates { nodes { id name type team { key } } } }"}'

# 4. Fetch labels
QUERY='{"query": "{ issueLabels { nodes { id name } } }"}'

# 5. Fetch projects
QUERY='{"query": "{ projects { nodes { id name state } } }"}'
```

Save all results to `~/.linear-skill-config.json`. Structure:

```json
{
  "defaultTeamKey": "ENG",
  "teams": [...],
  "workflowStates": [...],
  "labels": [...],
  "projects": [...]
}
```

Read the config file at the start of each operation to resolve IDs. If the file is missing, run bootstrap first.

## Query Patterns

**IMPORTANT:** Always use `cat <<'GRAPHQL'` with single-quoted delimiter to prevent shell variable expansion inside the query body. Use `$LINEAR_API_KEY` only in the header (shell expands it there).

### Create Issue

```bash
QUERY=$(cat <<'GRAPHQL'
{
  "query": "mutation($input: IssueCreateInput!) { issueCreate(input: $input) { success issue { id identifier title url } } }",
  "variables": {
    "input": {
      "title": "TITLE_HERE",
      "description": "DESCRIPTION_HERE",
      "teamId": "TEAM_UUID_HERE",
      "priority": 3
    }
  }
}
GRAPHQL
)

curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: $LINEAR_API_KEY" \
  --data "$QUERY" \
  https://api.linear.app/graphql
```

**Create fields:** `title` (required), `teamId` (required), `description` (markdown), `stateId`, `assigneeId`, `priority` (0=none, 1=urgent, 2=high, 3=medium, 4=low), `labelIds` (array), `projectId`, `estimate`, `dueDate`

### List Issues (with filters)

```bash
QUERY=$(cat <<'GRAPHQL'
{
  "query": "query($filter: IssueFilter) { issues(filter: $filter, first: 50) { nodes { id identifier title state { name } priority assignee { name } labels { nodes { name } } url } pageInfo { hasNextPage endCursor } } }",
  "variables": {
    "filter": { "team": { "key": { "eq": "ENG" } } }
  }
}
GRAPHQL
)
```

**Filter examples:**
- By team: `{ "team": { "key": { "eq": "ENG" } } }`
- By status type: `{ "state": { "type": { "eq": "started" } } }`
- By status name: `{ "state": { "name": { "eq": "In Progress" } } }`
- By priority (urgent+high): `{ "priority": { "lte": 2 } }`
- By label: `{ "labels": { "name": { "eq": "bug" } } }`
- Combined (AND): `{ "team": { "key": { "eq": "ENG" } }, "state": { "type": { "eq": "started" } } }`
- OR logic: `{ "or": [{ "state": { "name": { "eq": "Todo" } } }, { "state": { "name": { "eq": "In Progress" } } }] }`

### Update Issue

```bash
QUERY=$(cat <<'GRAPHQL'
{
  "query": "mutation($id: String!, $input: IssueUpdateInput!) { issueUpdate(id: $id, input: $input) { success issue { id identifier title state { name } } } }",
  "variables": {
    "id": "ENG-42",
    "input": {
      "stateId": "STATE_UUID_HERE"
    }
  }
}
GRAPHQL
)
```

Accepts UUID or human-readable identifier (e.g., `ENG-42`). Updatable fields: `stateId`, `priority`, `assigneeId`, `title`, `description`, `labelIds`, `projectId`, `estimate`, `dueDate`.

### My Issues (viewer)

```bash
QUERY='{"query": "{ viewer { assignedIssues(first: 20, orderBy: updatedAt) { nodes { identifier title state { name } priority url } } } }"}'
```

## Pagination

Relay-style cursor pagination. Default page size 50, max 250.

```bash
# Page 2+: add "after" parameter
"query": "query { issues(first: 50, after: \"CURSOR_HERE\") { nodes { ... } pageInfo { hasNextPage endCursor } } }"
```

## Gotchas

1. **No `Bearer` prefix** for personal API keys (OAuth tokens DO use Bearer)
2. **Workflow states are per-team** — "In Progress" has different UUIDs per team
3. **No `stateId` on create** defaults to first Backlog state (or Triage if enabled)
4. **Rate limit = HTTP 400**, not 429 — check `extensions.code == "RATELIMITED"` in response body
5. **Leaky bucket** rate limiting — 5,000 req/hr, tokens refill constantly
6. State `type` values: `triage`, `backlog`, `unstarted`, `started`, `completed`, `cancelled`

## Workflow: Closing an Issue

1. Read `~/.linear-skill-config.json` for the team's workflow states
2. Find the first state with `type: "completed"` for that team
3. Update the issue's `stateId` to that completed state UUID
