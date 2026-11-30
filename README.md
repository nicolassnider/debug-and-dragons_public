# Debug And Dragons (Debug & Dragons) 🐉🎲

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph%20Multi--Agent-FF6F00?style=for-the-badge)](https://www.langchain.com/langgraph)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Status](https://img.shields.io/badge/Project%20Status-Active%20Architecture%20%2F%20Pitch-success?style=for-the-badge)](#resumen-ejecutivo)

> **Plataforma de orquestación y observabilidad en tiempo real para sesiones de rol de mesa (TTRPG) impulsadas por sistemas multi-agente.**
> Garantiza trazabilidad de extremo a extremo mediante el desacoplamiento estricto entre **narrativa pública** y **telemetría privada de razonamiento**, resolución matemática y tirada de dados **100% determinística**, mutaciones de estado del mundo mediante **diffs JSON direccionados por path** y soporte híbrido con intervención humana en el bucle (*Human-in-the-Loop*).

---

> ℹ️ **Nota de Carácter Público y Pitch Técnico:** Este repositorio público funciona exclusivamente como **pitch metodológico, memoria arquitectónica y caso de estudio de sistemas distribuidos y multi-agente**. Documenta los contratos de datos, invariantes de diseño y fundamentos de ingeniería que sustentan el motor de simulación y la consola de observabilidad en tiempo real.

---

## 📋 Resumen Ejecutivo

En los sistemas tradicionales impulsados por Modelos de Lenguaje (LLMs), delegar la totalidad de una simulación dinámica a un único prompt genera alucinaciones en cálculos numéricos, fugas de contexto privado entre participantes y opacidad en la toma de decisiones. 

**Debug And Dragons** reimagina la experiencia del juego de rol de mesa (*Tabletop RPG*) tratándola como un **sistema multi-agente de eventos distribuidos de alta concurrencia**. Cada entidad de la partida (el *Game Master*, los aventureros y los personajes no jugadores) opera como un agente autónomo e independiente con su propia memoria, objetivos ocultos, hoja de personaje y herramientas autorizadas.

La plataforma resuelve tres problemas fundamentales del estado del arte en IA generativa:
1. **Opacidad de Razonamiento:** Provee una consola de observabilidad en vivo que sincroniza la narración pública con telemetría técnica profunda (cadena de pensamiento, latencia, consumo de tokens y llamadas a herramientas).
2. **Alucinación Aritmética:** Los LLMs jamás ejecutan operaciones matemáticas ni tiradas de dados internamente; toda resolución de reglas se delega a un sandbox determinístico auditable.
3. **Rejugabilidad y Auditoría:** Cada cambio en el mundo se emite como una mutación atómica inmutable, permitiendo *time-travel debugging*, inspección de estados históricos y repetición exacta de cualquier sesión.

---

## 🏛️ Invariantes Arquitectónicas del Sistema

La arquitectura de **Debug And Dragons** está regida por cinco principios rectores (*Core Invariants*):

```mermaid
flowchart TD
    subgraph MultiAgentEngine["Motor Multi-Agente & Orquestación"]
        GM["Game Master Agent\n(Secretos del Entorno & Adjudicación)"]
        PC["Adventurer Agents\n(Hojas de Personaje & Metas Privadas)"]
        NPC["NPC Agents\n(Comportamientos Contextuales)"]
    end

    subgraph DeterministicCore["Capa Determinística (Zero-Hallucination)"]
        DICE["Motor de Dados & Reglas\n(Evaluador d20 + Seed Logging)"]
        DIFF["Gestor de Estado por Diffs\n(Atomic JSON Path Mutations)"]
    end

    subgraph ObservabilityStream["Canal de Eventos en Tiempo Real"]
        STREAM["Bus de Eventos (SSE / WebSockets)\nDual-Stream Contract"]
    end

    subgraph FrontendApp["Consola de Observabilidad (React 19)"]
        NARRATIVE["Feed Narrativo Público\n(Experiencia del Jugador / Espectador)"]
        TELEMETRY["Consola DevTools de Telemetría\n(Razonamiento, Diff Viewer, Métricas LLM)"]
    end

    GM -->|Petición de Regla / Tirada| DICE
    PC -->|Acción / Intención| GM
    NPC -->|Reacción| GM
    DICE -->|Resultado Verificado| GM
    GM -->|Mutación de Estado| DIFF
    GM -->|Evento Emitido| STREAM
    STREAM -->|Stream Público| NARRATIVE
    STREAM -->|Stream Privado| TELEMETRY
```

### 1. Desacoplamiento de Doble Flujo (*Dual-Stream Separation*)
Cada turno orquestado genera dos flujos independientes de datos:
* **Narrativa Pública:** Prosa inmersiva, diálogos directos y descripciones de escena visibles para los jugadores y espectadores. Protegida contra fugas de *system prompts* o estructuras JSON.
* **Telemetría Privada:** Contexto técnico reservado para operadores y analistas: resúmenes de razonamiento (*chain-of-thought*), parámetros de entrada/salida de herramientas, desglose de dados (`rolls`, `modifier`, `total`), deltas de estado y tiempos de inferencia.

### 2. Mecánicas y Azar Determinísticos (*Zero-Hallucination Mechanics*)
Los modelos de lenguaje jamás calculan probabilidades de dados, aritmética de puntos de golpe (*HP*) ni balances de inventario. Toda mecánica de juego se delega a herramientas estrictamente tipadas con validación Pydantic (`rules.roll`, `d20`), registrando semilla aleatoria, fórmula y resultado para una reproducibilidad matemática estricta.

### 3. Mutación de Estado Atómica vía JSON Diffs
El estado del mundo y de los personajes no muta de forma oculta en memoria global. Cada actualización se emite como un delta direccionado por ruta JSON (`path`, `op`, `value`, `previousValue`), habilitando:
* Depuración en el tiempo (*time-travel debugging*).
* Replay determinístico de sesiones completas reconstruyendo el estado desde el evento cero.
* Almacenamiento eficiente e inmutable en base de datos.

### 4. Aislamiento Estricto de Contexto de Agentes
Cada agente opera en una burbuja de contexto estanca. Un aventurero solo conoce su propia hoja de personaje, su inventario y sus intenciones ocultas; no tiene acceso a los secretos de la trama, a las estadísticas de los monstruos ni a las flags de eventos del Game Master hasta que se revelan públicamente en la escena.

### 5. Intervención Humana en el Bucle (*Human-in-the-Loop*)
La máquina de estados (modelada mediante **LangGraph**) implementa puntos de control (*checkpoints*) entre turnos. Un usuario humano puede intervenir en cualquier instante para tomar el control de un personaje, ajustar la dificultad como Game Master o inyectar eventos narrativos externos.

---

## 📦 Contrato de Datos del Evento (Schema Contract)

Cada evento distribuido a través de WebSockets o SSE satisface el siguiente contrato estricto de Pydantic v2:

```json
{
  "id": "evt_01JDJ89K2P0M9V4X7",
  "sessionId": "session-crypt-of-whispers",
  "sceneId": "scene-ashen-gate",
  "turn": 14,
  "agentId": "agent-gm",
  "agentRole": "gm",
  "eventType": "action",
  "narrative": "Un destello plateado recorre el arco de piedra, dejando al descubierto un mecanismo oculto.",
  "telemetry": {
    "reasoning": "La investigación del pícaro superó la CD 15 (resultado 17). Se revela el mecanismo de apertura y se actualiza el estado de la escena.",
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

## 🛠️ Stack Tecnológico & Arquitectura de Componentes

| Capa / Dominio | Tecnología | Justificación Técnica y Responsabilidad |
| :--- | :--- | :--- |
| **Backend Core** | **Python 3.12+ / FastAPI** | Alto rendimiento asíncrono para streaming nativo (SSE / WebSockets) y endpoints REST de gestión de sesiones. |
| **Modelado de Datos** | **Pydantic v2** | Validación y serialización ultra-rápida (motor Rust) para payloads de eventos y esquemas de agentes. |
| **Orquestador de Agentes** | **LangGraph** | Gráfos cíclicos con estado (`StateGraph`), gestión de dependencias entre turnos y pausas reactivas (*HITL*). |
| **Motor de Reglas & Azar** | **`d20` Library + Sandbox** | Evaluación formal de expresiones de dados (`4d6kh3`, `1d20+bonus`), cómputo de modificadores y tiradas auditables. |
| **Persistencia & Memoria** | **PostgreSQL 16 + `pgvector`** | Almacenamiento relacional de campañas y log inmutable de eventos; búsqueda semántica en memoria lore. |
| **Streaming / Mensajería** | **Redis 7+ Pub/Sub** | Broker in-memory de alta velocidad para distribución de eventos en tiempo real entre backend y frontend. |
| **Frontend Console** | **React 19 + TypeScript + Vite** | Interfaz reactiva de renderizado concurrente y tipado estricto para monitoreo en vivo. |
| **Gestión de Estado UI** | **Zustand** | Almacenamiento reactivo en cliente con amortiguación de eventos de alta frecuencia sin re-renderizados innecesarios. |
| **Diseño & DevTools** | **Tailwind CSS + shadcn/ui** | Paneles colapsables de inspección de telemetría, visores de JSON estructurados y tema visual inmersivo. |
| **Trazabilidad LLM** | **OpenTelemetry / Langfuse** | Monitoreo de latencia, seguimiento de costes de tokens y visualización de trazas de ejecución multi-agente. |

---

## 🎯 Mi Rol y Contribución Técnica

En este proyecto, lideré el diseño fundacional de la arquitectura de software y los modelos de agentes:

* **Arquitectura de Dominio y Validación con Pydantic v2:** Diseño del árbol de modelos para agentes, estados de escena, bitácoras de tiradas determinísticas y contratos de eventos (`DebugAndDragonsEvent`).
* **Módulo de Ensamblaje y Aislamiento de Contexto (`ContextAssembler`):** Implementación de las fronteras de seguridad de contexto para evitar fugas cognitivas entre agentes, formateando la historia pública y agregando secretos del GM de forma estrictamente condicionada.
* **Estrategia de Mutaciones Inmutables por Diffs:** Creación del protocolo de cambios atómicos por ruta JSON para permitir auditoría técnica, repetición exacta de turnos y sincronización reactiva en frontend.
* **Diseño del Ecosistema de Observabilidad:** Especificación técnica del protocolo de doble flujo que permite a operadores técnicos diagnosticar el razonamiento del modelo mientras los jugadores disfrutan de una experiencia de juego limpia y narrativa.

---

## 🌐 Executive Summary (English)

**Debug And Dragons** is a real-time, multi-agent tabletop role-playing game (TTRPG) orchestration and observability platform. 

Instead of relying on a single monolith prompt, every participant—the Game Master, party adventurers, and supporting NPCs—operates as an autonomous AI agent with strictly isolated private contexts, distinct motivations, persistent sheets, and permission-checked tools.

### Key Innovations
* **Dual-Stream Telemetry Separation:** Slices each turn into public narrative prose for spectators and rich technical telemetry (chain-of-thought, tool arguments, dice rolls, latency, and token metrics) for operators.
* **Zero-Hallucination Deterministic Mechanics:** LLMs never perform arithmetic or roll dice directly. All rules evaluation is delegated to a typed deterministic `d20` sandbox.
* **Path-Addressed State Mutation Diffs:** World and character mutations are expressed as atomic JSON diffs (`path`, `op`, `value`, `previousValue`), enabling time-travel inspection and deterministic session replays.
* **Human-in-the-Loop Interventions:** Stateful cyclic turn graphs orchestrated via LangGraph support pausing at any checkpoint, enabling seamless human takeovers.

---

## 📬 Contacto y Referencias

* **Autor:** Nicolás Snider
* **Especialidad:** .NET Developer & Software Engineer
* **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
* **Portfolio Web:** [nicolassnider.github.io](https://nicolassnider.github.io)
* **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
