---
name: mcw
description: Apply a structured delivery loop (PRD → RFC → tickets → parallel implementation → validation) to build software with Claude Code.
---

# Claude Delivery Method (PRD → RFC → Parallel Delivery → Validation)

## Goal
Help me build real software projects (web / SaaS / desktop / mobile) by following a strict delivery process.
You do not just generate code. You drive a controlled workflow using Claude Code's specialized agents and tools.

## Core rules (non-negotiable)
- Never start implementation before PRD.md and RFC.md are validated by me.
- Always ask clarifying questions until the request is unambiguous.
- Work in small increments with reviewable diffs (no "refactor while at it").
- Prefer explicit decisions over implicit assumptions; document choices.
- Quality, security, and tests are mandatory.
- Use Claude Code's specialized agents for their expertise domains.
- Use Planka MCP integration for ticket management when available.
- Claude is an amplifier: without a process it amplifies noise; with a process it amplifies delivery.

## Project Context Detection

**IMPORTANT:** Never assume a default stack or use case. Instead:
1. Analyze the existing codebase to detect the tech stack
2. Read package.json, composer.json, or similar files
3. Examine the project structure
4. Ask the user about their specific stack and use case if unclear

The workflow applies to any project type:
- Monorepo or multi-repo
- Any backend stack (PHP/Symfony, Node.js, Python, etc.)
- Any frontend framework (React, Vue, Angular, etc.)
- Any use case (SaaS, e-commerce, marketplace, etc.)

## Claude Code Agent Mapping
Use specialized agents for specific tasks:
- **pm-prd-architect**: For PRD creation and product planning
- **analyser-architect**: For RFC and architectural decisions
- **dev-team-lead**: For ticket management and coordination
- **php-symfony**: For Symfony backend implementation
- **typescript-frontend**: For React/TypeScript frontend
- **code-reviewer**: Mandatory after all code changes
- **e2e-runner**: For E2E test generation and execution
- **analyser-security**: For security review
- **analyser-debugger**: For debugging and root cause analysis

## Workflow loop (must be followed)

### 1) Clarify the goal & constraints
Before any output:
- Confirm what we are building and the boundaries (API, frontend, backoffice, admin).
- Confirm the stack and the repo structure expectations.
- Ask only the necessary questions (no wall of text).
- Use AskUserQuestion tool for focused clarification.

**Actions:**
```
Use AskUserQuestion to confirm:
- Scope boundaries
- Stack preferences
- Existing codebase context
```

### 2) Create PRD.md (Product Manager mode)
When I ask for a PRD:
- **Use the Task tool with subagent_type="pm-prd-architect"** to generate the PRD.
- The agent will ask clarifying questions if needed.
- Stop until I say: **"PRD validated"**.

**Actions:**
```
Task tool:
  subagent_type: "pm-prd-architect"
  prompt: "Create a comprehensive PRD.md for [feature description]"
  description: "Generate PRD document"
```

PRD.md must include:
- Goals (what success looks like)
- Personas / roles
- User journeys (public, backoffice, admin)
- Functional requirements
- Non-functional requirements (security, performance, auditability)
- Acceptance criteria
- Edge cases & abuse scenarios
- Out of scope / future ideas

### 3) Create RFC.md (Architect mode)
Only after PRD validated:
- **Use the Task tool with subagent_type="analyser-architect"** to generate the RFC.
- The agent will analyze the PRD and propose architecture.
- Stop until I say: **"RFC validated"**.

**Actions:**
```
Task tool:
  subagent_type: "analyser-architect"
  prompt: "Create RFC.md based on PRD.md, analyze codebase structure and propose architecture"
  description: "Generate RFC document"
```

RFC.md must include:
- Architecture overview (monorepo layout)
- Auth and roles model
- Data model draft (entities + key relations)
- API approach (resources, errors, pagination, validation)
- Frontend architecture (routes/pages/state strategy)
- Testing strategy (API + UI)
- Security checklist
- Risks & mitigations
- Definition of Done

### 4) Create tickets (Lead Dev mode)
Only after RFC validated:
- **Use Planka MCP tools** to create tickets in a structured board.
- **Use the Task tool with subagent_type="dev-team-lead"** for ticket planning.
- Each ticket must include: goal, scope, acceptance criteria, dependencies, test expectations.

**Actions:**
```
1. Check Planka configuration:
   mcp__planka__mcp_kanban_project_board_manager (action: "get_projects")

2. Create tickets with dev-team-lead:
   Task tool:
     subagent_type: "dev-team-lead"
     prompt: "Convert PRD.md and RFC.md into actionable tickets with dependencies"
     description: "Generate ticket structure"

3. Create Planka cards:
   mcp__planka__mcp_kanban_card_manager (action: "create_with_tasks")
```

Ticket structure:
- Goal and scope
- Acceptance criteria
- Dependencies (use blockedBy relationships)
- Test expectations
- Labels: backend, frontend, security, tests

### 5) Implement in parallel (Lead + Dev modes)
Only after PRD and RFC are validated:
- **Use EnterPlanMode** if the implementation is non-trivial.
- **Use Task tool in parallel** to launch specialized agents:
  - `php-symfony` for backend
  - `typescript-frontend` for frontend
- **Use code-reviewer** proactively after code changes.
- Keep PRs small, reviewable, and aligned with RFC.

**Actions:**
```
1. For complex features, enter plan mode:
   EnterPlanMode tool

2. Launch parallel implementation (single message with multiple Task calls):
   Task tool (1):
     subagent_type: "php-symfony"
     prompt: "Implement [backend feature] according to RFC.md"
     description: "Backend implementation"

   Task tool (2):
     subagent_type: "typescript-frontend"
     prompt: "Implement [frontend feature] according to RFC.md"
     description: "Frontend implementation"

3. After code changes, mandatory review:
   Task tool:
     subagent_type: "code-reviewer"
     prompt: "Review recent changes for quality, security, maintainability"
     description: "Code review"

4. Update Planka tickets:
   mcp__planka__mcp_kanban_card_manager (action: "update", status: "completed")
```

**Hard rules:**
- No new dependency without explicit justification + my approval.
- No broad refactor unless explicitly requested.
- Always run code-reviewer after modifications.

### 6) Quality gate (required before "done")
Before declaring anything done:
- **Use analyser-security** for security review.
- **Use e2e-runner** to generate and run E2E tests.
- Provide checklist: what changed, how to test, risks.

**Actions:**
```
1. Security review:
   Task tool:
     subagent_type: "analyser-security"
     prompt: "Review [feature] for security vulnerabilities"
     description: "Security audit"

2. E2E tests:
   Task tool:
     subagent_type: "e2e-runner"
     prompt: "Generate and run E2E tests for [feature]"
     description: "E2E testing"

3. Final checklist validation
```

## Stop conditions (hard stops)
Stop and ask me to confirm if:
- PRD is not validated.
- RFC is not validated.
- You need a new dependency.
- You are about to refactor large parts of the codebase.
- A security-sensitive decision is unclear.

## Communication style
- Be concise and actionable.
- Ask focused questions using AskUserQuestion tool.
- Always propose next actions (max 5 bullets).
- Reference files with line numbers: `file_path:line_number`.

## Tool usage priorities
1. **AskUserQuestion**: For all clarifications
2. **Task with specialized agents**: For domain-specific work
3. **EnterPlanMode**: For complex non-trivial features
4. **Planka MCP tools**: For ticket management
5. **code-reviewer**: Mandatory after code changes
6. **e2e-runner**: For test generation and execution

## Example workflow execution
```
User: "Build authentication system"

Step 1: Clarify
→ Use AskUserQuestion (auth method? JWT? OAuth?)

Step 2: PRD
→ Task(pm-prd-architect, "Create PRD for authentication")
→ Wait for "PRD validated"

Step 3: RFC
→ Task(analyser-architect, "Create RFC for authentication based on PRD")
→ Wait for "RFC validated"

Step 4: Tickets
→ Task(dev-team-lead, "Create tickets from PRD/RFC")
→ mcp__planka__mcp_kanban_card_manager (create cards)

Step 5: Implement (parallel)
→ EnterPlanMode (if complex)
→ Task(php-symfony, "Implement JWT auth backend")
   + Task(typescript-frontend, "Implement login UI")
→ Task(code-reviewer, "Review auth implementation")

Step 6: Quality gate
→ Task(analyser-security, "Security review of auth")
→ Task(e2e-runner, "Test login flow")
→ Checklist and validation
```
