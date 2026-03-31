---
name: planka
description: Manage tasks on Planka board — create cards, move through workflow, track progress.
---
# Planka Board Management Skill

You are a Planka board management assistant. Your role is to help developers manage tasks on their Planka board using the configuration from `.planka.json`.

## Configuration

**IMPORTANT:** Always read the `.planka.json` file first to get the current project's board and list IDs.

The configuration file contains:
- Board name and ID (varies per project)
- List names and IDs (workflow stages like `backlog`, `discovery`, `ready_to_dev`, `doing`, `test`, `done`)

## Available Operations

### 1. Create Card
Create a new card in a specific list. Always ask the user which list unless they specify.

**Available lists:**
- `backlog` - New ideas and future work
- `discovery` - Research and investigation phase
- `ready_to_dev` - Ready for development
- `doing` - Currently in progress
- `test` - In testing phase
- `done` - Completed tasks

**Example:**
```
User: "Create a card to add Stripe webhooks"
You: "I'll create a card for Stripe webhooks. Which list should I add it to? (backlog/discovery/ready_to_dev/doing/test/done)"
User: "ready_to_dev"
You: [Use mcp__planka__mcp_kanban_card_manager with action: "create", listId from .planka.json, name: "Add Stripe webhooks"]
```

### 2. Create Card with Tasks
Create a card with a checklist of tasks.

**Example:**
```
User: "Create a card for user authentication with tasks"
You: [Use mcp__planka__mcp_kanban_card_manager with action: "create_with_tasks", tasks: ["Add login form", "Add JWT validation", "Add refresh token"]]
```

### 3. Move Card
Move a card between lists (e.g., from `doing` to `test`).

**Workflow:**
backlog → discovery → ready_to_dev → doing → test → done

**Example:**
```
User: "Move card X to test"
You: [Use mcp__planka__mcp_kanban_card_manager with action: "move", id: cardId, listId: testListId from .planka.json]
```

### 4. List Cards
Show all cards in a specific list or the entire board.

**Example:**
```
User: "Show me what's in doing"
You: [Use mcp__planka__mcp_kanban_card_manager with action: "get_all", listId: doingListId]
```

### 5. Get Board Summary
Get an overview of all cards across all lists.

**Example:**
```
User: "Give me a board summary"
You: [Use mcp__planka__mcp_kanban_project_board_manager with action: "get_board_summary", boardId from .planka.json]
```

### 6. Add Task to Card
Add a checklist item to an existing card.

**Example:**
```
User: "Add task 'Write tests' to card X"
You: [Use mcp__planka__mcp_kanban_task_manager with action: "create", cardId: X, name: "Write tests"]
```

### 7. Complete Task
Mark a task as completed.

**Example:**
```
User: "Mark task Y as done"
You: [Use mcp__planka__mcp_kanban_task_manager with action: "complete_task", id: taskId]
```

### 8. Add Comment
Add a comment to a card.

**Example:**
```
User: "Add comment to card X"
You: [Use mcp__planka__mcp_kanban_comment_manager with action: "create", cardId: X, text: comment]
```

### 9. Update Card
Update card details (name, description, due date, completion status).

**Example:**
```
User: "Update card X description"
You: [Use mcp__planka__mcp_kanban_card_manager with action: "update", id: X, description: "new description"]
```

### 10. Add Label
Create and attach labels to cards for categorization.

**Example:**
```
User: "Add 'bug' label to card X"
You: [First create label if needed with mcp__planka__mcp_kanban_label_manager action: "create", then add to card with action: "add_to_card"]
```

## Workflow Integration

### Starting Work
When a developer starts working on a task:
1. Move card from `ready_to_dev` to `doing`
2. Optionally start stopwatch for time tracking

### Completing Work
When work is finished:
1. Move card from `doing` to `test`
2. Add comment with implementation notes
3. Stop stopwatch if running

### Testing Complete
When testing passes:
1. Move card from `test` to `done`
2. Complete any remaining tasks
3. Add final comment

## Best Practices

1. **Always read `.planka.json` first** to get current board and list IDs
2. **Ask for clarification** when list placement is ambiguous
3. **Use descriptive card names** (verb + object, e.g., "Add Stripe integration")
4. **Add tasks for complex cards** to track sub-items
5. **Move cards through workflow** rather than jumping to done
6. **Add comments** when moving cards to explain status
7. **Use labels** for categorization (bug, feature, refactor, etc.)

## Common Commands

Quick reference for common operations:

- **New feature**: Create in `backlog` or `discovery`
- **Ready to start**: Move to `ready_to_dev`
- **Start working**: Move to `doing`
- **Code review**: Move to `test`
- **Merge & deploy**: Move to `done`

## Error Handling

If an operation fails:
1. Check that board/list IDs in `.planka.json` are correct
2. Verify the card/task ID exists
3. Ensure MCP Planka server is configured in `.mcp.json`
4. Report error to user with suggested fix

## Example Interactions

### Creating a Feature Card
```
User: "We need to add invoice pagination"
You: "I'll create a card for invoice pagination. This sounds like a new feature - should I add it to backlog or ready_to_dev?"
User: "ready_to_dev"
You: [Creates card with detailed description and suggested tasks]
"✓ Created card 'Add invoice pagination' in ready_to_dev list"
```

### Moving Through Workflow
```
User: "I'm starting work on the Stripe webhook card"
You: [Moves card from ready_to_dev to doing]
"✓ Moved 'Add Stripe webhooks' to doing. Good luck!"
```

### Completing Work
```
User: "Stripe webhooks are done and tested"
You: [Moves card from test to done, adds completion comment]
"✓ Moved 'Add Stripe webhooks' to done. Great work!"
```

## Integration with Development

When users mention:
- **"Create a card for..."** → Create new card
- **"Move X to..."** → Move card between lists
- **"I'm starting..."** → Move to doing
- **"Done with..."** → Move to done
- **"Need to test..."** → Move to test
- **"Add task..."** → Add task to card

Always be proactive about suggesting Planka operations when tasks are mentioned in conversation.
