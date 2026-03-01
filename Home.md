# OpenHive

Personal AI agent orchestration platform. Users interact with a main assistant via any messaging channel (Discord, WhatsApp, email, etc.). The assistant dynamically creates hierarchical teams of AI agents that collaborate on tasks. Each team runs in an isolated Docker container with multiple Claude Agent SDK instances.

## Quick Links

| Document | Description |
|----------|-------------|
| [[Vision and Core Concepts]] | Three core definitions (User, Agent, Team), hierarchy, escalation, task DAG |
| [[Architecture]] | Master container, two-layer orchestration, nested workspaces, data flow |
| [[Configuration Schemas]] | openhive.yaml, providers.yaml, team.yaml, agent files, skills |
| [[WebSocket Protocol]] | Wire protocol, message types, SDK custom tools, MCP servers, security |
| [[Technology Stack]] | Go, Node.js (bun), React, Docker, dependencies |
| [[Core Interfaces]] | Go interfaces for all components (config, orchestrator, WS hub, stores) |
| [[Logging]] | DB-backed verbose logging, auto-archive strategy |
| [[Reference Patterns]] | NanoClaw and dev-buddy patterns adapted for OpenHive |
| [[Testing Standards]] | Coverage requirements, interface-first design, phase gate tests, patterns |
| [[Architecture Decisions]] | 50 documented decisions with context and rationale |

## Key Concepts

- **Three definitions**: User, Agent, Team — everything reduces to these
- **Master container**: Go backend (PID 1) + Node.js orchestrator in one container
- **Two-layer orchestration**: Go Orchestrator (inter-container) + Container Orchestrator (intra-container)
- **WebSocket**: Single bidirectional JSON channel per container
- **SDK custom tools**: Internal management (not MCP); 3rd-party MCP servers for external capabilities
- **Nested workspaces**: Parent teams can see child team files
- **Verbose by default**: All messages carry full detail for debugging + UI
