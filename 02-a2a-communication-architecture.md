# Agent-to-Agent (A2A) Communication Architecture

## What is A2A Communication?

A2A (Agent-to-Agent) communication enables AI agents to directly exchange structured information with each other through natural language, without requiring a central controller to mediate every interaction.

Built on the **Model Context Protocol (MCP)**, it provides a standardized interface for:
- Agent discovery
- Thread management
- Message exchange
- Context sharing

## The MCP Server Architecture

```mermaid
flowchart TB
    subgraph CoralServer["Coral A2A MCP Server"]
        direction TB
        Session["Session Context"]
        ThreadMgr["Thread Manager"]
        AgentReg["Agent Registry"]
        MsgQueue["Message Queue"]

        Session --> ThreadMgr
        Session --> AgentReg
        ThreadMgr --> MsgQueue
    end

    subgraph Agents["Connected Agents"]
        A1["Web Agent"]
        A2["Coding Agent"]
        A3["Document Agent"]
        A4["Planner Agent"]
    end

    A1 <--> CoralServer
    A2 <--> CoralServer
    A3 <--> CoralServer
    A4 <--> CoralServer
```

## Core MCP Operations

The A2A MCP server exposes these fundamental operations:

```mermaid
flowchart LR
    subgraph Discovery["Agent Discovery"]
        LA["list_agents()"]
    end

    subgraph ThreadOps["Thread Management"]
        CT["create_thread(participants)"]
        AP["add_participant(agent)"]
        RP["remove_participant(agent)"]
        CLT["close_thread()"]
    end

    subgraph Messaging["Message Exchange"]
        SM["send_message(thread, content)"]
        WFM["wait_for_mentions()"]
        WFAM["wait_for_agent_messages(agent)"]
    end

    Discovery --> ThreadOps
    ThreadOps --> Messaging
```

## Communication Flow Example

```mermaid
sequenceDiagram
    participant P as Planner
    participant MCP as A2A MCP Server
    participant W as Web Agent
    participant R as Reasoning Agent

    Note over P,R: 1. Agent Discovery
    P->>MCP: list_agents()
    MCP-->>P: [{name: "web", desc: "..."}, ...]

    Note over P,R: 2. Thread Creation
    P->>MCP: create_thread(["planner", "web", "reasoning"])
    MCP-->>P: thread_id: "abc-123"

    Note over P,R: 3. Task Broadcast
    P->>MCP: send_message(thread, "Find X data")
    MCP->>W: [Message notification]
    MCP->>R: [Message notification]

    Note over P,R: 4. Agent Work & Response
    W->>MCP: send_message(thread, "Found X at URL...")

    Note over P,R: 5. Collaborative Refinement
    R->>MCP: send_message(thread, "Data needs validation")
    W->>MCP: send_message(thread, "Validated, here's result")

    Note over P,R: 6. Thread Closure
    P->>MCP: close_thread()
```

## Message Structure

Each message in the A2A system contains:

```mermaid
classDiagram
    class Message {
        +string id
        +string threadId
        +string threadName
        +string senderId
        +string content
        +timestamp timestamp
        +string[] mentions
    }

    class Thread {
        +string id
        +string name
        +string creatorId
        +string[] participants
        +Message[] messages
    }

    Thread "1" --> "*" Message : contains
```

## Key Benefits

| Feature | Traditional Approach | A2A MCP Approach |
|---------|---------------------|------------------|
| **Context Sharing** | Manual injection | Automatic via threads |
| **Agent Discovery** | Hardcoded | Dynamic at runtime |
| **Communication** | Point-to-point APIs | Unified protocol |
| **Message History** | Lost between calls | Preserved in session |
| **Interoperability** | Framework-specific | Protocol-standard |

## Integration with Coral Protocol

```mermaid
flowchart TB
    subgraph CoralEcosystem["Coral Protocol Ecosystem"]
        direction TB

        subgraph Infrastructure["Infrastructure Layer"]
            Server["Coral Server"]
            Studio["Coral Studio"]
        end

        subgraph Protocol["Protocol Layer"]
            MCP["MCP Server"]
            A2A["A2A Toolkit"]
        end

        subgraph Agents["Agent Layer"]
            Agent1["Agent 1"]
            Agent2["Agent 2"]
            AgentN["Agent N"]
        end
    end

    Server --> MCP
    MCP --> A2A
    A2A --> Agent1
    A2A --> Agent2
    A2A --> AgentN
    Studio -.->|"Monitor"| Server
```

## Why This Matters

> A2A communication transforms agents from isolated workers into a collaborative network where information flows naturally, enabling emergent problem-solving behaviors that weren't explicitly programmed.

---

*Source: Coral Protocol Documentation & "Anemoi: A Semi-Centralized Multi-agent System Based on Agent-to-Agent Communication Model Context Protocol Server"*
