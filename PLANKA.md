# Claude Code Skills

This directory contains custom skills for Claude Code to enhance your development workflow.

## Available Skills

### `/planka` - Planka Board Management

Manage your Planka board directly from Claude Code conversations.

#### Quick Start

Simply invoke the skill in a conversation:

```
/planka create a card for adding Stripe webhooks
/planka show me what's in the doing list
/planka move card X to test
```

Or use natural language:

```
"Create a Planka card to refactor the billing controller"
"Show me the board summary"
"Move the authentication card to done"
```

#### Common Operations

**Create Cards:**
- "Create a card for [task]"
- "Add a new card in backlog"
- "Create a card with tasks: [list of tasks]"

**Move Cards:**
- "Move [card] to [list]"
- "I'm starting work on [card]" (moves to doing)
- "Done with [card]" (moves to done)
- "Ready to test [card]" (moves to test)

**List Cards:**
- "Show me what's in [list]"
- "Give me a board summary"
- "What cards are in progress?"

**Manage Tasks:**
- "Add task [task name] to [card]"
- "Mark task [X] as complete"
- "Show tasks for [card]"

**Add Context:**
- "Add comment to [card]"
- "Update [card] description"
- "Add label to [card]"

#### Workflow

Cards flow through these lists:

```
backlog → discovery → ready_to_dev → doing → test → done
```

- **backlog**: Ideas and future work
- **discovery**: Research and planning
- **ready_to_dev**: Ready to implement
- **doing**: Currently in progress
- **test**: In code review or testing
- **done**: Completed and deployed

#### Configuration

The skill reads from `.planka.json` in your project root:

```json
{
  "boards": {
    "saas": {
      "boardId": "...",
      "lists": {
        "backlog": "...",
        "discovery": "...",
        "ready_to_dev": "...",
        "doing": "...",
        "test": "...",
        "done": "..."
      }
    }
  }
}
```

#### Setup for New Projects

1. **Configure MCP Server** in `.mcp.json`:
```json
{
  "mcpServers": {
    "planka": {
      "command": "npx",
      "args": ["@grec0/mcp-planka@latest"],
      "env": {
        "PLANKA_BASE_URL": "https://your-planka-instance.com",
        "PLANKA_AGENT_EMAIL": "your-email@domain.com",
        "PLANKA_AGENT_PASSWORD": "your-password"
      }
    }
  }
}
```

2. **Create `.planka.json`**:
   - Create a board in your Planka instance
   - Create lists: backlog, discovery, ready_to_dev, doing, test, done
   - Get board ID from URL: `https://planka.com/boards/{boardId}`
   - Get list IDs by inspecting network requests in browser DevTools
   - Create `.planka.json` with your IDs

3. **Copy Skill Files**:
```bash
mkdir -p .claude/skills
cp path/to/planka.md .claude/skills/
cp path/to/README.md .claude/skills/
```

#### Tips for Teams

- **Consistent naming**: Use verb + object format (e.g., "Add Stripe integration")
- **Use tasks**: Break complex cards into checklist items
- **Add context**: Comment when moving cards to explain what changed
- **Use labels**: Categorize with bug, feature, refactor, etc.
- **Follow workflow**: Don't skip lists - helps track progress

#### Troubleshooting

**Skill not found:**
- Ensure `.claude/skills/planka.md` exists
- Restart Claude Code or reload project

**MCP connection errors:**
- Check `.mcp.json` configuration
- Verify Planka credentials
- Ensure Planka instance is accessible

**Invalid board/list IDs:**
- Verify IDs in `.planka.json`
- Check that board exists in your Planka instance
- List IDs change if lists are deleted/recreated

## Creating New Skills

To create a new skill:

1. Create a markdown file in `.claude/skills/`
2. Name it descriptively (e.g., `deployment.md`, `testing.md`)
3. Write clear instructions for Claude Code
4. Document usage in this README
5. Test with `/skill-name` command

Skills are prompts that guide Claude Code's behavior for specific tasks. Write them as if instructing a helpful assistant.

## Contributing

Share your skills with the team:
1. Add new skill file to `.claude/skills/`
2. Document in this README
3. Commit to repository
4. Share examples in team chat
