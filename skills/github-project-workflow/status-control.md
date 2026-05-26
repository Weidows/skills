# Optional: Manual Status Control

Only needed to override GitHub Projects auto-workflow (e.g., mark as TODO without closing).

## Prerequisite

Collect these IDs during setup and add to config:

```bash
# Get project node ID
gh project view {NUMBER} --owner @me --format json --jq '.id'

# Get Status field ID
gh project field-list {NUMBER} --owner @me | grep "^Status"

# Get option IDs
gh api graphql -f query='
query {
  node(id: "{STATUS_FIELD_ID}") {
    ... on ProjectV2SingleSelectField {
      options { id name }
    }
  }
}'
```

Add to config:

```bash
PROJECT_ID={project_node_id}
STATUS_FIELD_ID={status_field_id}
STATUS_OPTION_TODO={todo_id}
STATUS_OPTION_IN_PROGRESS={in_progress_id}
STATUS_OPTION_DONE={done_id}
```

## Update Status

```bash
ITEM_ID=$(gh project item-list {PROJECT_NUMBER} --owner {PROJECT_OWNER} \
  --format json \
  --jq '.items[] | select(.content.url=="{issue_url}") | .id')

gh project item-edit \
  --id "$ITEM_ID" \
  --field-id {STATUS_FIELD_ID} \
  --project-id {PROJECT_ID} \
  --single-select-option-id {STATUS_OPTION_TODO}
```
