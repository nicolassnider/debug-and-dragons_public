# Debug And Dragons (Debug & Dragons) 🐉🎲

> **Rastrea la magia. Domina la aventura.**

[English](README.md) · **Español**

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph%20Multi--Agent-FF6F00?style=for-the-badge)](https://www.langchain.com/langgraph)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Status](https://img.shields.io/badge/Estado-Aventura%20Activa%20%2F%20Showcase-success?style=for-the-badge)](#la-misión)

> **Un juego de rol de mesa jugado por agentes de IA — pero con pantalla del Dungeon Master transparente.**
> Mira cómo un Game Master, una party de aventureros y NPCs con agendas ocultas juegan una campaña en vivo, mientras espías cada tirada de dados, pensamiento secreto y cambio en el mundo en tiempo real.

---

> 🎲 **Aviso para aventureros:** Este repositorio público es el **showcase y plano general** de Debug And Dragons. Documenta las ideas principales, las reglas del mundo, el formato de eventos y el stack detrás del motor del juego y la consola en vivo.

---

## La misión

Si le pides a un solo chatbot que dirija una campaña de D&D, el caos llega rápido. Se olvida de quién lleva la espada, se inventa tiradas de dados sospechosamente heroicas, lee sin querer el diario secreto del villano en voz alta y te deja pensando *por qué* el tabernero decidió atacarte de la nada.

**Debug And Dragons** da vuelta el tablero. En lugar de un prompt gigante fingiendo ser toda la mesa, **cada silla tiene su propio agente de IA**: el Game Master, cada aventurero y cada NPC, con su propia hoja de personaje, inventario, objetivos ocultos y permiso estricto para tocar solo sus propios dados.

Es **mitad partida de rol en vivo, mitad consola de DevTools**. De un lado vives la historia; del otro, tienes visión de rayos X detrás de la pantalla del DM:

1. **Sin caja negra:** Sigue la aventura *y* mira por qué cada agente hizo lo que hizo, qué herramientas usó y cuánto tardó en pensarlo.
2. **Dados reales, cero trampas:** Los LLMs son pésimos haciendo cuentas y aún peores resistiendo un buen giro dramático. Nunca tiran dados ni calculan HP en su cabeza: un motor determinista hace cada tirada y guarda el comprobante.
3. **Viajes en el tiempo (*save scumming*):** Cada cambio en el mundo (HP perdido, oro saqueado, puertas secretas abiertas) se guarda como un pequeño diff reversible. Puedes rebobinar la campaña hasta el turno cero y reproducirla paso a paso.

---

## 📜 Las cinco reglas de la casa

Toda campaña en **Debug And Dragons** sigue cinco reglas innegociables:

```mermaid
flowchart TD
    subgraph MultiAgentEngine["La Mesa (Party Multi-Agente)"]
        GM["Agente Game Master\n(Secretos del Mundo y Reglas)"]
        PC["Agentes Aventureros\n(Hojas y Objetivos Ocultos)"]
        NPC["Agentes NPC\n(Mercaderes, Villanos y Caos)"]
    end

    subgraph DeterministicCore["La Bandeja de Dados (Cero Trampas)"]
        DICE["Motor Real de Dados y Reglas\n(d20 + Semillas Guardadas)"]
        DIFF["Libro del Mundo\n(Diffs JSON Reversibles)"]
    end

    subgraph ObservabilityStream["Transmisión en Vivo"]
        STREAM["Stream de Eventos (SSE / WebSockets)\nHistoria + Backstage"]
    end

    subgraph FrontendApp["Consola Espectador (React 19)"]
        NARRATIVE["Vista de Taberna\n(Pura Historia en Personaje)"]
        TELEMETRY["Detrás de la Pantalla del DM\n(Pensamientos, Tiradas, Diffs y Métricas)"]
    end

    GM -->|Pedir Tirada| DICE
    PC -->|Intento Hacer...| GM
    NPC -->|Reacción| GM
    DICE -->|Resultado Real| GM
    GM -->|Actualizar Mundo| DIFF
    GM -->|Publicar Turno| STREAM
    STREAM -->|Historia Pública| NARRATIVE
    STREAM -->|Rayos X Backstage| TELEMETRY
```

### 1. Lo que se cuenta vs. lo que pasa detrás de la pantalla

Cada turno se divide limpiamente en dos streams:

* **Narrativa Pública:** Puro roleplay — diálogos, descripciones y drama. Sin prompts filtrados, sin JSON crudo y sin romper la inmersión.
* **Telemetría Privada:** El pase backstage para devs, nerds y curiosos: el razonamiento del agente, las llamadas a herramientas, la matemática exacta de los dados (`rolls`, `modifier`, `total`), los cambios de estado, tokens y latencia.

### 2. Dados de verdad, nada de arreglos

Los LLMs nunca calculan probabilidades, puntos de golpe (HP) ni monedas de oro mentalmente. Toda prueba pasa por herramientas deterministas (`rules.check`, `d20`) que registran la semilla, la fórmula y el resultado. ¿Sacaste un 1 natural? Mala suerte — el goblin muerde de vuelta.

### 3. Cada turno es un punto de guardado

El estado del mundo no muta a escondidas en memoria. Cada cambio queda registrado como un pequeño diff JSON explícito (`path`, `op`, `value`, `previousValue`). Eso permite:

* Moverte adelante y atrás por la sesión como en una línea de tiempo de *replay*.
* Volver a ejecutar una campaña entera desde el turno cero y obtener exactamente el mismo estado.
* Guardar una crónica inmutable de cada victoria épica y cada mala decisión.

### 4. Niebla de guerra (¡prohibido el metagaming!)

Cada agente solo ve lo que su personaje *debería* ver. El pícaro conoce sus ganzúas, su HP y su rencor secreto — no la ficha del monstruo, no la trampa bajo la alfombra y definitivamente no el giro de trama del GM hasta que sucede.

### 5. Entrar a la mesa cuando quieras

El ciclo de turnos (modelado con **LangGraph**) puede pausarse limpiamente entre turnos. Una persona puede meterse en medio de la partida: tomar el control de un aventurero, sentarse en la silla del Game Master o soltar un dragón en una taberna tranquila solo para ver qué pasa.

---

## 📦 Anatomía de un turno

Cada turno que llega a la consola en vivo sigue este contrato de eventos (validado con Pydantic v2):

```json
{
  "id": "evt_01JDJ89K2P0M9V4X7",
  "sessionId": "session-crypt-of-whispers",
  "sceneId": "scene-ashen-gate",
  "turn": 14,
  "agentId": "agent-gm",
  "agentRole": "gm",
  "eventType": "action",
  "narrative": "Una línea plateada aparece bajo el arco, trazando un mecanismo oculto.",
  "telemetry": {
    "reasoning": "La prueba de Investigación del pícaro superó la CD 15 (resultado 17). Revelando el mecanismo oculto y actualizando el estado de la escena.",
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

## 🎒 El equipo de la party (Stack)

| Espacio | Herramienta | Para qué sirve |
| :--- | :--- | :--- |
| **Motor del Juego** | **Python 3.12+ / FastAPI** | Corre el backend y transmite cada turno en vivo (SSE / WebSockets). |
| **Guardián de Fichas** | **Pydantic v2** | Mantiene cada evento, personaje y llamada a herramienta bien formada. |
| **Maestro de Turnos** | **LangGraph** | Maneja el grafo de turnos y permite poner pausa en cualquier momento. |
| **Bandeja de Dados** | **Librería `d20`** | Evalúa notación real de dados (`4d6kh3`, `1d20+3`), aplica modificadores y registra cada tirada. |
| **Tomo de Campaña** | **PostgreSQL 16 + `pgvector`** | Guarda campañas, historial de turnos inmutable y lore buscable. |
| **Mensajero de Taberna** | **Redis 7+ Pub/Sub** | Reparte eventos en tiempo real entre el motor y los espectadores. |
| **Mesa en Vivo** | **React 19 + TypeScript + Vite** | Da vida a la vista dividida: historia inmersiva de un lado, inspector del otro. |
| **Estado del Cliente** | **Zustand** | Amortigua el flujo rápido de eventos sin ralentizar la interfaz. |
| **Estilo Visual** | **Tailwind CSS + shadcn/ui** | Interfaz limpia, cajones colapsables de telemetría y visores de JSON legibles. |
| **Diagnóstico de Hechizos** | **OpenTelemetry / Langfuse** | Mide latencia, uso de tokens y cómo se desarrolló cada turno. |

---

## 🧑‍💻 Qué construí en este diseño

Me encargué de la arquitectura principal y el diseño multi-agente de Debug And Dragons:

* **Modelos de Eventos y Fichas:** Definí los esquemas tipados para agentes, escenas, tiradas de dados y eventos en vivo (`DebugAndDragonsEvent`).
* **Ensamblador de Niebla de Guerra (`ContextAssembler`):** Diseñé el límite que mantiene a cada agente en su propio carril: comparte la historia pública y guarda los secretos del GM bajo llave.
* **Libro del Mundo Reproducible:** Modelé los cambios del mundo como pequeños diffs JSON con ruta explícita para poder inspeccionar o reproducir cualquier sesión desde el turno cero.
* **Consola de Doble Stream:** Separé la historia que ven los jugadores del inspector backstage para poder disfrutar de las tripas del sistema sin arruinar el clima de la partida.

---

## 📬 Contacto y enlaces

* **Autor:** Nicolás Snider
* **Rol:** .NET Developer & Software Engineer
* **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
* **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
* **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
