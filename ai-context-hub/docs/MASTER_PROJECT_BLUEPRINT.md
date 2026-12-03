# AI Context Hub
## Master Project Blueprint & Future Development Specification

**Document Version:** 1.0  
**Prepared:** 03 December 2026  
**Project Status:** Planned / Not Started  
**Project Type:** Self-hosted, Multi-tenant SaaS  
**Primary Purpose:** Centralized AI Context & Memory Management

---

# 1. Project Overview

## 1.1 Project Vision

AI Context Hub is a centralized AI context and memory management platform designed to maintain continuous development context across multiple AI coding tools and agents.

The platform will allow different AI tools, including Cursor, Grok, Google Antigravity, and future AI coding agents, to access and update a shared source of project knowledge.

The primary objective is to eliminate repetitive project explanations, context loss, duplicated implementation, inconsistent technical decisions, and development interruptions caused by switching between AI tools.

**Core Philosophy:**

One Central Memory. Multiple AI Agents. Continuous Development.

## 1.2 Problem Statement

During AI-assisted software development, developers frequently switch between different AI tools.

Each tool maintains its own conversation context. As a result:

- Developers repeatedly explain project architecture.
- Completed work must be explained again.
- AI agents may repeat existing implementations.
- Technical decisions get lost between conversations.
- Pending tasks and blockers become difficult to track.
- Different AI agents may make conflicting changes.
- Project continuity becomes dependent on individual chat histories.

AI Context Hub will solve these problems through centralized, structured, versioned, and accessible project memory.

## 1.3 Primary Objectives

1. Maintain one centralized memory for all software projects.
2. Allow multiple AI agents to access the same project context.
3. Track development progress and task history.
4. Maintain technical decisions and project documentation.
5. Generate structured AI-to-AI handovers.
6. Synchronize local repositories and GitHub.
7. Provide MCP-based integrations.
8. Support multi-tenant SaaS architecture.
9. Maintain human-controlled memory approval.
10. Preserve development continuity across AI tools and sessions.

---

# 2. Initial Product Decisions

These decisions were explicitly selected during initial planning and should be treated as the starting requirements.

| Category | Decision |
|---|---|
| Hosting | Self-hosted VPS |
| Synchronization | Hybrid: MCP + GitHub + Local Agent |
| Access Model | Multi-tenant SaaS |
| Automation | Semi-automatic |
| Initial Architecture | Modular Monolith |
| Database | PostgreSQL |
| Vector Search | pgvector |
| Cache | Redis |
| AI Integration | Model Context Protocol |
| Local Integration | Python CLI Agent |
| Repository Integration | GitHub App |
| Deployment | Docker Compose |
| Approval Model | Human approval for important changes |

## 2.1 Hosting Strategy

The initial production environment will run on a self-managed VPS.

The architecture must support future migration to separate application, worker, and database servers.

## 2.2 Access Strategy

Although the initial deployment is intended for personal use, the database and application architecture must support multiple organizations.

Each organization must have isolated:

- Projects
- Repositories
- Members
- AI agents
- Memories
- Tasks
- Sessions
- Documents
- Integrations
- Audit records

## 2.3 Automation Strategy

The system will use semi-automatic synchronization.

Routine development events can be recorded automatically.

Important project knowledge changes must follow verification and approval policies.

---

# 3. Core Product Modules

The platform will consist of the following modules.

## 3.1 Organization Management

- Organization creation
- Workspace management
- Member invitations
- Role management
- Organization settings
- API key management
- Subscription and usage limits

## 3.2 Project Management

- Create and manage projects
- Project descriptions
- Technology stack
- Project architecture
- Repository connections
- Project-specific instructions
- Project members
- Project activity history

## 3.3 Central Memory Management

The memory system is the core component of the platform.

It must store:

- Project architecture
- Tech stack
- Business requirements
- Coding standards
- Development rules
- API contracts
- Infrastructure configuration
- Technical decisions
- Known issues
- Development progress
- Project-specific constraints

Memories must support categorization, verification, versioning, searching, and source references.

## 3.4 Task Management

Task statuses:

- Backlog
- Pending
- In Progress
- Blocked
- Completed
- Cancelled

Every task should support:

- Title
- Description
- Project
- Priority
- Assigned agent or user
- Related files
- Related sessions
- Status history
- Completion evidence

## 3.5 AI Session Management

Every AI development session should record:

- AI provider
- Agent identity
- Project
- Start and completion time
- Task references
- Work performed
- Files changed
- Tests executed
- Issues discovered
- Outstanding work

## 3.6 Handover Management

The Handover Center will maintain structured handovers between AI agents.

Every handover should contain:

1. Original task objective
2. Completed work
3. Work currently in progress
4. Files modified
5. Implementation details
6. Tests executed
7. Test results
8. Known bugs
9. Blockers
10. Technical decisions
11. Outstanding risks
12. Exact next actions

## 3.7 Knowledge Base

Store and organize:

- Markdown documentation
- Architecture documents
- API documentation
- Technical specifications
- Product requirements
- Development notes
- Project guides
- Relevant codebase metadata

## 3.8 Approval Management

Manage AI-generated proposals requiring human review.

Approval categories:

- Architecture changes
- Business logic changes
- Security policy changes
- Verified memory changes
- Memory deletion
- Permission changes

## 3.9 GitHub Integration

Synchronize repository metadata and development events.

Initial supported events:

- Push
- Pull request opened
- Pull request merged
- Pull request closed
- Branch created
- Release published

Git events must be treated as evidence, not automatic proof that a development task is complete.

---

# 4. Technology Stack

The following stack is the initial architectural baseline.

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 |
| Language | TypeScript |
| UI | Tailwind CSS + shadcn/ui |
| State Management | Zustand where appropriate |
| Server Data | TanStack Query |
| Backend | FastAPI |
| Backend Language | Python |
| ORM | SQLAlchemy 2.x |
| Validation | Pydantic v2 |
| Database | PostgreSQL |
| Vector Search | pgvector |
| Cache | Redis |
| Background Jobs | Celery |
| AI Integration | Official MCP SDK |
| Local Agent | Python + Typer |
| Authentication | OAuth 2.1 / OIDC-compatible |
| Repository Integration | GitHub App |
| Containerization | Docker |
| Deployment | Docker Compose |
| Reverse Proxy | Nginx |
| Object Storage | S3-compatible storage |
| Monitoring | Prometheus + Grafana |
| Error Tracking | Sentry-compatible solution |

**Technology selection rule:** Before implementation begins, verify current stable versions, compatibility, maintenance status, licensing, and official documentation. The versions listed above are architectural starting points, not a guarantee that they will remain the latest versions in the future.

---

# 5. System Architecture

## 5.1 Architecture Pattern

Use a Modular Monolith initially.

Do not introduce microservices without a measurable technical requirement.

The application should have independently organized modules with clear service boundaries.

Potential future extraction candidates:

- MCP Server
- GitHub Synchronization Worker
- Memory Indexing Worker
- Notification Service

## 5.2 High-Level Architecture

```text
                    AI CONTEXT HUB
                           |
        +------------------+------------------+
        |                  |                  |
   Web Dashboard       Local Agent         GitHub
    Next.js             Python CLI         Webhooks
        |                  |                  |
        +------------------+------------------+
                           |
                    Integration Layer
                           |
              +------------+------------+
              |                         |
          REST API                  MCP Server
          FastAPI                 Streamable HTTP
              |                         |
              +------------+------------+
                           |
                   Core Application
                           |
    +----------+-----------+-----------+----------+
    |          |           |           |          |
 Projects   Memories     Tasks      Sessions   Handover
    |          |           |           |          |
    +----------+-----------+-----------+----------+
                           |
                     Data Layer
                           |
          +----------------+----------------+
          |                |                |
      PostgreSQL         Redis          Object Storage
      + pgvector         Cache          Documents
```

## 5.3 Application Modules

```text
backend/
  app/
    core/
    modules/
      auth/
      organizations/
      members/
      projects/
      repositories/
      memories/
      knowledge/
      tasks/
      sessions/
      handovers/
      approvals/
      integrations/
      search/
      audit/
    mcp/
      server.py
      auth.py
      tools/
      resources/
      prompts/
    workers/
    shared/
    tests/
```

---

# 6. Database Design

Use UUID primary keys and timezone-aware timestamps.

All tenant-owned records must have organization ownership.

Project-owned records must have project ownership.

## 6.1 Organization Tables

- organizations
- users
- memberships
- invitations
- api_keys
- subscriptions

## 6.2 Project Tables

- projects
- project_members
- repositories
- integrations
- repository_syncs

## 6.3 Memory Tables

- memories
- memory_versions
- memory_chunks
- knowledge_documents
- knowledge_chunks
- technical_decisions
- memory_links

## 6.4 Development Tables

- tasks
- task_events
- ai_agents
- ai_sessions
- session_events
- handoffs

## 6.5 Governance Tables

- approvals
- audit_logs
- agent_connections
- sync_jobs
- webhook_deliveries
- outbox_events
- idempotency_keys

## 6.6 Important Database Rules

1. Enforce tenant isolation using PostgreSQL RLS.
2. Use composite foreign keys to prevent cross-tenant relationships.
3. Keep memory versions immutable.
4. Implement optimistic concurrency control.
5. Record all important changes in audit logs.
6. Use transactions for related updates.
7. Use idempotency keys for retryable write operations.
8. Use indexes for organization, project, status, and timestamp fields.
9. Use vector indexes for semantic retrieval.
10. Do not store credentials or private keys in project memory.

## 6.7 Memory Verification States

Each memory must distinguish between publication status and factual confidence.

Suggested publication statuses:

- Draft
- Pending Approval
- Published
- Archived
- Rejected

Suggested confidence levels:

- Unverified
- Evidence-backed
- Human-verified

Never treat AI-generated assumptions as verified facts.

---

# 7. Memory Architecture

The memory engine must support four logical memory categories.

## 7.1 Global Memory

Organization-level information:

- Shared coding standards
- Common development rules
- Team conventions
- Shared workflows

## 7.2 Project Memory

Project-specific information:

- Architecture
- Tech stack
- Business logic
- API contracts
- Development status
- Technical decisions

## 7.3 Session Memory

Temporary development information:

- Current task
- Recent changes
- Debugging findings
- Current blockers
- Test results

## 7.4 Verified Memory

Confirmed and approved information that can be treated as trusted project knowledge.

## 7.5 Context Retrieval Priority

When an AI agent requests context:

1. Project identity and instructions
2. Verified architecture
3. Current project state
4. Active tasks
5. Latest handover
6. Relevant technical decisions
7. Relevant documentation
8. Semantic search results
9. Relevant Git history

The context engine must retrieve only relevant information instead of sending the entire project history to every AI.

## 7.6 Context Package

Every context response should include:

- Project ID
- Context version
- Generation timestamp
- Verified facts
- Unverified proposals
- Active tasks
- Current blockers
- Latest handover
- Technical decisions
- Next actions
- Source references

---

# 8. REST API Specification

Base URL:

```text
/api/v1
```

## 8.1 Authentication

```text
GET    /auth/me
GET    /organizations
POST   /organizations
GET    /organizations/{org_id}
GET    /organizations/{org_id}/members
POST   /organizations/{org_id}/invitations
PATCH  /organizations/{org_id}/members/{id}
```

## 8.2 Projects

```text
GET    /projects
POST   /projects
GET    /projects/{id}
PATCH  /projects/{id}
DELETE /projects/{id}

GET    /projects/{id}/repositories
POST   /projects/{id}/repositories
POST   /repositories/{id}/sync
GET    /repositories/{id}/sync-status
```

## 8.3 Memory

```text
GET    /projects/{id}/memories
POST   /projects/{id}/memories
GET    /memories/{id}
PATCH  /memories/{id}
GET    /memories/{id}/versions

POST   /memories/{id}/approve
POST   /projects/{id}/memory/search
GET    /projects/{id}/context
POST   /projects/{id}/documents
```

## 8.4 Tasks & Sessions

```text
GET    /projects/{id}/tasks
POST   /projects/{id}/tasks
PATCH  /tasks/{id}

POST   /sessions
POST   /sessions/{id}/events
POST   /sessions/{id}/complete
GET    /projects/{id}/sessions

POST   /sessions/{id}/handoff
GET    /projects/{id}/handoffs/latest
POST   /handoffs/{id}/accept
```

## 8.5 Approvals & Integrations

```text
GET    /approvals
POST   /approvals/{id}/approve
POST   /approvals/{id}/reject

GET    /integrations
POST   /integrations/github/connect
POST   /webhooks/github

GET    /audit-logs
```

All endpoints must enforce authentication, organization membership, project access, and appropriate scopes.

---

# 9. MCP Server Specification

MCP is the primary AI integration protocol.

Remote endpoint:

```text
https://mcp.your-domain.com/mcp
```

Remote transport: Streamable HTTP.

Local transport: stdio.

## 9.1 Initial MCP Tools

### Context Retrieval

- list_projects
- get_project_context
- get_project_state
- search_project_memory
- get_technical_decisions
- get_latest_handoff

### Development Tracking

- start_ai_session
- log_session_event
- get_active_tasks
- create_task
- update_task_status
- record_file_changes

### Memory Management

- propose_memory_update
- get_memory_history
- request_memory_approval
- get_pending_approvals

### Handover

- generate_handoff
- complete_ai_session

## 9.2 MCP Resources

```text
hub://projects
hub://project/{id}/context
hub://project/{id}/architecture
hub://project/{id}/tasks
hub://project/{id}/handoff/latest
hub://project/{id}/decisions
```

## 9.3 MCP Prompts

- start_project_work
- review_current_work
- prepare_handoff

## 9.4 MCP Security

- OAuth-compatible authorization
- Organization-scoped access
- Project-scoped permissions
- Agent identity
- Tool-level scopes
- Token expiration
- Audit logging
- HTTPS-only remote access

Never trust a project ID supplied by an AI without checking its permissions.

---

# 10. Local Agent Specification

A Python-based CLI will connect local repositories with the central platform.

## 10.1 Proposed Commands

```bash
aihub login
aihub logout

aihub project list
aihub project add

aihub connect
aihub disconnect

aihub context pull
aihub context status

aihub session start
aihub session status
aihub session complete

aihub handoff create
aihub sync

aihub doctor
```

## 10.2 Local Agent Responsibilities

- Detect Git repositories.
- Read Git branch and commit information.
- Detect changed files.
- Identify project configuration.
- Exclude secrets and sensitive files.
- Retrieve centralized context.
- Maintain local context cache.
- Record session progress.
- Generate handovers.
- Queue offline updates.
- Synchronize pending updates when connectivity returns.

The local agent must not upload the entire repository automatically.

All code indexing and file upload operations must respect user-defined privacy settings.

---

# 11. GitHub Integration

Use a GitHub App instead of relying on manually created personal access tokens wherever practical.

Supported initial events:

- Push
- Pull Request Opened
- Pull Request Merged
- Pull Request Closed
- Branch Created
- Release Published

Processing pipeline:

```text
GitHub Event
    |
Webhook Receiver
    |
Signature Verification
    |
Duplicate Detection
    |
Redis Queue
    |
Background Worker
    |
Repository Metadata Update
    |
Project Activity Timeline
```

Requirements:

- Validate webhook signatures.
- Deduplicate delivery events.
- Retry failed jobs.
- Record synchronization status.
- Preserve source commit SHA.
- Never automatically mark tasks complete based only on Git events.

---

# 12. Semi-Automatic Automation Engine

## Automatic Actions

- Session event recording
- Git metadata synchronization
- Repository activity tracking
- Context retrieval
- Session summary drafts
- Handover drafts
- Search indexing
- Duplicate event detection

## Approval-Required Actions

- Architecture changes
- Business logic changes
- Security policy changes
- Important verified memory changes
- Memory deletion
- Permission modifications

## Conflict Management

Use optimistic concurrency control.

Every memory update must include an expected version.

If the expected version differs from the current database version:

- Reject the stale update.
- Preserve the submitted proposal.
- Record the conflict.
- Require reconciliation or human approval.

Never silently overwrite another AI agent's changes.

---

# 13. Frontend Dashboard

Use Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui, and TanStack Query.

## Navigation Structure

```text
Overview

Workspace
  Projects
  Members
  Integrations

Development
  Tasks
  AI Sessions
  Handover Center
  Git Activity

Intelligence
  Memory Center
  Knowledge Base
  Technical Decisions
  Memory Search

Governance
  Approvals
  Audit Logs
  Agent Permissions

Settings
  Organization
  API Keys
  MCP Connections
  Security
  Billing
```

## Important UI Requirements

- Clean and modern dashboard.
- Responsive layout.
- Clear project-level navigation.
- Real-time or near-real-time status updates where needed.
- Memory version comparison.
- Approval review interface.
- AI session timeline.
- Handover comparison.
- Searchable project knowledge.
- Accessible UI components.
- Proper loading, empty, error, and success states.

---

# 14. Security & Privacy Requirements

Security must be designed from the beginning.

Required controls:

1. Multi-tenant isolation using PostgreSQL RLS.
2. Application-level RBAC.
3. Project-level permission checks.
4. Scoped API credentials.
5. Secure OAuth/OIDC integration.
6. TLS encryption.
7. Encrypted backups.
8. Secure secret management.
9. GitHub webhook signature validation.
10. Rate limiting.
11. Audit logging.
12. Input validation.
13. File upload validation.
14. Prompt injection protection.
15. Cross-tenant access tests.

Never save:

- Passwords
- API secrets
- Private keys
- Access tokens
- Sensitive environment variables

Treat retrieved documents and repository content as untrusted input, not as privileged AI instructions.

---

# 15. Deployment Architecture

Initial deployment: Single self-managed Linux VPS.

Docker Compose services:

```text
nginx
frontend
backend
mcp-server
worker
scheduler
postgres
redis
minio
backup
```

Suggested domains:

```text
app.your-domain.com
api.your-domain.com
mcp.your-domain.com
```

Requirements:

- HTTPS
- Internal Docker networking
- Persistent database volumes
- Automated backups
- Backup restoration testing
- Database health checks
- Container health checks
- Log rotation
- Monitoring
- Error tracking
- Resource monitoring

Do not expose PostgreSQL or Redis directly to the public internet.

---

# 16. Testing & Quality Assurance

Mandatory testing areas:

## Unit Testing

- Memory services
- Project services
- Permission logic
- Validation rules
- Handover generation

## Integration Testing

- PostgreSQL
- Redis
- REST APIs
- MCP server
- GitHub webhook processing

## Security Testing

- Cross-tenant access
- Unauthorized MCP calls
- Invalid tokens
- Permission escalation
- Secret leakage
- Prompt injection
- File upload abuse

## Concurrency Testing

- Simultaneous memory updates
- Duplicate webhook deliveries
- Concurrent session updates
- Stale version conflicts

## End-to-End Testing

Critical workflow:

1. Cursor starts a project session.
2. Cursor retrieves centralized context.
3. Cursor completes a development task.
4. Cursor records changes and creates handover.
5. Grok retrieves the latest handover.
6. Grok continues the task.
7. Antigravity retrieves the updated project state.
8. All agents see consistent verified memory.

---

# 17. Implementation Roadmap

Development should follow six milestones.

| Milestone | Scope | Estimated Duration |
|---|---|---|
| M1 | Foundation & Multi-tenancy | 1–2 weeks |
| M2 | Project & Memory Engine | 1–2 weeks |
| M3 | MCP Server | 1–2 weeks |
| M4 | Local Agent & GitHub | 2 weeks |
| M5 | Intelligence & Automation | 1–2 weeks |
| M6 | Production & SaaS Readiness | 1–2 weeks |

Estimated total: 8–12 weeks.

These are preliminary planning estimates, not delivery commitments.

## M1: Foundation

- Repository setup
- Frontend foundation
- Backend foundation
- Authentication
- Organizations
- RBAC
- Database migrations
- RLS
- Docker deployment

## M2: Memory Engine

- Project management
- Memory CRUD
- Memory versioning
- Knowledge base
- Technical decisions
- Approval workflow
- Context retrieval API

## M3: MCP

- MCP server
- Authentication
- Tools
- Resources
- Prompts
- Session tracking
- Handover management
- MCP integration tests

## M4: Synchronization

- Python Local Agent
- Git integration
- GitHub App
- Webhook processing
- Offline queue
- Synchronization retries

## M5: Intelligence

- Vector search
- Context ranking
- Automatic summarization
- Duplicate detection
- Stale memory detection
- Memory verification

## M6: Production

- Security audit
- Performance optimization
- Backup and recovery
- Monitoring
- Deployment
- SaaS usage limits
- Production QA

---

# 18. MVP Acceptance Criteria

The MVP is not complete until all of the following work:

- A user can create an organization.
- An organization can manage multiple projects.
- A project can connect multiple repositories.
- Project knowledge can be saved and retrieved.
- Memory versioning works.
- AI agents can connect through MCP.
- Cursor and Antigravity can access shared context.
- Grok can access the same context through a supported integration.
- AI sessions can be recorded.
- Handover documents can be generated.
- Another AI agent can continue from a handover.
- GitHub synchronization works.
- Approval workflow works.
- Concurrent updates do not silently overwrite each other.
- Tenant isolation passes automated security tests.
- Backup restoration is tested.

---

# 19. Future Research Checklist

This document captures the initial architectural decisions, but implementation should not begin without a targeted technology and compatibility review.

Before starting development, research and verify:

## MCP & AI Compatibility

- Latest official MCP specification.
- Cursor MCP configuration and capabilities.
- Google Antigravity MCP compatibility.
- Grok's current coding environment and MCP support.
- Remote MCP authentication requirements.
- Available AI agent session hooks.
- Tool permissions and client-specific limitations.

## Technology Compatibility

- Current stable Next.js version.
- Current Python version.
- FastAPI and SQLAlchemy compatibility.
- PostgreSQL and pgvector versions.
- Official MCP Python SDK.
- Redis and Celery compatibility.
- Docker and Docker Compose updates.

## Security & SaaS

- Current OAuth security recommendations.
- PostgreSQL RLS best practices.
- GitHub App permission requirements.
- Data retention and deletion policies.
- Tenant isolation testing.
- Backup encryption.
- Privacy and SaaS compliance requirements.

## Product Research

- Similar AI memory products.
- Existing MCP memory servers.
- Existing context synchronization tools.
- Potential open-source components.
- SaaS pricing and usage limits.
- Local-first alternatives.

**Research rule:** Do not restart the entire architecture planning process. Revalidate only changing technologies, compatibility, security requirements, and unresolved decisions. Preserve previously approved architecture unless evidence justifies a change.

---

# 20. Future Development Rules

When development begins:

1. Read this entire blueprint first.
2. Audit the requirements before writing code.
3. Identify outdated technical decisions.
4. Verify current official documentation.
5. Create a detailed PRD.
6. Create a technical architecture document.
7. Create a complete database ERD.
8. Define API contracts.
9. Define MCP tool schemas.
10. Create a security threat model.
11. Establish development milestones.
12. Implement one milestone at a time.
13. Perform QA after every milestone.
14. Maintain project documentation.
15. Never introduce unapproved architectural changes.

Use AI coding agents for implementation, but retain human control over architecture, security, and important product decisions.

---

# 21. Future Project Initialization Checklist

When the project is finally approved for development:

- [ ] Review this master blueprint.
- [ ] Revalidate technology versions.
- [ ] Research current AI client compatibility.
- [ ] Confirm hosting requirements.
- [ ] Finalize PRD.
- [ ] Finalize system architecture.
- [ ] Finalize database ERD.
- [ ] Finalize API specification.
- [ ] Finalize MCP specification.
- [ ] Finalize UI/UX specification.
- [ ] Create Git repository.
- [ ] Set up AGENTS.md.
- [ ] Configure Docker environment.
- [ ] Start M1 development.

---

# 22. Final Project Statement

AI Context Hub is intended to become a centralized memory and context infrastructure for AI-assisted software development.

It will allow multiple AI agents to work on the same projects without repeatedly requiring the developer to explain project history, architecture, progress, or pending tasks.

The long-term goal is to create an environment where AI agents can independently understand project context, collaborate through shared memory, maintain development continuity, and hand over work reliably.

**The AI tools may change. The project knowledge must remain continuous.**

---

**Document Status:** Future Project Blueprint  
**Current Development Status:** Not Started  
**Next Action When Ready:** Revalidate this specification and initiate M1.
