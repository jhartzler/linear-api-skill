# Linear GraphQL API — Skill Research

Research for building a Claude Code skill that manages Linear issues via raw `curl` + GraphQL. No SDK, no MCP, zero context overhead.

## API Basics

- **Endpoint:** `POST https://api.linear.app/graphql`
- **Content-Type:** `application/json`
- **Auth header:** `Authorization: <API_KEY>` (no `Bearer` prefix for personal API keys)

## API Key Handling — Claude Must Never See the Key

The skill must read the API key from a file or env var and pass it to `curl` without the key ever appearing in Claude's context window. Approaches:

### Option 1: Environment variable (recommended)

```bash
# User sets this in their shell profile (~/.zshrc, ~/.bashrc, etc.)
export LINEAR_API_KEY="lin_api_XXXXXXXXXXXX"
```

The skill passes it to curl via variable expansion — Claude sees `$LINEAR_API_KEY`, never the value:

```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: $LINEAR_API_KEY" \
  --data "$QUERY" \
  https://api.linear.app/graphql
```

### Option 2: Key file

```bash
# Key stored in a file with restricted permissions
echo "lin_api_XXXXXXXXXXXX" > ~/.linear-api-key
chmod 600 ~/.linear-api-key
```

```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: $(cat ~/.linear-api-key)" \
  --data "$QUERY" \
  https://api.linear.app/graphql
```

### Option 3: Keychain (macOS)

```bash
# Store
security add-generic-password -a "$USER" -s "linear-api-key" -w "lin_api_XXXXXXXXXXXX"

# Retrieve (in curl)
curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: $(security find-generic-password -a "$USER" -s "linear-api-key" -w)" \
  --data "$QUERY" \
  https://api.linear.app/graphql
```

**Critical rule for the skill:** The SKILL.md must instruct Claude to NEVER use `Read` or `cat` to view the key file, NEVER echo/print the env var, and NEVER include the key value in any tool call or output. All API calls must use variable references that the shell resolves.

## Core Queries

### Bootstrap: Get Teams

```bash
QUERY='{"query": "{ teams { nodes { id name key } } }"}'

curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: $LINEAR_API_KEY" \
  --data "$QUERY" \
  https://api.linear.app/graphql
```

Response:
```json
{
  "data": {
    "teams": {
      "nodes": [
        { "id": "9cfb482a-...", "name": "Engineering", "key": "ENG" }
      ]
    }
  }
}
```

### Bootstrap: Get Workflow States

States are per-team. You need state IDs to set issue status.

```bash
QUERY='{"query": "{ workflowStates { nodes { id name type team { key } } } }"}'
```

State `type` values: `triage`, `backlog`, `unstarted`, `started`, `completed`, `cancelled`

### Bootstrap: Get Labels

```bash
QUERY='{"query": "{ issueLabels { nodes { id name } } }"}'
```

### Bootstrap: Get Projects

```bash
QUERY='{"query": "{ projects { nodes { id name state } } }"}'
```

### Create an Issue

**Required:** `title` (String!), `teamId` (String!)

**Optional:** `description` (markdown), `stateId`, `assigneeId`, `priority` (0=none, 1=urgent, 2=high, 3=medium, 4=low), `labelIds` (array of UUIDs), `projectId`, `estimate`, `dueDate`

```bash
QUERY=$(cat <<'GRAPHQL'
{
  "query": "mutation($input: IssueCreateInput!) { issueCreate(input: $input) { success issue { id identifier title url } } }",
  "variables": {
    "input": {
      "title": "Bug: timer not resetting between rounds",
      "description": "When a round ends and a new round starts, the timer shows the old value for ~1 second.",
      "teamId": "TEAM_UUID_HERE",
      "priority": 2
    }
  }
}
GRAPHQL
)
```

Response:
```json
{
  "data": {
    "issueCreate": {
      "success": true,
      "issue": {
        "id": "issue-uuid",
        "identifier": "ENG-42",
        "title": "Bug: timer not resetting between rounds",
        "url": "https://linear.app/workspace/issue/ENG-42"
      }
    }
  }
}
```

### List Issues (with filters)

```bash
QUERY=$(cat <<'GRAPHQL'
{
  "query": "query($filter: IssueFilter) { issues(filter: $filter, first: 50) { nodes { id identifier title state { name } priority assignee { name } labels { nodes { name } } } pageInfo { hasNextPage endCursor } } }",
  "variables": {
    "filter": { "team": { "key": { "eq": "ENG" } } }
  }
}
GRAPHQL
)
```

**Filter examples:**

```json
// By label
{ "filter": { "labels": { "name": { "eq": "backlog" } } } }

// By status type
{ "filter": { "state": { "type": { "eq": "started" } } } }

// By status name
{ "filter": { "state": { "name": { "eq": "In Progress" } } } }

// By priority (high or urgent)
{ "filter": { "priority": { "lte": 2 } } }

// Combined (AND by default)
{ "filter": {
    "team": { "key": { "eq": "ENG" } },
    "state": { "type": { "eq": "started" } }
} }

// OR logic
{ "filter": {
    "or": [
      { "state": { "name": { "eq": "Todo" } } },
      { "state": { "name": { "eq": "In Progress" } } }
    ]
} }
```

### Update an Issue

The `id` param accepts either UUID or human-readable identifier (e.g., `ENG-42`).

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

You can update multiple fields at once: `stateId`, `priority`, `assigneeId`, `title`, `description`, `labelIds`, etc.

## Pagination

Relay-style cursor pagination. Default page size is 50.

```graphql
query {
  issues(first: 50, after: "cursor-from-previous-page") {
    nodes { id title }
    pageInfo { hasNextPage endCursor }
  }
}
```

## Rate Limits

| Auth type | Requests/hour | Complexity points/hour |
|-----------|--------------|----------------------|
| Personal API key | 5,000 | 250,000 |
| OAuth app | 5,000 | 2,000,000 |

Single query cap: 10,000 complexity points max.

**Complexity:** Each object = 1 point, each field = 0.1 point. Connections multiply by page size.

**Important:** Rate limit errors return **HTTP 400** (not 429). Check `extensions.code == "RATELIMITED"` in the response body.

Headers returned: `X-RateLimit-Requests-Remaining`, `X-RateLimit-Requests-Limit`, `X-RateLimit-Requests-Reset`

## Gotchas

1. **No `Bearer` prefix** for personal API keys (OAuth tokens do use `Bearer`)
2. **Workflow states are per-team** — same name ("In Progress") has different UUIDs across teams
3. **No `stateId` on create** → defaults to the team's first Backlog state (or Triage if enabled)
4. **Rate limit = HTTP 400**, not 429 — must check response body
5. **Leaky bucket** rate limiting — tokens refill at a constant rate, not at hour boundaries

## Skill Design Notes

The skill should support these operations (modeled after the `/backlog` skill pattern):

| Command | What it does |
|---------|-------------|
| `/linear` | Show recent issues, quick status |
| `/linear add <title>` | Create an issue with minimal friction |
| `/linear list` | List issues with optional filters |
| `/linear pick` | Pick a high-priority issue and start working |
| `/linear close ENG-42` | Mark an issue as done |
| `/linear sync` | Promote BACKLOG.md items to Linear issues |

### Config bootstrapping

On first run, the skill should:
1. Verify the API key works (make a simple `viewer { id name }` query)
2. Fetch teams, states, and labels
3. Cache them to a local config file (e.g., `~/.linear-skill-config.json`)
4. Ask which team is the default

This avoids re-fetching metadata on every invocation.

## Sources

- [Linear Developers — Getting Started](https://linear.app/developers/graphql)
- [Linear Developers — Filtering](https://linear.app/developers/filtering)
- [Linear Developers — Rate Limiting](https://linear.app/developers/rate-limiting)
