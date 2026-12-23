# Debug And Dragons (Debug & Dragons) 🐉🎲

> **Trace the magic. Master the quest.**

**English** · [Español](README.es.md)

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph%20Multi--Agent-FF6F00?style=for-the-badge)](https://www.langchain.com/langgraph)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Status](https://img.shields.io/badge/Status-Active%20Quest%20%2F%20Showcase-success?style=for-the-badge)](#the-quest)

> **A tabletop RPG played by AI agents — with a transparent DM screen.**
> Watch a Dungeon Master, a party of adventurers, and scheming NPCs run a live campaign, while you peek under the hood at every dice roll, secret thought, and state change in real time.

---

> 🎲 **Heads up:** This public repo is the **showcase and blueprint** for Debug And Dragons. It lays out the core ideas, rules of the world, event format, and tech stack behind the game engine and live inspector.

---

## The Quest

Ask a single chatbot to run a D&D campaign and things go sideways fast. It forgets who has the sword, invents dice rolls out of thin air (always suspiciously heroic), accidentally reads the villain's secret diary out loud, and leaves you wondering *why* the tavern keeper suddenly attacked you.

**Debug And Dragons** flips the script. Instead of one giant prompt pretending to be the whole table, **every seat at the table is its own AI agent** — the Game Master, each adventurer, and every NPC — with their own character sheet, inventory, hidden goals, and strict permission to only touch their own dice.

Think of it as **part live RPG session, part DevTools console**. You get the story on one side, and the X-ray vision behind the DM screen on the other:

1. **No more mystery box:** Follow the adventure *and* peek at why each agent made its move, which tools it called, and how long it took to think.
2. **Real dice, no fudging:** LLMs are terrible at math and worse at resisting a good story. They never roll dice or count hit points in their head — a real dice engine handles every roll and keeps the receipts.
3. **Time-travel save scumming:** Every change in the world (lost HP, looted gold, unlocked secret doors) is saved as a tiny, reversible diff. You can rewind the whole campaign to turn zero and replay it beat for beat.

---

## 📜 The Five House Rules

Every campaign in **Debug And Dragons** runs on five non-negotiable house rules:

```mermaid
flowchart TD
    subgraph MultiAgentEngine["The Table (Multi-Agent Party)"]
        GM["Game Master Agent\n(World Secrets & Rules)"]
        PC["Adventurer Agents\n(Character Sheets & Hidden Goals)"]
        NPC["NPC Agents\n(Shopkeepers, Villains & Chaos)"]
    end

    subgraph DeterministicCore["The Dice Tray (Zero Cheating)"]
        DICE["Real Dice & Rules Engine\n(d20 + Saved Seeds)"]
        DIFF["World Ledger\n(Undo-Friendly JSON Diffs)"]
    end

    subgraph ObservabilityStream["Live Feed"]
        STREAM["Event Stream (SSE / WebSockets)\nStory + Backstage"]
    end

    subgraph FrontendApp["Spectator Console (React 19)"]
        NARRATIVE["Tavern View\n(Pure In-Character Story)"]
        TELEMETRY["Behind the DM Screen\n(Thoughts, Rolls, Diffs & Metrics)"]
    end

    GM -->|Roll Check| DICE
    PC -->|I Try To...| GM
    NPC -->|Reaction| GM
    DICE -->|Actual Result| GM
    GM -->|Update World| DIFF
    GM -->|Broadcast Turn| STREAM
    STREAM -->|Public Story| NARRATIVE
    STREAM -->|Backstage X-Ray| TELEMETRY
```

### 1. Front of House vs. Behind the DM Screen

Every turn splits cleanly into two streams:

* **Public Narrative:** Pure roleplay — dialogue, descriptions, and drama. Zero leaked prompts, zero raw JSON, zero immersion broken.
* **Private Telemetry:** The backstage pass for devs, nerds, and curious spectators — the agent's reasoning, tool calls, exact dice math (`rolls`, `modifier`, `total`), world changes, tokens, and latency.

### 2. No Fudged Rolls

LLMs never do dice math, track hit points (HP), or count gold pieces in their head. Every check goes through real, deterministic tools (`rules.check`, `d20`) that log the seed, the formula, and the outcome. Rolled a Nat 1? Tough luck — the goblin bites back.

### 3. Every Turn Is a Save Point

World state doesn't just vanish into memory. Every change is logged as a small, explicit JSON diff (`path`, `op`, `value`, `previousValue`). That means:

* Scrub back and forth through the session like a replay timeline.
* Re-run a whole campaign from turn zero and get the exact same story state.
* Keep an append-only chronicle of every glorious win and terrible decision.

### 4. Fog of War (No Metagaming!)

Each agent only sees what its character *should* see. The rogue knows their lockpicks, their HP, and their secret grudge — not the monster's stat block, not the trap under the rug, and definitely not the GM's plot twist until it happens.

### 5. Drop In at Any Time

The turn loop (built with **LangGraph**) can pause cleanly between turns. A human can jump right in — hijack a player character, take over the Game Master chair, or drop a sudden dragon into a quiet tavern just to see what happens.

---

## 📦 Anatomy of a Turn

Every turn sent to the live console follows this clean event contract (validated with Pydantic v2):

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

## 🎒 The Party Gear (Tech Stack)

| Slot | Tool | What It Does |
| :--- | :--- | :--- |
| **Game Engine** | **Python 3.12+ / FastAPI** | Runs the live backend and streams every turn in real time (SSE / WebSockets). |
| **Character Sheet Guard** | **Pydantic v2** | Keeps every event, character, and tool call strictly valid — no malformed spells. |
| **Turn Master** | **LangGraph** | Runs the turn-by-turn state graph and lets humans hit pause anytime. |
| **Dice Tray** | **`d20` Library** | Parses real dice notation (`4d6kh3`, `1d20+3`), applies modifiers, and logs every roll. |
| **Campaign Tome** | **PostgreSQL 16 + `pgvector`** | Stores campaigns, immutable turn logs, and searchable world lore. |
| **Tavern Messenger** | **Redis 7+ Pub/Sub** | Broadcasts live events fast between the engine and connected spectators. |
| **Live Table UI** | **React 19 + TypeScript + Vite** | Powers the split view: immersive story feed on one side, live inspector on the other. |
| **Client State** | **Zustand** | Buffers fast-moving event streams without dragging down the UI. |
| **Look & Feel** | **Tailwind CSS + shadcn/ui** | Clean UI, collapsible telemetry drawers, and readable JSON viewers. |
| **Spell Diagnostics** | **OpenTelemetry / Langfuse** | Tracks latency, token spend, and how each turn unfolded. |

---

## 🧑‍💻 What I Built in This Design

I designed the core architecture and multi-agent blueprint for Debug And Dragons:

* **Event & Sheet Models:** Defined the typed schemas for agents, scenes, dice rolls, and live events (`DebugAndDragonsEvent`).
* **Fog-of-War Assembler (`ContextAssembler`):** Designed the boundary that keeps each agent strictly in its own lane — sharing public story while keeping GM secrets hidden.
* **Replayable World Ledger:** Modeled world updates as small, path-based JSON diffs so any session can be inspected or replayed from turn zero.
* **Dual-Stream Console:** Separated the player-facing story from the backstage inspector so you can geek out on the internals without ruining the vibe.

---

## 📬 Contact & Links

* **Author:** Nicolás Snider
* **Role:** .NET Developer & Software Engineer
* **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
* **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
* **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
