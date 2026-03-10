# OpenHive - Process Flows

## Overview

This page combines the key step-by-step operational flows with mermaid diagrams. Each flow is a summary -- for detailed subsystem documentation, follow the cross-reference links.

## Task Dispatch Flow

User message arrives via a channel adapter, is routed to the main assistant, which determines the target team and dispatches the task through the WebSocket hub.

```mermaid
sequenceDiagram
    participant User as User
    participant CH as Channel Adapter
    participant MA as Main Assistant
    participant Root as Root WS Hub
    participant TL as Team Lead
    participant TM as Team Members

    User->>CH: Send message
    CH->>CH: Store message in DB
    CH->>MA: Route to main assistant
    MA->>MA: Analyze and determine team
    MA->>Root: dispatch_task (team slug, prompt)
    Root->>Root: Validate authorization
    Root->>TL: task_dispatch via WS
    TL->>TL: Decompose into subtasks
    TL->>Root: dispatch_subtask (per member)
    Root->>TM: task_dispatch via WS
    TM->>TM: Execute work
    TM-->>Root: task_result
    Root-->>TL: Aggregate results
    TL-->>Root: task_result (consolidated)
    Root-->>MA: Return result
    MA-->>CH: Response
    CH-->>User: Reply via channel
```

See: [[Communication Patterns]]

## Task Lifecycle

Tasks follow a strict state machine: `pending -> running -> completed | failed | cancelled | escalated`. Failed tasks can retry by transitioning back to `pending` if retries are configured.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running : Orchestrator dispatches to agent
    pending --> cancelled : Parent cancels
    pending --> escalated : All blockers terminal (auto-escalate)
    running --> completed : Success
    running --> failed : Agent error or crash
    running --> cancelled : Parent cancels
    running --> escalated : Agent requests escalation
    failed --> pending : Retry (if retries remaining)
    failed --> escalated : No retries remaining, escalate to lead
    escalated --> pending : Lead resolves and re-queues
    completed --> [*]
    cancelled --> [*]
```

See: [[Database Schema#task-status-enum]]

## Escalation Flow

When an agent encounters an issue beyond its scope, the task is paused and an escalation message (with correlation ID) flows up through the hierarchy. The answer returns down the same path, and the original task resumes.

```mermaid
sequenceDiagram
    participant Agent as Agent (Team Member)
    participant Orch as Container Orchestrator
    participant Root as Root WS Hub
    participant TL as Team Lead
    participant MA as Main Assistant
    participant User as User

    Agent->>Orch: Escalation (beyond scope)
    Note over Agent: Task paused (status: escalated)
    Orch->>Root: escalation (correlationId, direction: up)
    Root->>Root: Log to DB
    Root->>TL: Route to team lead

    alt Lead resolves
        TL-->>Root: escalation_response (direction: down)
        Root-->>Orch: Route answer
        Orch-->>Agent: Answer received
        Note over Agent: Task resumes (status: running)
    else Lead escalates further
        TL->>Root: escalation (direction: up)
        Root->>MA: Route to main assistant
        alt Assistant resolves
            MA-->>Root: escalation_response (direction: down)
            Root-->>TL: Route answer
            TL-->>Root: Forward answer (direction: down)
            Root-->>Orch: Route answer
            Orch-->>Agent: Answer received
            Note over Agent: Task resumes (status: running)
        else Escalate to user
            MA->>User: Question via channel
            User-->>MA: Answer
            MA-->>Root: escalation_response (direction: down)
            Root-->>TL: Route answer
            TL-->>Root: Forward answer (direction: down)
            Root-->>Orch: Route answer
            Orch-->>Agent: Answer received
            Note over Agent: Task resumes (status: running)
        end
    end
```

See: [[Communication Patterns#escalation-chain]]

## Container Spawning Flow

A team lead calls `create_team`, which triggers root to scaffold a workspace, create a Docker container, and wait for the new container to connect and report ready. This is a blocking call.

```mermaid
sequenceDiagram
    participant TL as Team Lead (any container)
    participant WS as WebSocket
    participant Root as Root Orchestrator
    participant Docker as Docker API
    participant NC as New Container

    TL->>WS: tool_call: create_team(slug, leaderAID, purpose)
    WS->>Root: Forward tool_call
    Root->>Root: Scaffold workspace under parent teams/ dir
    Root->>Root: Write team.yaml
    Root->>Docker: Create + start container (mount workspace)
    Docker-->>Root: Container ID
    NC->>Root: WS connect (?team=tid&token=token)
    Root->>NC: container_init (agents, secrets, providers, MCP servers)
    NC->>NC: Start agent SDK instances
    NC-->>Root: ready
    Root->>Root: Update org chart
    Root-->>WS: tool_result: {teamSlug, status: operational}
    WS-->>TL: Tool result returned
```

See: [[Docker and Containers#container-spawning-flow]]

## Tool Call Flow

Agent tool calls are routed through an in-process MCP server, across the MCPBridge and WebSocket to root's handler, which executes the action and returns the result through the same chain.

```mermaid
sequenceDiagram
    participant SK as SKILL.md (documentation)
    participant AG as Agent (SDK)
    participant MCP as In-Process MCP (openhive-tools)
    participant BR as MCPBridge
    participant WS as WebSocket
    participant HUB as Root WS Hub
    participant TH as SDKToolHandler

    Note over SK,AG: Agent reads SKILL.md to learn tool usage
    AG->>MCP: Tool call (e.g., create_team)
    MCP->>BR: callTool(name, args)
    BR->>BR: Generate call_id, start timeout
    BR->>WS: tool_call {call_id, tool_name, args, agent_aid}
    WS->>HUB: Forward to root
    HUB->>TH: Route to registered handler

    TH->>TH: Execute (create dirs, write files, rebuild org chart, provision container)

    alt Success
        TH->>HUB: tool_result {call_id, result}
    else Failure
        TH->>HUB: tool_result {call_id, error_code, error_message}
    end

    HUB->>WS: Forward result
    WS->>BR: Correlate by call_id
    BR->>MCP: Resolve promise
    MCP->>AG: Return result
```

See: [[Built-in Tools]]

## Skill Hot-Reload Flow

When a skill file is modified on disk, the file watcher detects the change after a debounce period, validates the SKILL.md format, and reloads it into the agent's context. This also applies to agent definition files. See [[Design Rules#con-04]].

```mermaid
graph LR
    FC["File Change<br/>(agents/*.md or skills/*/SKILL.md)"]
    W["File Watcher<br/>(chokidar, 500ms debounce)"]
    O["Container Orchestrator"]

    AA["Agent Added<br/>(start SDK)"]
    AU["Agent Updated<br/>(restart SDK)"]
    AD["Agent Deleted<br/>(stop SDK)"]
    SU["Skill Updated<br/>(reload skill)"]

    FC --> W --> O
    O --> AA
    O --> AU
    O --> AD
    O --> SU

    AA --> OC["org_chart_update -> Root"]
    AU --> OC
    AD --> OC
```

See: [[Skills]], [[Design Rules#con-04]]

## Proactive Check Flow

Agents with a `PROACTIVE.md` file receive periodic check tasks from the orchestrator. The orchestrator manages the timer and only dispatches when the agent is idle.

```mermaid
sequenceDiagram
    participant Timer as Timer (per-agent interval)
    participant Orch as Container Orchestrator
    participant PM as PROACTIVE.md
    participant Agent as Agent (SDK)

    Timer->>Orch: Interval fires
    Orch->>Orch: Check agent status
    alt Agent is idle
        Orch->>PM: Read PROACTIVE.md
        PM-->>Orch: Check instructions
        Orch->>Agent: proactive_check task (with proactive_check_id)
        Agent->>Agent: Evaluate checks
        Agent-->>Orch: task_result (may create follow-up tasks)
    else Agent is busy
        Orch->>Orch: Skip, log as proactive.skip
    end
```

**Cooldown rules:**
- If agent is `busy` when timer fires, the check is skipped and logged as `proactive.skip`
- Proactive tasks carry a `proactive_check_id` (date + agent AID) to prevent duplicate dispatches
- Minimum interval: 5 minutes. Default: 30 minutes. Set to 0 to disable.

See: [[Proactive Behavior]]

## Memory Injection Flow

When a task starts, the orchestrator reads the agent's `MEMORY.md` file and prepends its content to the system prompt, giving the agent context from previous tasks without explicit search.

```mermaid
sequenceDiagram
    participant Orch as Orchestrator
    participant Mem as memory/<agent-aid>/MEMORY.md
    participant Agent as Agent (SDK)

    Note over Orch: Task assigned to agent
    Orch->>Mem: Read MEMORY.md
    Mem-->>Orch: Memory content
    Orch->>Orch: Prepend to system prompt
    Orch->>Agent: Start SDK query (with memory context)
    Agent->>Agent: Execute task (has context from previous tasks)
    Agent->>Orch: save_memory (learned pattern, user preference, etc.)
    Orch->>Mem: Write to MEMORY.md + SQLite index
```

**Memory lifecycle:** Agent executes task -> calls `save_memory` -> written to workspace file + SQLite index -> persists across container restarts (bind-mount) -> next task: orchestrator loads MEMORY.md into agent context.

See: [[Agent Memory]]

---

See also: [[Architecture]], [[Communication Patterns]], [[Database Schema]], [[Docker and Containers]]
