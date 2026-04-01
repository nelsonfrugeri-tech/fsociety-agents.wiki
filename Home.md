# Bike Shop — Technical Wiki

<div align="center">

**Multi-Agent Collaboration Platform**

*A production system where autonomous AI agents collaborate as a team,*
*communicate via Slack, and share persistent semantic memory.*

---

[Architecture Overview](Architecture-Overview) | [Memory System](Memory-System) | [Message System](Message-System) | [Semantic Router](Semantic-Router) | [Agent Personas](Agent-Personas)

---

</div>

## About This Wiki

This wiki serves as the **definitive technical reference** for the Bike Shop platform. Each page is written with academic rigor — detailed, self-contained, and precisely structured — while remaining accessible to both human engineers and AI agents consuming this documentation as context.

## System Overview

Bike Shop is a multi-agent platform where three specialized AI agents — **Mr. Robot** (Architect), **Elliot Alderson** (Developer), and **Tyrell Wellick** (Tech PM) — operate as Slack bots, collaborating on software projects under human supervision.

```
                                  ┌─────────────┐
                                  │    Slack     │
                                  │   Channels   │
                                  └──────┬───────┘
                                         │
                              ┌──────────▼──────────┐
                              │   Socket Mode (3x)   │
                              │  app_mention + DM     │
                              └──────────┬───────────┘
                                         │
                    ┌────────────────────┬┴────────────────────┐
                    │                    │                      │
             ┌──────▼──────┐     ┌──────▼──────┐       ┌──────▼──────┐
             │  Mr. Robot   │     │   Elliot    │       │   Tyrell    │
             │  (Architect) │     │   (Dev)     │       │   (Tech PM) │
             └──────┬───────┘     └──────┬──────┘       └──────┬──────┘
                    │                    │                      │
                    └────────────────────┼──────────────────────┘
                                         │
                              ┌──────────▼──────────┐
                              │   Semantic Router    │
                              │   (Haiku classifier) │
                              └──────────┬───────────┘
                                         │
                         ┌───────────────┼───────────────┐
                         │               │               │
                  ┌──────▼─────┐  ┌──────▼─────┐  ┌─────▼──────┐
                  │   Memory   │  │   Claude    │  │ Langfuse   │
                  │   System   │  │   CLI       │  │ Tracing    │
                  │ Redis+Mem0 │  │ opus/sonnet │  │            │
                  └────────────┘  └────────────┘  └────────────┘
```

## Pages

| Page | Description |
|------|-------------|
| **[Architecture Overview](Architecture-Overview)** | High-level system design, component interactions, data flow |
| **[Memory System](Memory-System)** | Two-tier memory architecture: short-term (Redis) + long-term (Mem0/Qdrant). Scoping, extraction, TTL summarization |
| **[Message System](Message-System)** | Slack integration, message lifecycle, agent-to-agent limits, threading model |
| **[Semantic Router](Semantic-Router)** | Dynamic expert discovery, model selection, task classification |
| **[Agent Personas](Agent-Personas)** | Mr. Robot, Elliot Alderson, Tyrell Wellick — roles, capabilities, system prompts |

## Key Design Principles

1. **Agents are autonomous but supervised** — they make decisions independently, but the project lead validates at key checkpoints
2. **Memory is tiered** — fast ephemeral context in Redis, durable knowledge in Qdrant via Mem0
3. **Routing is dynamic** — the Semantic Router discovers experts at boot and classifies tasks by complexity
4. **Nothing is lost** — short-term memory is summarized before expiration, ensuring zero context loss
5. **Agents collaborate, not compete** — shared project memory enables coordination; per-agent memory preserves specialization

---

<div align="center">

*Built on [Claude Code](https://docs.anthropic.com/en/docs/claude-code) · Powered by Anthropic Claude*

</div>
