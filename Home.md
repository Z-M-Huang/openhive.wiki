# OpenHive Framework

**Skill-centric AI agent orchestration.**

---

> **Core shift (v2):** "LLM decides (guided by skills), code provides I/O + guardrails."

The framework inverts the traditional approach: instead of hard-coded control flow driving an LLM, the LLM drives execution through declarative skill definitions while deterministic code handles tool I/O, validation, and safety boundaries.

---

## Architecture at a Glance

```
+-----------------------------------------+
|              SKILLS LAYER               |
|  Declarative definitions, prompts,      |
|  routing rules, capability metadata     |
+-----------------------------------------+
|            MCP TOOLS LAYER              |
|  Standardized tool interfaces, schema   |
|  validation, self-developing bridges    |
+-----------------------------------------+
|         INFRASTRUCTURE LAYER            |
|  Control plane, WebSocket protocol,     |
|  database, configuration, auth          |
+-----------------------------------------+
```

**Skills** declare what the agent can do. **MCP Tools** provide the standardized interface for how it interacts with the world. **Infrastructure** ensures reliable, observable execution underneath.

---

## Reading Paths

| Path | Start here | Then read |
|---|---|---|
| **Concepts** | [[Vision]] | [[Agent-as-Feature]], [[Self-Evolution]] |
| **Architecture** | [[Architecture]] | [[Extensibility]], [[Design-Rules]], [[Architecture-Decisions]] |
| **Skills & Tools** | [[Skill-Standards]] | [[MCP-Tools]], [[Self-Developing-Integrations]], [[Plugin-System]] |
| **Infrastructure** | [[Control-Plane]] | [[WebSocket-Protocol]], [[Configuration-Schemas]], [[Database-Schema]] |
| **Reference** | [[Glossary]] | [[Technology-Stack]], [[Testing-Standards]] |

---

## All Pages

| Section | Pages |
|---|---|
| **Navigation** | [[Home]], [[_Sidebar]] |
| **Concepts** | [[Vision]], [[Agent-as-Feature]], [[Self-Evolution]] |
| **Architecture** | [[Architecture]], [[Extensibility]], [[Design-Rules]], [[Architecture-Decisions]] |
| **Skills & Tools** | [[Skill-Standards]], [[MCP-Tools]], [[Self-Developing-Integrations]], [[Plugin-System]] |
| **Infrastructure** | [[Control-Plane]], [[WebSocket-Protocol]], [[Configuration-Schemas]], [[Database-Schema]] |
| **Reference** | [[Testing-Standards]], [[Glossary]], [[Technology-Stack]] |
