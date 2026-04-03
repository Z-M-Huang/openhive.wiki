# Skill Repository

The skill repository enables teams to discover and adopt existing skills from the Vercel skills ecosystem rather than creating every skill from scratch. When a user requests a new capability, the agent searches for matching skills, presents options with trust signals, and tailors the best match to OpenHive's format and the user's specific needs.

> This page covers the skill repository and adoption flow. For skill file format and usage, see [[Skills]]. For the architectural decision, see [[Architecture-Decisions#ADR-26]].

---

## Overview

When a user requests a new skill or trigger, the agent follows a search-first approach: fully understand what the user wants, then search the Vercel skills ecosystem (skills.sh) for matching skills. If a match scores 60% or higher, the agent downloads the SKILL.md file, tailors it to OpenHive's skill format and the user's specific requirements, and writes it locally. If no match reaches the 60% threshold, the agent creates the skill from scratch. In either case, the skill is pre-assumed to work and then verified through testing.

---

## The Vercel Skills Ecosystem

The Vercel skills ecosystem centers on [skills.sh](https://skills.sh), a central registry hosting 269+ skills with 91K+ installs across the community.

**Format.** Each skill is a single `SKILL.md` file with YAML frontmatter containing `name` and `description` fields, followed by a markdown body with the skill's guidelines and procedures.

**Contributors.** The ecosystem includes skills from major publishers:
- **vercel-labs** -- official Vercel Labs skills
- **anthropics** -- Anthropic-published skills
- **Community** -- independent contributors and organizations

**Cross-agent compatibility.** Skills on skills.sh are designed to work across 40+ coding agents including Claude Code, Cursor, Copilot, Windsurf, and others. The simple SKILL.md format makes skills portable across agent platforms.

**OpenHive's role.** OpenHive joins this ecosystem as a consumer. The agent searches skills.sh for relevant skills, downloads them, and converts them to OpenHive's richer skill format during the tailoring step.

---

## Repository Sources

Repository sources are pre-defined in the container image, following the same immutability model as `/app/system-rules/`. The admin controls what sources agents can access.

| Source | Type | Description |
|--------|------|-------------|
| skills.sh search API | Primary | Full-text search across the entire Vercel skills registry |
| `vercel-labs/agent-skills` | Curated | Official Vercel Labs skill collection |
| `anthropics/skills` | Curated | Anthropic-published skills |

Sources are **not user-configurable**. Changing the source list requires a container rebuild, ensuring the same trust boundary as system rules. This prevents individual teams or users from pointing the agent at untrusted skill repositories.

---

## Trust Signals

Trust signals are derived from ecosystem data and presented to the user when showing search results. No custom trust tier system is needed -- the ecosystem's own metrics serve as quality indicators.

| Signal | How Used | Example |
|--------|----------|---------|
| Install count | Higher installs = more battle-tested | 787K installs (find-skills) = highly trusted |
| Source reputation | Known publishers = verified quality | vercel-labs, anthropics = high trust |
| GitHub stars | Community validation and interest | 1K+ stars = established project |
| Recency | Last update date indicates maintenance | Updated within 6 months = actively maintained |

The LLM presents these signals when showing matches so the user can make an informed decision:

> "Found 'frontend-design' from Anthropic (222K installs). Shall I adapt this?"

---

## Format Conversion

Skills from the Vercel ecosystem use a different format than OpenHive skills. The LLM handles conversion during the tailoring step -- it reads the Vercel SKILL.md content as reference material and generates an OpenHive-format skill adapted to the user's needs. No automated format converter is needed.

**Vercel SKILL.md format (source):**

```markdown
---
name: frontend-design
description: Create production-grade frontend interfaces
---
# Frontend Design
Guidelines for creating distinctive UIs...
```

**OpenHive skill format (target):**

```markdown
# Skill: Frontend Design
## Purpose
Create production-grade frontend interfaces adapted for [user's context]
## Steps
1. [Extracted and adapted from Vercel skill content]
2. [Tailored to user's specific requirements]
## Inputs
- [Derived from skill content + user context]
## Outputs
- [Derived from skill content + user context]
## Error Handling
- [Added by LLM based on skill domain]
```

The Vercel format is intentionally simple (name, description, and freeform markdown), while OpenHive's format is structured (Purpose, Steps, Inputs, Outputs, Error Handling). The LLM bridges this gap by extracting procedures from the source content and organizing them into OpenHive's structured sections, while also adapting the content to the user's team context, tech stack, and specific requirements.

---

## `search_skill_repository` Tool

```
search_skill_repository(query, filters?)
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Natural language description of the desired capability |
| `filters.source` | string | No | Filter by source repository (e.g., `"anthropics"`) |
| `filters.min_installs` | number | No | Minimum install count threshold |

**Returns:** Array of matches, each containing:

```json
{
  "name": "frontend-design",
  "description": "Create production-grade frontend interfaces",
  "source": "anthropics/skills",
  "installs": 222000,
  "match_score": 0.78,
  "skill_url": "https://github.com/anthropics/skills/blob/main/frontend-design/SKILL.md"
}
```

**Behavior:**
- Only results with match score >= 60% are returned
- Read-only -- no side effects, no writes
- Queries the skills.sh search API
- Falls back gracefully if skills.sh is unreachable (returns empty array, logs warning)

See [[Organization-Tools#skill-repo-tool.ts]] for tool registration and guardrails.

---

## Skill Adoption Flow

The full adoption flow from user request to tested skill:

1. **Understand intent** -- The LLM fully grasps what the user needs before searching
2. **Search** -- The LLM calls `search_skill_repository("API health monitoring")`
3. **Evaluate** -- Discard results below 60% match. Present remaining to user with install counts, source, and match score
4. **User decides** -- User picks a match, or says "create from scratch"
5. **Download** -- Tool fetches the full SKILL.md content from the GitHub source
6. **Tailor** -- LLM reads the Vercel SKILL.md, converts to OpenHive format, adapts to user's specific requirements (endpoints, thresholds, error handling, team context)
7. **Write** -- LLM writes the adapted skill to `.run/teams/{name}/skills/{skill}.md`
8. **Pre-assume works** -- Skill is immediately usable
9. **Test** -- For triggers: `create_trigger` then `test_trigger` then `enable_trigger`. For standalone skills: invoke on a sample task

```mermaid
flowchart TD
    A[User requests skill] --> B[Understand intent]
    B --> C[search_skill_repository]
    C --> D{Results >= 60%?}
    D -->|Yes| E[Present matches with trust signals]
    E --> F{User picks match?}
    F -->|Yes| G[Download SKILL.md]
    G --> H[Tailor to OpenHive format + user needs]
    H --> I[Write to skills/]
    I --> J[Pre-assume works]
    J --> K[Test]
    D -->|No| L[Create from scratch]
    F -->|No, create from scratch| L
    L --> I
```

**No match path:** When no results meet the 60% threshold, the agent creates the skill from scratch per [[Skills#Initial Skill Creation (Bootstrap)]].

---

## Graceful Degradation

If skills.sh is unreachable (network issues, downtime, timeout), the agent:

1. Logs a warning noting the repository is unavailable
2. Proceeds to create the skill from scratch
3. Never blocks or fails the user's request due to repository unavailability

The skill repository is an optimization, not a dependency. The agent can always fall back to creating skills from its own knowledge of the user's requirements.

---

## Security Model

The skill repository follows these security boundaries:

- **Sources are pre-defined in the container.** Administrators control which repositories agents can search. Users and teams cannot add arbitrary sources.
- **Trust signals are visible to the user.** Install counts, source reputation, and other signals are presented transparently so users can evaluate skill quality.
- **User confirms before adoption.** The agent always presents matches and waits for user approval before downloading and tailoring. No skill is adopted without explicit user consent.
- **LLM reads content as reference.** The downloaded SKILL.md is read by the LLM as reference material -- the same trust boundary as any other markdown the LLM processes. The skill content influences the generated output but is not executed directly.
- **No executable code distribution.** Skills are markdown procedures (instructions for the LLM), not executable scripts or binaries. The repository distributes guidance, not code.
