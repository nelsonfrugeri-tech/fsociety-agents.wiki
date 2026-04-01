# Memory System

<div align="center">

**A Two-Tier Architecture for Multi-Agent Collaborative Memory**

*Version 0.3.0 — Design Specification*

---

[Home](Home) | [Architecture Overview](Architecture-Overview) | **Memory System** | [Message System](Message-System) | [Semantic Router](Semantic-Router)

---

</div>

## Abstract

This document describes the memory architecture for the Bike Shop multi-agent platform. The system implements a **two-tier model**: a short-term layer backed by Redis for conversation buffers and routing decisions, and a long-term layer backed by Mem0 (Qdrant + Ollama) for durable semantic knowledge. Memories are scoped across three levels — **team**, **project**, and **agent** — enabling both shared collaboration and specialized recall. A cron-based summarization process ensures that no information is permanently lost when short-term entries expire.

---

## Table of Contents

1. [Motivation](#1-motivation)
2. [Architecture Overview](#2-architecture-overview)
3. [Short-Term Memory (Redis)](#3-short-term-memory-redis)
4. [Long-Term Memory (Mem0/Qdrant)](#4-long-term-memory-mem0qdrant)
5. [Memory Scoping Model](#5-memory-scoping-model)
6. [Selective Extraction](#6-selective-extraction)
7. [TTL Summarization (Cron)](#7-ttl-summarization-cron)
8. [Retrieval Flow](#8-retrieval-flow)
9. [Data Models](#9-data-models)
10. [Migration from v0.2.0](#10-migration-from-v020)
11. [References](#11-references)

---

## 1. Motivation

### 1.1 Problems with the Current System (v0.2.0)

The existing implementation stores **every message exchange** into a shared Mem0 pool with a single `user_id="bike-shop"`. This approach has four fundamental limitations:

| Problem | Impact |
|---------|--------|
| **Indiscriminate storage** | Trivial exchanges ("I'm here!", "ok") pollute the vector store, degrading retrieval quality |
| **No short-term buffer** | Context comes exclusively from Slack thread history + semantic search. Recent cross-thread context is invisible |
| **Single shared pool** | All three agents read and write to the same memory space. An architect's system design decisions compete with a developer's implementation details during retrieval |
| **No episodic memory** | The system cannot answer "what happened last time we tried X?" or "what did agent Y decide on task Z?" |

### 1.2 Design Goals

The v0.3.0 memory system must satisfy the following requirements:

1. **Tiered storage** — fast ephemeral buffer (Redis) + durable semantic store (Mem0)
2. **Scoped access** — team-wide, project-specific, and agent-private memories
3. **Selective extraction** — only facts, decisions, and outcomes enter long-term memory
4. **Zero information loss** — short-term entries are summarized before TTL expiration
5. **Full traceability** — every message records which agent and model the router selected
6. **Low latency** — retrieval must not add perceptible delay to agent responses

---

## 2. Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        SHORT-TERM LAYER                          │
│                          (Redis)                                 │
│                                                                  │
│  Per-thread conversation buffers     Per-agent recent activity   │
│  Route decisions (agent + model)     TTL: 24 hours               │
│                                                                  │
│  Access: exact key lookup            Eviction: TTL + summarize   │
└──────────────────────┬───────────────────────────────────────────┘
                       │
                       │  Cron: summarize before TTL expiry
                       │  (Haiku extracts key points → Mem0)
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                        LONG-TERM LAYER                           │
│                      (Mem0 / Qdrant)                             │
│                                                                  │
│  ┌─────────────┐   ┌──────────────────┐   ┌──────────────────┐  │
│  │    TEAM     │   │     PROJECT      │   │      AGENT       │  │
│  │   Memory    │   │     Memory       │   │     Memory       │  │
│  │             │   │                  │   │                  │  │
│  │ Preferences │   │ Stack decisions  │   │ Implementation   │  │
│  │ Procedures  │   │ Conventions      │   │ decisions        │  │
│  │ Global      │   │ Repo context     │   │ Task outcomes    │  │
│  │ learnings   │   │ Architecture     │   │ Errors & fixes   │  │
│  └─────────────┘   └──────────────────┘   └──────────────────┘  │
│                                                                  │
│  Access: semantic similarity search    Retention: permanent      │
│  Embeddings: nomic-embed-text (Ollama)                           │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Short-Term Memory (Redis)

### 3.1 Purpose

Redis serves as the **ephemeral context layer**. It provides fast, structured access to recent conversation history without the latency of vector similarity search. Every agent interaction — including routing decisions — is buffered here.

### 3.2 Key Schema

All keys follow a hierarchical namespace pattern:

```
bike-shop:{agent}:{project}:{channel}:{thread_ts}
```

| Segment | Description | Example |
|---------|-------------|---------|
| `bike-shop` | Global prefix (namespace isolation) | `bike-shop` |
| `{agent}` | Agent key (lowercase, hyphenated) | `elliot`, `mr-robot`, `tyrell` |
| `{project}` | Active project identifier | `market-analysis` |
| `{channel}` | Slack channel ID | `C0APD9JNE10` |
| `{thread_ts}` | Slack thread timestamp | `1774992784.411319` |

**Example full key:**
```
bike-shop:elliot:market-analysis:C0APD9JNE10:1774992784.411319
```

### 3.3 Secondary Index

A per-agent activity index tracks recent messages across all threads:

```
bike-shop:{agent}:{project}:recent
```

This stores the **last 10 messages** globally for the agent within a project, regardless of channel or thread. It enables cross-thread awareness: "What was Elliot working on recently?"

### 3.4 Entry Schema

Each entry in a Redis list represents one message in the conversation:

```json
{
  "role": "user | agent",
  "author": "Nelson Frugeri, Jr",
  "content": "the full message text",
  "ts": "1774992784.411319",
  "route": {
    "agent": "dev-py",
    "model": "claude-opus-4-20250514",
    "model_name": "opus",
    "reason": "complex architecture decision requiring deep analysis"
  }
}
```

> **Note:** The `route` field is present only on entries where the Semantic Router was invoked. It records which expert agent was selected and which model tier was chosen, providing full traceability of routing decisions within the conversation buffer.

### 3.5 Operations

| Operation | Redis Command | Description |
|-----------|--------------|-------------|
| **Push message** | `LPUSH key entry` | Add new message to head of list |
| **Trim buffer** | `LTRIM key 0 N-1` | Keep only last N messages (default: 20) |
| **Read thread** | `LRANGE key 0 -1` | Get all messages in thread buffer |
| **Read recent** | `LRANGE recent_key 0 9` | Get last 10 messages across threads |
| **Set TTL** | `EXPIRE key 86400` | 24-hour expiration |
| **Mark summarized** | `HSET meta:{key} summarized 1` | Prevent double summarization |

### 3.6 TTL Policy

| Key Type | TTL | Rationale |
|----------|-----|-----------|
| Thread buffer | 24 hours | Active conversations rarely span more than a workday |
| Recent activity | 24 hours | Cross-thread context is most valuable when fresh |
| Meta flags | 48 hours | Must outlive the key it references |

---

## 4. Long-Term Memory (Mem0/Qdrant)

### 4.1 Purpose

The long-term layer stores **durable semantic knowledge** that persists across sessions, threads, and restarts. Unlike the short-term buffer which stores raw messages, long-term memory contains **extracted facts, decisions, and outcomes** — curated information that improves agent performance over time.

### 4.2 Infrastructure

| Component | Role | Configuration |
|-----------|------|---------------|
| **Qdrant** | Vector database | `localhost:6333`, collection per scope |
| **Ollama** | Local embedding generation | `nomic-embed-text` model, 768 dimensions |
| **Mem0** | Extraction + storage orchestration | Wraps Qdrant + Ollama with fact extraction |
| **Claude Haiku** | Intelligent extraction (optional) | Extracts structured facts from raw conversations |

### 4.3 Memory Types

| Type | Description | Example |
|------|-------------|---------|
| `decision` | A technical or product choice with rationale | "Chose Next.js 15 over Remix for SSR + React Server Components support" |
| `fact` | A verified piece of project or domain knowledge | "Yahoo Finance API rate limit is 2000 req/day on free tier" |
| `preference` | A stated preference from the project lead | "Always use pt-BR for Slack conversations, English for code" |
| `procedure` | A reusable process or workflow | "To deploy: create tag, push, GitHub Action builds and deploys" |
| `outcome` | The result of a completed task | "Auth implementation complete: NextAuth v5 + JWT, took 3 sessions" |
| `summary` | Compressed thread history from TTL eviction | "Thread discussed dashboard layout, decided on 3-panel grid with sidebar" |

---

## 5. Memory Scoping Model

### 5.1 Three Scopes

The scoping model separates memories into three levels of visibility:

```
┌─────────────────────────────────────────────────────────┐
│                    TEAM SCOPE                            │
│              user_id = "team"                            │
│                                                          │
│  Visible to: ALL agents, ALL projects                    │
│  Contains:   Leader preferences, global procedures,      │
│              cross-project learnings, team conventions    │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │              PROJECT SCOPE                         │  │
│  │        user_id = "team:{project}"                  │  │
│  │                                                    │  │
│  │  Visible to: ALL agents within this project        │  │
│  │  Contains:   Stack decisions, architecture,        │  │
│  │              conventions, repo-specific context     │  │
│  │                                                    │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │            AGENT SCOPE                       │  │  │
│  │  │     user_id = "{agent}:{project}"            │  │  │
│  │  │                                              │  │  │
│  │  │  Visible to: THIS agent only                 │  │  │
│  │  │  Contains:   Implementation decisions,       │  │  │
│  │  │              task outcomes, errors & fixes,   │  │  │
│  │  │              coding patterns used             │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 5.2 Scope Assignment Rules

| Signal | Scope | Rationale |
|--------|-------|-----------|
| Leader states a preference | `team` | Applies to all agents and projects |
| Team agrees on a procedure | `team` | Global convention |
| A technology is chosen for a project | `team:{project}` | Project-specific but all agents need to know |
| An API contract is defined | `team:{project}` | Shared project knowledge |
| Agent makes an implementation choice | `{agent}:{project}` | Only relevant to that agent's future work |
| Agent encounters and solves an error | `{agent}:{project}` | Agent-specific troubleshooting |
| A task is completed with a specific outcome | `{agent}:{project}` | Episodic memory of the agent |

### 5.3 Concrete Examples

| Memory Content | `user_id` | `type` |
|---------------|-----------|--------|
| "Nelson prefers conventional commits with scope" | `team` | `preference` |
| "All PRs require CHANGELOG update before merge" | `team` | `procedure` |
| "market-analysis uses Next.js 15 + Tailwind v4 + shadcn/ui" | `team:market-analysis` | `decision` |
| "Yahoo Finance API requires `yfinance==0.2.40`" | `team:market-analysis` | `fact` |
| "Elliot implemented auth with NextAuth v5 using JWT strategy" | `elliot:market-analysis` | `outcome` |
| "Mr. Robot rejected microservices, chose modular monolith" | `mr-robot:market-analysis` | `decision` |
| "Tyrell created 12 user stories for dashboard MVP" | `tyrell:market-analysis` | `outcome` |

---

## 6. Selective Extraction

### 6.1 The Problem with Storing Everything

In v0.2.0, every agent exchange is persisted verbatim. In a typical session with 50 messages, approximately:

- **5-10 messages** contain decisions, facts, or outcomes worth preserving
- **10-15 messages** are coordination ("I'm here", "ok", "let me check")
- **25-35 messages** are intermediate reasoning that is valuable in-context but redundant long-term

Storing everything creates a **low signal-to-noise ratio** in the vector store, causing retrieval to surface irrelevant old messages instead of critical decisions.

### 6.2 Extraction Strategy

After each agent response, a lightweight **extraction prompt** (Claude Haiku, ~100 tokens) evaluates whether the exchange contains memory-worthy content:

```
Given this exchange between a user and an AI agent:

User: {user_message}
Agent ({agent_name}): {agent_response}
Project: {project_id}

Extract ONLY if the exchange contains:
1. A technical decision (and who made it)
2. A new fact about the project
3. A stated preference from the project lead
4. A completed task outcome
5. A procedure or workflow definition

For each extracted memory, classify:
- scope: "team" (global) | "project" (project-specific) | "agent" (agent-private)
- type: "decision" | "fact" | "preference" | "procedure" | "outcome"

If nothing is worth extracting, return: {"memories": []}

Return JSON:
{
  "memories": [
    {
      "content": "concise, self-contained statement of the memory",
      "scope": "team | project | agent",
      "type": "decision | fact | preference | procedure | outcome"
    }
  ]
}
```

### 6.3 Scope Resolution

The extraction prompt returns a scope label. The system maps it to a `user_id`:

| Scope Label | `user_id` | Collection |
|-------------|-----------|------------|
| `team` | `"team"` | `bike-shop-memory` |
| `project` | `"team:{project_id}"` | `bike-shop-memory` |
| `agent` | `"{agent_key}:{project_id}"` | `bike-shop-memory` |

### 6.4 Cost Analysis

| Metric | v0.2.0 (store all) | v0.3.0 (selective) |
|--------|-------------------|-------------------|
| Haiku calls per message | 0 | 1 (~100 tokens) |
| Memories stored per session | ~50 (all messages) | ~5-10 (facts only) |
| Retrieval precision | Low (noise) | High (curated) |
| Monthly embedding cost | High | ~80% reduction |

The additional Haiku call per message is offset by dramatically reduced embedding and storage costs, and more importantly, by significantly improved retrieval quality.

---

## 7. TTL Summarization (Cron)

### 7.1 Principle: Nothing Is Lost

When Redis keys approach their TTL expiration, a scheduled job reads the conversation buffer, generates a summary, and persists it to long-term memory. This ensures that even ephemeral conversations leave a durable trace.

### 7.2 Cron Process

```
┌────────────────────────────────────────────────────────┐
│  Cron Job: every 60 minutes                            │
│                                                        │
│  1. SCAN for keys matching bike-shop:*:*:*:*           │
│     with TTL < 2 hours                                 │
│                                                        │
│  2. For each key:                                      │
│     a. Check meta:{key} → skip if already summarized   │
│     b. LRANGE key 0 -1 → read all messages             │
│     c. Call Haiku with summarization prompt             │
│     d. Store summary in Mem0:                          │
│        - user_id = "{agent}:{project}"                 │
│        - type = "summary"                              │
│        - metadata: channel, thread_ts, participants,   │
│                    message_count, date                  │
│     e. HSET meta:{key} summarized 1                    │
│                                                        │
│  3. Let Redis expire keys naturally                    │
└────────────────────────────────────────────────────────┘
```

### 7.3 Summarization Prompt

```
Summarize this conversation thread between AI agents and their project lead.
Focus on: decisions made, tasks assigned, outcomes reached, blockers identified.
Ignore: greetings, acknowledgments, routine coordination.

Thread ({message_count} messages, {date}):
{messages}

Return a concise summary (2-5 sentences) capturing the essential context
that would be valuable if this conversation is referenced months later.
```

### 7.4 Summary Entry in Mem0

```json
{
  "content": "Thread discussed migrating market-analysis from report to dashboard. Decided on Next.js 15 + shadcn/ui. Tyrell assigned to create GitHub tag for v0.2.0-report and close existing issues. Mr. Robot to design component architecture.",
  "user_id": "tyrell:market-analysis",
  "metadata": {
    "type": "summary",
    "channel": "C0APD9JNE10",
    "thread_ts": "1774992784.411319",
    "participants": ["Nelson", "Mr. Robot", "Elliot", "Tyrell"],
    "message_count": 15,
    "date": "2026-03-31",
    "source": "ttl-summarization"
  }
}
```

---

## 8. Retrieval Flow

### 8.1 Before Each Agent Response

When a message arrives and an agent prepares to respond, the system retrieves context from both memory tiers in parallel:

```
Incoming message
       │
       ├──── Redis (parallel) ─────────────────────────────────┐
       │     GET bike-shop:{agent}:{project}:{channel}:{thread} │
       │     → Last 20 messages in this thread                  │
       │                                                        │
       │     GET bike-shop:{agent}:{project}:recent             │
       │     → Last 10 messages across all threads              │
       │                                                        │
       ├──── Mem0 (parallel, 3 queries) ───────────────────────┤
       │     search(query, user_id="{agent}:{project}", limit=5)│
       │     → Agent's own memories for this project            │
       │                                                        │
       │     search(query, user_id="team:{project}", limit=5)   │
       │     → Shared project context                           │
       │                                                        │
       │     search(query, user_id="team", limit=3)             │
       │     → Global team preferences and procedures           │
       │                                                        │
       └──── Assemble prompt ──────────────────────────────────┘
              │
              ▼
       system_prompt
       + team memories (preferences, procedures)
       + project memories (stack, conventions)
       + agent memories (past decisions, outcomes)
       + short-term thread context (Redis)
       + short-term recent activity (Redis)
       + new message
```

### 8.2 Retrieval Budget

To prevent context overload, each retrieval has a strict budget:

| Source | Max Items | Rationale |
|--------|-----------|-----------|
| Thread buffer (Redis) | 20 messages | Full recent thread context |
| Recent activity (Redis) | 10 messages | Cross-thread awareness |
| Agent memory (Mem0) | 5 results | Most relevant personal context |
| Project memory (Mem0) | 5 results | Project-specific knowledge |
| Team memory (Mem0) | 3 results | Stable, rarely changing |

**Total retrieval budget: ~43 items maximum.**

---

## 9. Data Models

### 9.1 Redis Entry

```python
@dataclass
class RedisMessageEntry:
    role: Literal["user", "agent"]
    author: str                          # Human name or agent name
    content: str                         # Full message text
    ts: str                              # Slack timestamp
    route: RouteDecision | None = None   # Present when router was invoked

@dataclass
class RouteDecision:
    agent: str | None      # Selected expert (e.g., "dev-py") or None for direct
    model: str             # Full model ID (e.g., "claude-opus-4-20250514")
    model_name: str        # Tier name (e.g., "opus", "sonnet", "haiku")
    reason: str            # Router's classification rationale
```

### 9.2 Mem0 Memory Entry

```python
@dataclass
class MemoryEntry:
    content: str           # Self-contained fact, decision, or summary
    user_id: str           # Scope: "team", "team:{project}", "{agent}:{project}"
    metadata: dict         # Structured metadata

# Metadata schema:
{
    "type": "decision | fact | preference | procedure | outcome | summary",
    "agent": "mr-robot | elliot | tyrell",
    "project": "market-analysis",
    "source": "extraction | ttl-summarization | manual",
    "date": "2026-03-31"
}
```

---

## 10. Migration from v0.2.0

### 10.1 Breaking Changes

| Component | v0.2.0 | v0.3.0 |
|-----------|--------|--------|
| `MemoryAgent.__init__` | `project_id` only | `project_id` + `agent_key` + Redis config |
| `MemoryAgent.observe` | Stores raw exchange | Runs selective extraction |
| `MemoryAgent.recall` | Single Mem0 search | 3 Mem0 searches (agent + project + team) + 2 Redis lookups |
| `user_id` in Mem0 | `"bike-shop"` | `"team"`, `"team:{project}"`, `"{agent}:{project}"` |
| Dependencies | Mem0 only | Mem0 + Redis |

### 10.2 Migration Steps

1. **Add Redis dependency** — `redis==5.2.1` in `pyproject.toml`
2. **Docker Compose** — add Redis service alongside Qdrant + Ollama
3. **Refactor `MemoryAgent`** — implement two-tier retrieval and selective extraction
4. **Re-scope existing memories** — migrate `user_id="bike-shop"` entries to appropriate scopes
5. **Add cron job** — TTL summarization process
6. **Update `SlackAgentHandler`** — pass `agent_key` to `MemoryAgent`, push to Redis on each message

---

## 11. References

| Source | Description |
|--------|-------------|
| Mem0 Documentation | Memory layer with automatic fact extraction, graph memory, and scoped storage |
| LangGraph Memory | State-centric checkpointing with typed state objects |
| CrewAI Memory | Crew-level shared memory with short-term, long-term, and entity memory |
| Letta (MemGPT) | Tiered self-editing memory: core, archival, and recall |
| Redis Data Structures | Lists for message buffers, hashes for metadata, TTL for automatic eviction |

---

<div align="center">

*This document is the authoritative specification for the Bike Shop memory system.*
*All implementation must conform to the models and flows described here.*

[Home](Home) | [Architecture Overview](Architecture-Overview) | [Message System](Message-System) | [Semantic Router](Semantic-Router)

</div>
