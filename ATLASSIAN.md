# Atlassian MCP Server Documentation

The Atlassian MCP (Model Context Protocol) server provides seamless integration between Claude Code and Atlassian products (Jira and Confluence), enabling you to manage tickets, read project information, access wiki pages, and create documentation directly from your development environment.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage with Claude Code](#usage-with-claude-code)
- [Jira Operations](#jira-operations)
  - [Reading Tickets](#reading-tickets)
  - [Creating Tickets](#creating-tickets)
  - [Searching Tickets](#searching-tickets)
  - [Updating Tickets](#updating-tickets)
- [Confluence Operations](#confluence-operations)
  - [Reading Wiki Pages](#reading-wiki-pages)
  - [Creating Pages](#creating-pages)
  - [Searching Content](#searching-content)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

The Atlassian MCP server connects to your Atlassian Cloud instance using Server-Sent Events (SSE) architecture. It provides real-time access to:

- **Jira**: Project management, issue tracking, sprint planning
- **Confluence**: Knowledge base, documentation, team collaboration

This integration allows Claude Code to interact with your Atlassian workspace as if it were a native development tool.

---

## Prerequisites

Before installing the Atlassian MCP server, ensure you have:

1. **Atlassian Cloud Account**: An active Atlassian account with access to Jira and/or Confluence
2. **API Token**: Generated from your Atlassian account settings
3. **Site Information**: Your Atlassian site URL and Confluence URL
4. **Permissions**: Appropriate access rights to read/write projects, issues, and pages
5. **Claude Code**: Installed and configured on your system

---

## Installation

The Atlassian MCP server is hosted by Atlassian and requires no local installation. You only need to configure the connection.

### Step 1: Generate Atlassian API Token

1. Log in to your Atlassian account at [https://id.atlassian.com](https://id.atlassian.com)
2. Navigate to **Account Settings** → **Security** → **API tokens**
3. Click **Create API token**
4. Provide a descriptive label (e.g., "Claude Code MCP")
5. Copy the generated token (you won't be able to see it again)

### Step 2: Identify Your Site URLs

Your Atlassian URLs typically follow these patterns:

- **Jira URL**: `https://your-domain.atlassian.net`
- **Confluence URL**: `https://your-domain.atlassian.net/wiki`

Replace `your-domain` with your actual Atlassian subdomain.

---

## Configuration

### Step 1: Configure MCP Server

The `.mcp.json` file in your project root should already contain the Atlassian configuration:

```json
{
  "mcpServers": {
    "atlassian": {
      "type": "sse",
      "url": "https://mcp.atlassian.com/v1/sse"
    }
  }
}
```

This configuration uses Atlassian's official SSE endpoint and requires no modification.

### Step 2: Set Environment Variables

Create a `.env` file in your project root (or copy from `.env.dist`):

```bash
# Atlassian Configuration
ATLASSIAN_SITE_URL=https://your-domain.atlassian.net
ATLASSIAN_CONFLUENCE_URL=https://your-domain.atlassian.net/wiki
ATLASSIAN_USERNAME=your-email@example.com
ATLASSIAN_API_TOKEN=your-api-token-here
```

Replace the placeholder values:

- `your-domain`: Your Atlassian subdomain
- `your-email@example.com`: Your Atlassian account email
- `your-api-token-here`: The API token generated in Step 1

### Step 3: Verify Configuration

Ensure your `.env` file is properly ignored by git (check `.gitignore`):

```gitignore
.env
```

**Security Note**: Never commit your `.env` file containing sensitive credentials to version control.

---

## Usage with Claude Code

Once configured, Claude Code automatically connects to the Atlassian MCP server when you start a conversation. You can interact with Atlassian services using natural language.

### Basic Interaction Pattern

Simply ask Claude Code to perform Atlassian operations:

```
"Show me the open tickets in project XYZ"
"Create a bug ticket for the login issue"
"Read the API documentation page from Confluence"
"Create a new page documenting the deployment process"
```

Claude Code will use the appropriate MCP tools to fulfill your requests.

---

## Jira Operations

### Reading Tickets

#### View a Specific Ticket

**Example Request**:
```
"Show me details of ticket PROJ-123"
```

**What Claude Does**:
- Fetches ticket details including status, assignee, description, comments
- Displays formatted information

**Example Response**:
```
Ticket: PROJ-123
Title: Fix login authentication bug
Status: In Progress
Assignee: John Doe
Priority: High
Description: Users are unable to log in using OAuth2...
Comments: 3 comments
- Alice: "I've reproduced this on staging..."
```

#### List Tickets by Project

**Example Request**:
```
"List all open tickets in the BACKEND project"
```

**Expected Output**:
- Summary of open tickets
- Key, title, status, and assignee for each

#### View Tickets by Filter

**Example Request**:
```
"Show me all high-priority bugs assigned to me"
```

### Creating Tickets

#### Create a Bug Report

**Example Request**:
```
"Create a bug ticket in project BACKEND:
Title: Application crashes on startup
Description: The application fails to start when database connection is unavailable
Priority: High
Assignee: john.doe@example.com"
```

**What Claude Does**:
- Creates a new Jira issue with the specified details
- Returns the ticket key (e.g., BACKEND-456)

#### Create a Story or Task

**Example Request**:
```
"Create a story in FRONTEND project:
Title: Implement user profile page
Description: Users should be able to view and edit their profile information
Story Points: 5"
```

### Searching Tickets

#### Search by JQL (Jira Query Language)

**Example Request**:
```
"Search Jira for: project = BACKEND AND status = 'In Progress' AND assignee = currentUser()"
```

**Advanced Search**:
```
"Find all tickets updated in the last 7 days with label 'urgent'"
```

### Updating Tickets

#### Change Ticket Status

**Example Request**:
```
"Move ticket PROJ-123 to 'Done'"
```

#### Add Comments

**Example Request**:
```
"Add a comment to PROJ-123: 'Fixed in commit abc123, deployed to staging'"
```

#### Update Fields

**Example Request**:
```
"Update PROJ-123: change priority to Critical and assign to jane.doe@example.com"
```

---

## Confluence Operations

### Reading Wiki Pages

#### View a Specific Page

**Example Request**:
```
"Show me the 'API Documentation' page from Confluence"
```

**What Claude Does**:
- Searches for the page by title
- Retrieves and displays the page content
- Includes page metadata (author, last updated)

**Example Output**:
```
Page: API Documentation
Space: Development
Last Updated: 2026-01-20 by Alice Smith

Content:
# API Documentation
## Authentication
Our API uses JWT tokens...
```

#### View Page by ID

**Example Request**:
```
"Read Confluence page ID 123456"
```

#### Search Pages by Space

**Example Request**:
```
"List all pages in the 'Engineering' space"
```

### Creating Pages

#### Create a New Documentation Page

**Example Request**:
```
"Create a Confluence page in the 'Development' space:
Title: Database Migration Guide
Content:
# Database Migration Guide
## Overview
This guide explains how to run database migrations...
## Prerequisites
- Docker installed
- Access to staging environment
## Steps
1. Run migration script
2. Verify changes
3. Deploy to production"
```

**What Claude Does**:
- Creates a new page in the specified space
- Formats content using Confluence markup
- Returns the page URL

#### Create a Page with Advanced Formatting

**Example Request**:
```
"Create a Confluence page:
Title: Sprint Retrospective - Week 12
Space: Team
Content:
## What Went Well
- Deployed feature X successfully
- Improved test coverage

## What Needs Improvement
- Communication during standups
- Documentation updates

## Action Items
- [ ] Schedule architecture review
- [ ] Update deployment guide"
```

### Searching Content

#### Search Across All Spaces

**Example Request**:
```
"Search Confluence for pages about 'deployment process'"
```

#### Search Within a Space

**Example Request**:
```
"Find pages in the 'Engineering' space that mention 'API authentication'"
```

### Updating Pages

#### Update Existing Page

**Example Request**:
```
"Update the 'Deployment Guide' page in Confluence:
Add a new section about rollback procedures"
```

---

## Best Practices

### 1. Naming Conventions

- Use clear, descriptive ticket titles
- Include project keys when referencing tickets
- Use consistent page naming in Confluence

### 2. Security

- Never share your API token in code or documentation
- Rotate API tokens regularly
- Use environment-specific tokens (dev, staging, production)
- Review permissions periodically

### 3. Organization

- Organize Confluence pages into logical spaces
- Use labels and tags for better searchability
- Link related Jira tickets to Confluence documentation

### 4. Workflow Integration

- Create Jira tickets directly from Claude Code when bugs are discovered
- Document solutions in Confluence immediately after resolving issues
- Use Claude to generate ticket descriptions from error logs or code analysis

### 5. Efficient Searching

- Use JQL for complex Jira searches
- Leverage Confluence's full-text search for documentation
- Save frequently used searches as filters

---

## Troubleshooting

### Connection Issues

**Problem**: "Failed to connect to Atlassian MCP server"

**Solutions**:
- Verify your `.env` file contains correct credentials
- Check that your API token is still valid
- Ensure your Atlassian site URLs are correct (no trailing slashes)
- Confirm network connectivity to `mcp.atlassian.com`

### Authentication Errors

**Problem**: "Authentication failed" or "Unauthorized"

**Solutions**:
- Regenerate your API token
- Verify your email address is correct
- Check that your account has necessary permissions
- Ensure no spaces or extra characters in credentials

### Permission Denied

**Problem**: "You don't have permission to perform this action"

**Solutions**:
- Contact your Atlassian administrator for appropriate permissions
- Verify you have access to the specific project or space
- Check if your account is part of the relevant user groups

### Ticket/Page Not Found

**Problem**: "Could not find ticket PROJ-123" or "Page does not exist"

**Solutions**:
- Verify the ticket key or page title is correct
- Check if the ticket/page has been deleted or archived
- Ensure you have permission to view the resource
- Try searching instead of direct access

### Content Formatting Issues

**Problem**: Page content appears malformed or incorrectly formatted

**Solutions**:
- Use Confluence-compatible markdown syntax
- Verify HTML tags are properly closed
- Check for special characters that need escaping
- Test formatting in Confluence web interface first

### Rate Limiting

**Problem**: "Too many requests" error

**Solutions**:
- Reduce frequency of API calls
- Batch similar operations together
- Wait a few minutes before retrying
- Contact Atlassian support if limits are too restrictive

---

## Advanced Examples

### Automated Ticket Creation from Code Analysis

**Example Request**:
```
"Analyze this error log and create a Jira ticket:
[Error log content...]
Project: BACKEND
Priority: Based on severity"
```

### Documentation Generation

**Example Request**:
```
"Generate Confluence documentation for this API endpoint:
[Code snippet...]
Space: Engineering
Include usage examples and response formats"
```

### Sprint Planning

**Example Request**:
```
"Show me all tickets in the current sprint for project MOBILE
Group them by status and assignee"
```

### Knowledge Base Search

**Example Request**:
```
"Search Confluence for deployment procedures related to Kubernetes
Summarize the key steps"
```

---

## Additional Resources

- [Atlassian API Documentation](https://developer.atlassian.com/cloud/)
- [Jira REST API Reference](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)
- [Confluence REST API Reference](https://developer.atlassian.com/cloud/confluence/rest/v2/)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Claude Code Documentation](https://claude.ai/docs)

---

## Support

For issues related to:
- **MCP Server**: Check the [Atlassian MCP Server repository](https://github.com/modelcontextprotocol/servers/tree/main/src/atlassian)
- **Atlassian Products**: Contact [Atlassian Support](https://support.atlassian.com/)
- **Claude Code**: Visit [Anthropic Support](https://support.anthropic.com/)

---

**Last Updated**: January 2026
**Version**: 1.0