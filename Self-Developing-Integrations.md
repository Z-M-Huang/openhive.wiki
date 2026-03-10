# Self-Developing Integrations

**The LLM generates declarative integration configs, not raw code. The system validates, sandboxes, and executes them.**

---

## Overview

Traditional integrations require a developer to write adapter code, test it, deploy it, and maintain it. OpenHive inverts this: the LLM reads external API documentation, generates a declarative YAML config, and the system validates, smoke-tests, and activates it --- without anyone writing integration code.

Three properties distinguish this from conventional plugin systems:

1. **Declarative, not imperative.** Configs describe *what* to call, not *how*. No arbitrary script execution.
2. **Staged lifecycle.** Every config passes through validation, sandbox testing, and user approval before production.
3. **LLM-authored, machine-enforced.** The LLM brings judgment (endpoints, auth, parameter mapping). Code brings safety (schema validation, domain allowlists, rate limiting).

This aligns with the core principle: LLM decides, code provides I/O and guardrails. See [[Vision]] and [[Design-Rules]].

---

## Declarative Integration Config Schema

An integration config is a YAML file that describes how to communicate with an external service. The LLM generates this config; the system executes it.

```yaml
name: slack-notifications
version: "1.0"
auth:
  type: oauth2  # or api_key, basic, bearer
  token_env: SLACK_BOT_TOKEN
endpoints:
  post_message:
    method: POST
    url: "https://slack.com/api/chat.postMessage"
    headers:
      Authorization: "Bearer {{auth.token}}"
      Content-Type: application/json
    body:
      channel: "{{params.channel}}"
      text: "{{params.text}}"
    timeout: 10s
    retry:
      max_attempts: 3
      backoff: exponential
rate_limit:
  requests_per_minute: 30
allowed_domains:
  - "slack.com"
  - "api.slack.com"
```

### Schema Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Unique identifier for the integration (kebab-case) |
| `version` | Yes | Semver string; used for rollback tracking |
| `auth` | Yes | Authentication configuration |
| `auth.type` | Yes | One of: `oauth2`, `api_key`, `basic`, `bearer` |
| `auth.token_env` | Yes | Environment variable name referencing the credential (never a literal token) |
| `endpoints` | Yes | Map of named endpoint definitions |
| `endpoints.<name>.method` | Yes | HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `endpoints.<name>.url` | Yes | URL template; supports `{{auth.*}}` and `{{params.*}}` interpolation |
| `endpoints.<name>.headers` | No | Header map; supports template interpolation |
| `endpoints.<name>.body` | No | Request body template; supports template interpolation |
| `endpoints.<name>.timeout` | No | Per-request timeout (default: `10s`) |
| `endpoints.<name>.retry` | No | Retry policy with `max_attempts` and `backoff` strategy |
| `rate_limit` | No | Per-integration rate limit (default: `60` requests per minute) |
| `allowed_domains` | Yes | Explicit domain allowlist; requests to unlisted domains are blocked |

Template interpolation uses `{{auth.token}}` for credential references and `{{params.<key>}}` for caller-supplied parameters. No arbitrary expressions are permitted --- only direct property lookups.

For the full YAML schema specification, see [[Configuration-Schemas]].

---

## Staged Lifecycle

Every integration config passes through a six-stage lifecycle before it serves production traffic. No stage can be skipped.

```mermaid
flowchart TD
    P[Propose] --> V[Validate]
    V --> ST[Smoke Test]
    ST --> A{Approve?}
    A -- Rejected --> P
    A -- Approved --> AC[Activate]
    AC --> Active[Active]
    Active --> RB{Failure?}
    RB -- Yes --> ROLL[Rollback]
    ROLL --> P
    RB -- No --> Active
```

### Stage Details

**1. Propose**

The LLM reads the external service's API documentation, identifies the required endpoints, determines the authentication scheme, and generates a complete integration config YAML. The config is submitted via the `create_integration` MCP tool.

At this stage the config exists only as a proposal --- it has no effect on the system.

**2. Validate**

Deterministic code validates the proposed config against the schema:

- Schema conformance: all required fields present, correct types.
- Allowed-domains check: every URL in the config resolves to a domain on the `allowed_domains` list.
- Auth type verification: the declared `auth.type` is supported and the referenced `token_env` exists in the credential store.
- Template syntax: all `{{...}}` interpolations reference valid paths (`auth.*` or `params.*`).

Validation is pure code --- no LLM involvement. A failing config is rejected with specific error messages, and the LLM can revise and resubmit.

**3. Smoke Test**

The system executes a test call in a sandboxed context using the `test_integration` MCP tool. Sandbox properties:

- Isolated network context; no side effects on production data.
- Test calls use dedicated test channels or endpoints where available (e.g., `#integration-test` for Slack).
- Response is captured and presented to the user for review.
- Timeout and rate limits are enforced identically to production.

If the smoke test fails, the config returns to the Propose stage with diagnostic information.

**4. Approve**

The user reviews the config YAML and the smoke test results. This is a human-in-the-loop gate --- no integration activates without explicit user approval.

The user can:
- **Approve** the config as-is.
- **Reject** the config with feedback, sending it back to the Propose stage.
- **Modify** the config directly before approving.

**5. Activate**

Upon approval, the config is written to the workspace file system at `workspace/integrations/<name>.yaml` and registered with the control plane. From this point, agents can invoke the integration's endpoints.

**6. Rollback**

If an activated integration fails in production (repeated errors, timeout spikes, auth failures), the system can deactivate it and revert to the previous version. Rollback is triggered either automatically (error rate exceeds threshold) or manually by the user.

Previous versions are retained in the workspace as `<name>.yaml.v<N>` files, enabling version comparison and selective revert.

---

## Security Model

Self-developing integrations introduce external network calls authored by an LLM. Five mechanisms make this safe by default.

| Mechanism | Enforcement |
|---|---|
| **Sandbox execution** | Smoke tests run in isolated context: network limited to `allowed_domains`, no file writes outside workspace, all payloads logged for audit |
| **Credential isolation** | Tokens stored via `set_credential` (AES-256-GCM encrypted, see [[Architecture]]). Configs reference credentials by env var name only. Infrastructure injects at execution time; the LLM never sees raw values |
| **Allowed-domains whitelist** | Every request URL is checked against the config's `allowed_domains` before execution. Unlisted domains are blocked and logged. The allowlist cannot change without repeating the full lifecycle |
| **Rate limiting** | Per-integration limits enforced by infrastructure (default: 60 req/min). Violations return `RATE_LIMITED`; independent of system-wide loop prevention in [[Architecture]] |
| **No raw code execution** | Only declarative configs are executed --- HTTP method, URL, headers, body, retry, timeout. No `eval`, no script runner, no arbitrary logic. This is a structural invariant enforced in code |

---

## Worked Examples

### 1. Slack Notifications

**Goal:** Enable agents to post messages and list channels in a Slack workspace.

**Propose.** The LLM reads the Slack Web API docs and generates a config with `post_message` (POST to `chat.postMessage`) and `list_channels` (GET `conversations.list`) endpoints. Auth: bearer via `SLACK_BOT_TOKEN`. Rate limit: 30 req/min. Allowed domain: `slack.com`.

**Validate.** Schema passes. `slack.com` on the allowlist. `SLACK_BOT_TOKEN` in the credential store.

**Smoke Test.** System calls `post_message` targeting `#integration-test`. Response: `200 OK`, message delivered.

**Approve.** User reviews config and test result, approves.

**Activate.** Config written to `workspace/integrations/slack-notifications.yaml`. Agents can now invoke both endpoints.

**MCP tool sequence:** `create_integration` (validate) then `test_integration` (smoke test against `#integration-test`) then `activate_integration` (user approves, config goes live).

---

### 2. GitHub Webhooks

**Goal:** Enable the system to create GitHub webhooks and listen for repository events.

**Propose.** The LLM reads the GitHub Webhooks API docs and generates a config with two endpoints:

- `create_webhook` --- `POST /repos/:owner/:repo/hooks` with bearer auth, event list, and callback URL parameters.
- `list_hooks` --- `GET /repos/:owner/:repo/hooks` for read-only inspection.

Auth type: `bearer`, credential: `GITHUB_PAT`. Allowed domain: `api.github.com`. Rate limit: 20 req/min.

**Validate.** Schema passes. `api.github.com` is on the allowlist. `GITHUB_PAT` is in the credential store.

**Smoke Test.** The system calls `list_hooks` for a test repository. Response: `200 OK`, empty array.

**Approve.** User reviews config and test result, approves.

**Activate.** Config stored at `workspace/integrations/github-webhooks.yaml`. Triggers can now register GitHub webhooks that fire events into the OpenHive control plane.

---

## How Common Scripts Enable Integrations

Declarative configs handle straightforward HTTP request/response patterns. When an integration requires multi-step flows or protocol-specific logic, agents delegate to shared scripts in `/app/common/scripts/`.

| Script | Purpose |
|---|---|
| `/app/common/scripts/http-client.ts` | Typed HTTP client with retry, timeout, and response validation for complex request chains |
| `/app/common/scripts/send-email.py` | SMTP email sender with template support for email integrations requiring MIME construction |

Declarative configs define *what* to call; common scripts handle *how* when the pattern is non-trivial. See [[Architecture]] for the common folder structure.

---

## Relationship to Agent-as-Feature

Integrations are a primitive that features consume. In the [[Agent-as-Feature]] model, a feature is `Team + Agents + Skills + Triggers`. Integrations sit beneath skills --- they provide the external connectivity that skills reference.

```
Feature
  +-- Team
  +-- Agents
  +-- Skills
  |     +-- Integration (external service connection)
  +-- Triggers
```

Concrete examples:

| Feature | Agent | Integration used |
|---|---|---|
| Newsletter | `email-sender` | `sendgrid` integration for SMTP delivery |
| Code Review | `triage` | `github-webhooks` integration for PR event ingestion |
| API Monitoring | `alerter` | `slack-notifications` integration for failure alerts |

An agent does not call external APIs directly. It invokes an integration endpoint, and the infrastructure handles the HTTP call, credential injection, rate limiting, and error handling. This keeps agents focused on decision-making while infrastructure handles I/O --- consistent with [[Design-Rules]] INV-09.

---

## MCP Tools for Integration Lifecycle

Three MCP tools manage the integration lifecycle. All three route through the control plane and are subject to standard authorization and audit logging.

| Tool | Purpose | Stage |
|---|---|---|
| `create_integration` | Submit a declarative config YAML for validation | Propose, Validate |
| `test_integration` | Run a smoke test against a named endpoint in sandbox | Smoke Test |
| `activate_integration` | Enable the integration for production use after user approval | Activate |

Typical invocation sequence: `create_integration` (submit and validate) then `test_integration` (sandbox smoke test) then user approval via conversation then `activate_integration` (write to workspace, register with control plane). For the full MCP tool catalog, see [[MCP-Tools]].

---

## Integration Config Storage

Activated integration configs are stored as workspace files:

```
workspace/
  +-- integrations/
        +-- slack-notifications.yaml        # Active version
        +-- slack-notifications.yaml.v1     # Previous version (for rollback)
        +-- github-webhooks.yaml
        +-- github-webhooks.yaml.v1
```

Configs are plain YAML files on disk --- file-first, version-controlled, inspectable by both humans and agents. Each team's integrations live in that team's workspace; cross-team access requires explicit sharing. For the full workspace directory structure, see [[Configuration-Schemas]].

---

## Full Lifecycle Sequence

The end-to-end flow from API documentation to live integration:

```mermaid
sequenceDiagram
    participant LLM as LLM (Agent)
    participant API as External API Docs
    participant CP as Control Plane
    participant SB as Sandbox
    participant User as User
    participant WS as Workspace

    LLM->>API: Read API documentation
    LLM->>LLM: Generate declarative config YAML
    LLM->>CP: create_integration(config)
    CP->>CP: Validate schema
    CP->>CP: Check allowed domains
    CP->>CP: Verify auth credentials
    alt Validation fails
        CP-->>LLM: Rejection with errors
        LLM->>LLM: Revise config
        LLM->>CP: create_integration(revised config)
    end
    CP-->>LLM: Validation passed

    LLM->>CP: test_integration(name, endpoint, params)
    CP->>SB: Execute in sandbox
    SB->>SB: HTTP call with credential injection
    SB-->>CP: Response (status, body, latency)
    CP-->>LLM: Test results

    LLM->>User: Present config and test results
    alt User rejects
        User-->>LLM: Feedback
        LLM->>LLM: Revise config
        Note over LLM,CP: Restart from create_integration
    end
    User-->>LLM: Approved

    LLM->>CP: activate_integration(name)
    CP->>WS: Write config to workspace/integrations/
    CP->>CP: Register integration in control plane
    CP-->>LLM: Activation confirmed

    Note over LLM,WS: Integration is now live.<br/>Agents can invoke endpoints.
```

---

## Error Handling and Rollback

When an activated integration encounters persistent failures, the system responds in graduated steps:

1. **Per-request retry** --- individual requests retry per the config's `retry` policy.
2. **Error rate monitoring** --- the control plane tracks success/failure rates over a sliding window.
3. **Automatic deactivation** --- if the error rate exceeds threshold (default: 50% over 5 minutes), the integration is deactivated.
4. **Rollback** --- the previous version (`<name>.yaml.v<N>`) is activated if available; otherwise the integration stays deactivated.
5. **Notification** --- the user is informed; the LLM can propose a revised config to restart the lifecycle.

---

## Cross-References

| Topic | Page |
|---|---|
| Framework philosophy and three-layer architecture | [[Vision]] |
| Feature composition model | [[Agent-as-Feature]] |
| System architecture and security layer | [[Architecture]] |
| Structural invariants (INV-09: invariants in code, policies in skills) | [[Design-Rules]] |
| Full MCP tool catalog | [[MCP-Tools]] |
| YAML schema specifications | [[Configuration-Schemas]] |
| Control plane internals and workspace layout | [[Control-Plane]] |