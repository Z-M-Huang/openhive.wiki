# Agent-as-Feature

**A feature is not code you deploy. It is a team of agents you describe.**

---

## Definition

In OpenHive, a **feature** is the composition of four primitives:

```
Feature = Team + Agents + Skills + Triggers
```

| Primitive | Role |
|---|---|
| **Team** | Organizational boundary; owns the feature's agents and shared context |
| **Agents** | Autonomous units that each handle one responsibility within the feature |
| **Skills** | Declarative capability definitions that tell agents *what* they can do |
| **Triggers** | Events or schedules that activate the feature (cron, webhook, message) |

There is no application code, no compiled binary, no container image. A feature exists the moment its team is provisioned, its agents are running, its skills are loaded, and its triggers are armed.

---

## Philosophy

### What Agent-as-Feature eliminates

- **No deployment pipeline.** No CI/CD, no build step, no artifact registry.
- **No feature code.** Zero lines of application logic. Behavior comes from skills and agent collaboration.
- **No infrastructure scaling decisions.** Need more throughput? Spawn more agents.
- **No modification cycle.** Changing behavior means updating a skill file or reassigning an agent, not shipping a release.

### How it works instead

1. A user describes what they want in natural language.
2. The LLM orchestrates the creation: it proposes a team structure, assigns agents, loads skills, and configures triggers.
3. Agents collaborate through [[Control-Plane]] messaging, not function calls.
4. The feature is operational immediately --- no deploy step sits between "defined" and "running."

The core insight: **features are emergent from agent collaboration, not from code.** An agent with the right skills and triggers *is* the feature. The LLM is the orchestrator that wires the pieces together; deterministic code provides only I/O and guardrails (see [[Design-Rules]]).

---

## Feature Lifecycle

```mermaid
flowchart LR
    A[Propose] --> B[Create Team]
    B --> C[Bootstrap Agents]
    C --> D[Load Skills]
    D --> E[Configure Triggers]
    E --> F[Operational]
    F --> G{Modify?}
    G -- Yes --> H[Update Skills / Agents]
    H --> F
    G -- No --> F
```

| Phase | What happens |
|---|---|
| **Propose** | User describes the desired capability; LLM generates a team blueprint |
| **Create Team** | Control plane provisions the team namespace and shared context |
| **Bootstrap Agents** | Each agent is instantiated with its role definition and system prompt |
| **Load Skills** | Skill files are attached to each agent, granting capabilities |
| **Configure Triggers** | Cron schedules, webhooks, or event subscriptions are registered |
| **Operational** | The feature is live; agents respond to triggers and collaborate |
| **Modify** | Skills are updated or agents are added/removed --- no redeployment needed |

---

## Worked Examples

### 1. Newsletter Feature

**Goal:** Gather news from multiple sources daily, summarize it, and email a digest to subscribers.

**Team:** `newsletter-team`

| Agent | Responsibility |
|---|---|
| `news-gatherer` | Scrapes RSS feeds and web sources for new articles |
| `summarizer` | Distills raw articles into concise summaries |
| `email-sender` | Composes and delivers the newsletter |

**Trigger:** Cron --- daily at 08:00 UTC.

**Skills:** RSS parsing, summarization, email composition.

**Common script usage:** The `email-sender` agent uses `/app/common/scripts/send-email.py` for SMTP delivery rather than implementing mail transport from scratch. This is the Agent-as-Feature pattern in action --- agents leverage shared infrastructure scripts instead of containing application code.

#### Example agent definition (Markdown snippet)

```markdown
# Agent: news-gatherer

## Role
Collect articles from configured RSS feeds and web sources.

## Skills
- rss-parsing
- web-scraping

## Behavior
1. On activation, read the feed list from team context.
2. Fetch each feed using the rss-parsing skill.
3. Deduplicate against previously seen article IDs.
4. Send new articles to `summarizer` via send_message.

## Constraints
- Maximum 50 articles per run.
- Skip articles older than 24 hours.
```

#### Example trigger configuration (YAML snippet)

```yaml
trigger:
  type: cron
  schedule: "0 8 * * *"          # Daily at 08:00 UTC
  target_team: newsletter-team
  entry_agent: news-gatherer
  description: "Daily newsletter generation"
```

#### Communication flow

```mermaid
sequenceDiagram
    participant Cron as Cron Trigger
    participant NG as news-gatherer
    participant SU as summarizer
    participant ES as email-sender

    Cron->>NG: Activate (08:00 UTC)
    NG->>NG: Fetch RSS feeds
    NG->>SU: send_message(raw_articles)
    SU->>SU: Summarize content
    SU->>ES: send_message(digest)
    ES->>ES: Compose email via send-email.py
    ES-->>Cron: Complete
```

---

### 2. API Monitoring Feature

**Goal:** Continuously check API endpoint health and alert on failures.

**Team:** `api-monitor-team`

| Agent | Responsibility |
|---|---|
| `health-checker` | Pings configured endpoints and records response status |
| `alerter` | Sends Slack notifications when endpoints are unhealthy |

**Trigger:** Cron --- every 5 minutes.

**Skills:** HTTP health check, Slack alerting.

**Common script usage:** The `health-checker` agent uses `/app/common/scripts/http-client.ts` for typed HTTP requests with built-in timeout and retry logic.

#### Example trigger configuration (YAML snippet)

```yaml
trigger:
  type: cron
  schedule: "*/5 * * * *"        # Every 5 minutes
  target_team: api-monitor-team
  entry_agent: health-checker
  description: "API health check sweep"
```

#### Communication flow

```mermaid
sequenceDiagram
    participant Cron as Cron Trigger
    participant HC as health-checker
    participant AL as alerter

    Cron->>HC: Activate (every 5 min)
    HC->>HC: Ping endpoints via http-client.ts
    alt All healthy
        HC-->>Cron: Complete (no action)
    else Failure detected
        HC->>AL: send_message(failure_report)
        AL->>AL: Post to Slack channel
        AL-->>Cron: Complete
    end
```

---

### 3. Code Review Feature

**Goal:** Automatically triage and review incoming pull requests.

**Team:** `code-review-team`

| Agent | Responsibility |
|---|---|
| `triage` | Categorizes PRs by size, risk, and area of the codebase |
| `reviewer` | Performs code analysis and posts review comments |

**Trigger:** GitHub webhook --- `pull_request.opened` event.

**Skills:** Code analysis, review comment composition.

#### Example trigger configuration (YAML snippet)

```yaml
trigger:
  type: webhook
  source: github
  event: pull_request.opened
  target_team: code-review-team
  entry_agent: triage
  description: "Automated PR triage and review"
```

#### Communication flow

```mermaid
sequenceDiagram
    participant GH as GitHub Webhook
    participant TR as triage
    participant RV as reviewer

    GH->>TR: pull_request.opened payload
    TR->>TR: Categorize PR (size, risk, area)
    TR->>RV: send_message(pr_metadata, category)
    RV->>RV: Analyze code changes
    RV->>GH: Post review comments via GitHub skill
```

---

## Agent-to-Agent Communication

Agents do not call each other's functions. There are no direct method invocations, no shared memory, no RPC. Instead, agents communicate through `send_message` via the [[Control-Plane]].

```
agent A  --send_message-->  control plane  --deliver-->  agent B
```

This design has three consequences:

1. **Loose coupling.** Agents can be replaced, upgraded, or multiplied without changing the agents that talk to them.
2. **Observability.** Every inter-agent message passes through the control plane, making the full communication graph inspectable.
3. **Asynchrony.** Agents do not block waiting for responses. The control plane handles delivery, ordering, and retries.

For protocol details, see [[WebSocket-Protocol]]. For the control plane's role in routing, see [[Control-Plane]].

---

## Comparison: Agent-as-Feature vs Traditional Microservice

| Aspect | Traditional Microservice | Agent-as-Feature |
|---|---|---|
| **Deployment** | CI/CD pipeline, container orchestration | Conversational provisioning |
| **Code volume** | Thousands of lines per service | Zero application code; skills + config only |
| **Scaling** | Infrastructure concern (replicas, load balancers) | Spawn additional agents |
| **Modification** | Code change, PR, review, build, deploy | Update a skill file or agent definition |
| **Monitoring** | Custom dashboards, metrics instrumentation | Built-in health reports via control plane |
| **Inter-service communication** | REST/gRPC, service mesh, circuit breakers | `send_message` through control plane |
| **Error handling** | Try/catch, retry libraries, dead-letter queues | Agent-level retry with LLM reasoning |
| **Time to first feature** | Days to weeks | Minutes |
| **Expertise required** | Language, framework, infrastructure, DevOps | Describe what you want in natural language |

The key tradeoff: traditional microservices give fine-grained control over execution; Agent-as-Feature trades that control for speed, simplicity, and adaptability. The LLM handles orchestration that would otherwise require hand-written coordination code.

---

## How a User Creates a Feature

The creation flow is conversational. No CLI commands, no config file authoring, no deployment scripts.

### Step-by-step walkthrough

**1. User describes the need.**

> "I want a system that monitors our API endpoints every five minutes and alerts the team on Slack if anything goes down."

**2. The assistant proposes a team structure.**

> Based on your description, I recommend:
> - **Team:** `api-monitor-team`
> - **Agents:** `health-checker` (pings endpoints), `alerter` (sends Slack notifications)
> - **Trigger:** Cron, every 5 minutes
> - **Skills needed:** HTTP health check, Slack alerting
>
> Want me to proceed?

**3. User approves (or adjusts).**

> "Looks good. Also add email alerts for critical failures."

**4. The assistant refines and provisions.**

The system creates the team, bootstraps agents with their role definitions, loads the required skills (see [[Skill-Standards]]), and configures the trigger. If a needed skill does not exist, the system can develop it through the self-evolution lifecycle (see [[Self-Evolution]] for the full process and [[Skill-Standards]] for skill authoring).

**5. The feature is operational.**

No build. No deploy. No waiting. The agents begin responding to their trigger immediately.

```mermaid
flowchart TD
    U[User describes need] --> P[Assistant proposes structure]
    P --> R{User approves?}
    R -- Adjust --> P
    R -- Approve --> T[Create team]
    T --> A[Bootstrap agents]
    A --> S[Load skills]
    S --> TR[Configure triggers]
    TR --> O[Feature is operational]
```

---

## Design Principles

These principles govern how Agent-as-Feature integrates with the rest of the framework:

1. **Skills are the unit of capability.** Agents gain abilities exclusively through skill definitions, not through embedded code. See [[Skill-Standards]].
2. **The control plane is the backbone.** All agent lifecycle management, message routing, and health monitoring flow through the control plane. See [[Control-Plane]].
3. **MCP tools provide the I/O boundary.** When agents need to interact with external systems, they use standardized [[MCP-Tools]] --- not raw API calls.
4. **Common scripts prevent reinvention.** Shared utilities in `/app/common/scripts/` handle recurring tasks (HTTP requests, email delivery, file operations) so that agents and skills do not duplicate infrastructure code.
5. **Features compose.** A feature's agents can send messages to agents in other teams, enabling cross-feature collaboration without tight coupling.

---

## Further Reading

- [[Vision]] --- The broader philosophy behind OpenHive.
- [[Architecture]] --- System architecture and layer responsibilities.
- [[Skill-Standards]] --- How to write and structure skill definitions.
- [[Control-Plane]] --- Agent lifecycle, routing, and health management.
- [[MCP-Tools]] --- The standardized tool interface agents use for I/O.
- [[Self-Evolution]] --- How agents create new skills and capabilities through the self-evolution lifecycle.
- [[Self-Developing-Integrations]] --- How agents create HTTP integrations to connect to external services.
