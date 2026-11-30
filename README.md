# Debug And Dragons (Debug & Dragons) 🐉🎲

> **Trace the magic. Master the quest.**

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph%20Multi--Agent-FF6F00?style=for-the-badge)](https://www.langchain.com/langgraph)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Status](https://img.shields.io/badge/Project%20Status-Active%20Architecture%20%2F%20Pitch-success?style=for-the-badge)](#executive-summary)

> **Real-time multi-agent tabletop role-playing game (TTRPG) orchestration and observability platform.**
> Ensures end-to-end traceability through strict decoupling between **public player narrative** and **private reasoning telemetry**, **100% deterministic rules and dice evaluation**, **path-addressed atomic JSON diff world state mutations**, and **human-in-the-loop (HITL)** hybrid intervention.

---

> ℹ️ **Public Architecture Pitch & Technical Case Study:** This public repository serves as an **architectural pitch, technical specification, and distributed multi-agent case study**. It documents event contracts, system invariants, and engineering foundations behind the simulation engine and real-time observability console.

---

## 📋 Executive Summary

In traditional LLM implementations, delegating dynamic interactive simulations to a single monolithic prompt inevitably leads to arithmetic hallucinations, catastrophic context leakage across participants, and opaque decision-making.

**Debug And Dragons** reimagines the tabletop role-playing game (*Tabletop RPG*) experience as a **high-concurrency distributed multi-agent event stream**. Every participant in the campaign—the Game Master, adventurers, and non-player characters (NPCs)—operates as an independent, autonomous agent with its own persistent state, hidden motivations, character sheet, and permitted deterministic tools.

The platform addresses three core challenges in the state of the art of generative AI:
1. **Reasoning Opacity:** Provides a real-time observability console synchronizing clean narrative output with technical telemetry (chain-of-thought, latency, token consumption, and tool invocations).
2. **Arithmetic Hallucination:** LLMs never compute dice probabilities, damage arithmetic, or inventory balances internally; all rules adjudication is delegated to an auditable deterministic tool sandbox.
3. **Deterministic Replay & Auditability:** Every world or character mutation is emitted as an immutable, path-addressed JSON diff, enabling *time-travel debugging*, historical state inspection, and bit-for-bit session replays starting from turn zero.

---

## 🏛️ Core Architectural Invariants

The architecture of **Debug And Dragons** is governed by five foundational invariants:

```mermaid
flowchart TD
    subgraph MultiAgentEngine["Multi-Agent Engine & Orchestration"]
        GM["Game Master Agent\n(Environment Secrets & Adjudication)"]
        PC["Adventurer Agents\n(Character Sheets & Private Goals)"]
        NPC["NPC Agents\n(Contextual Behavioral Policies)"]
    end

    subgraph DeterministicCore["Deterministic Core (Zero-Hallucination)"]
        DICE["Dice & Rules Engine\n(d20 Evaluator + Seed Logging)"]
        DIFF["State Diff Manager\n(Atomic JSON Path Mutations)"]
    end

    subgraph ObservabilityStream["Real-Time Streaming Bus"]
        STREAM["Event Bus (SSE / WebSockets)\nDual-Stream Contract"]
    end

    subgraph FrontendApp["Observability Console (React 19)"]
        NARRATIVE["Public Narrative Feed\n(Player / Spectator Experience)"]
        TELEMETRY["DevTools Telemetry Inspector\n(Reasoning, Diff Viewer, LLM Metrics)"]
    end

    GM -->|Rule / Check Query| DICE
    PC -->|Action / Intent| GM
    NPC -->|Reaction / Behavior| GM
    DICE -->|Verified Outcome| GM
    GM -->|State Mutation| DIFF
    GM -->|Emitted Event| STREAM
    STREAM -->|Public Stream| NARRATIVE
    STREAM -->|Private Stream| TELEMETRY
```

### 1. Dual-Stream Separation
Every orchestrated turn yields two independent, decoupled streams:
* **Public Narrative:** In-character prose, spoken dialogue, and sensory scene descriptions visible to players and spectators. Hardened against leaks of system prompts or raw telemetry.
* **Private Telemetry:** Deep technical context for operators, developers, and spectators: post-hoc chain-of-thought reasoning summaries, tool input/output payloads, dice evaluation breakdowns (`rolls`, `modifier`, `total`), state mutation deltas, and inference latency/token metrics.

### 2. Zero-Hallucination Deterministic Mechanics
LLMs never calculate dice odds, hit points (HP), or coin balances. All game mechanics are delegated to strictly typed Pydantic tool sandboxes (`rules.check`, `d20`), recording the exact random seed, formula expression, and result for complete mathematical reproducibility.

### 3. Path-Addressed Atomic JSON Diff Mutations
World and character states never mutate invisibly in mutable global memory. Every change is structured as an atomic delta addressed by JSON path (`path`, `op`, `value`, `previousValue`), facilitating:
* Time-travel debugging and timeline scrub navigation.
* Deterministic replay by streaming recorded historical diffs sequentially from turn zero.
* Append-only immutable database persistence.

### 4. Strict Agent Context Isolation
Each agent functions inside an isolated context boundary. An adventurer only knows their personal character sheet, current inventory, and private goals; they have zero visibility into hidden environmental flags, monster stat blocks, or the Game Master's campaign secrets until explicitly surfaced in the public narrative.

### 5. Human-in-the-Loop (HITL) Interruption
The cyclic turn orchestrator (modeled via **LangGraph**) supports checkpointing between turns. A human user can step in at any point—pausing the simulation to intervene as a player, take over the Game Master seat, or dynamically introduce custom narrative events.

---

## 📦 Event Schema Contract

Every event distributed over the WebSocket or SSE stream strictly adheres to the following Pydantic v2 contract:

```json
{
  "id": "evt_01JDJ89K2P0M9V4X7",
  "sessionId": "session-crypt-of-whispers",
  "sceneId": "scene-ashen-gate",
  "turn": 14,
  "agentId": "agent-gm",
  "agentRole": "gm",
  "eventType": "action",
  "narrative": "A silver line appears beneath the arch, tracing a hidden mechanism.",
  "telemetry": {
    "reasoning": "The rogue's Investigation check passed DC 15 (result 17). Revealing the release mechanism and mutating scene state.",
    "toolCalls": [
      {
        "tool": "rules.check",
        "input": {
          "skill": "investigation",
          "expression": "1d20+3",
          "dc": 15
        },
        "output": {
          "success": true,
          "margin": 2,
          "total": 17
        }
      }
    ],
    "dice": [
      {
        "expression": "1d20+3",
        "rolls": [14],
        "modifier": 3,
        "total": 17
      }
    ],
    "stateMutations": [
      {
        "path": "scene.discoveredMechanism",
        "op": "set",
        "value": true,
        "previousValue": false
      }
    ],
    "metrics": {
      "promptTokens": 620,
      "completionTokens": 75,
      "latencyMs": 890
    }
  },
  "createdAt": "2026-11-29T21:45:00Z"
}
```

---

## 🛠️ Technology Stack & Component Architecture

| Layer / Domain | Technology | Rationale & Responsibility |
| :--- | :--- | :--- |
| **Backend Core** | **Python 3.12+ / FastAPI** | High-performance asynchronous execution for native streaming (SSE / WebSockets) and RESTful session management endpoints. |
| **Data Validation** | **Pydantic v2** | Rust-backed ultra-fast validation and serialization for event payloads, agent configs, and tool schemas. |
| **Agent Orchestration** | **LangGraph** | Cyclic state graphs (`StateGraph`) managing turn dependencies, agent turn sequencing, and pauseable checkpoints (HITL). |
| **Rules & Dice Engine** | **`d20` Library + Sandbox** | Formal evaluation of dice notation (`4d6kh3`, `1d20+bonus`), modifier computation, and auditable roll logs. |
| **Persistence & Memory** | **PostgreSQL 16 + `pgvector`** | Relational integrity for campaigns and immutable JSONB event logs; vector similarity search over world lore and journals. |
| **Streaming / Message Broker**| **Redis 7+ Pub/Sub** | High-throughput in-memory broker broadcasting real-time events between backend workers and frontend clients. |
| **Frontend Console** | **React 19 + TypeScript + Vite** | Concurrent rendering, strict type-safety, and modular component architecture for the dual-view live dashboard. |
| **UI State Management** | **Zustand** | Lightweight client-side reactive store with high-frequency event buffering to eliminate unnecessary full-app re-renders. |
| **Design & DevTools** | **Tailwind CSS + shadcn/ui** | Accessible glassmorphic UI, collapsible telemetry drawers, and interactive JSON inspectors. |
| **LLM Observability** | **OpenTelemetry / Langfuse** | Distributed latency tracing, token cost accounting, and multi-agent execution span visualization. |

---

## 🎯 Architectural Role & Engineering Contributions

In this project, I spearheaded the core software architecture and multi-agent system design:

* **Domain Event Modeling & Validation:** Designed the Pydantic v2 model hierarchy for agents, scene states, deterministic dice records, and immutable event streaming schemas (`DebugAndDragonsEvent`).
* **Context Assembly & Isolation Boundaries (`ContextAssembler`):** Built strict context sanitization boundaries to prevent prompt leaks between agents, formatting public narrative history while injecting role-restricted GM secrets conditionally.
* **Immutable State Diff Protocol:** Established atomic, path-addressed JSON mutations to guarantee reproducible time-travel debugging, event auditing, and reactive frontend state hydration.
* **Dual-Stream Observability Design:** Defined the communication protocol separating operator telemetry from immersive narrative feeds, providing deep diagnostic transparency without degrading user immersion.

---

## 📬 Contact & References

* **Author:** Nicolás Snider
* **Role:** .NET Developer & Software Engineer
* **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
* **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
* **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
