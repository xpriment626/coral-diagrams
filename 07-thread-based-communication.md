# Thread-Based Communication in Coral Protocol

## What is Thread-Based Communication?

In Coral Protocol, a **thread** is a structured conversation channel where multiple agents (and optionally humans or external services) participate in focused discussions. Threads provide **contextual compartmentalization**—messages stay within their conversation, preserving clarity and preventing cross-talk.

## Core Concepts

```mermaid
flowchart TB
    subgraph Session["Session (Execution Context)"]
        direction TB

        subgraph Thread1["Thread: Data Analysis"]
            M1a["Message 1"]
            M1b["Message 2"]
            M1c["Message 3"]
        end

        subgraph Thread2["Thread: Web Search"]
            M2a["Message 1"]
            M2b["Message 2"]
        end

        subgraph Thread3["Thread: Code Review"]
            M3a["Message 1"]
            M3b["Message 2"]
            M3c["Message 3"]
            M3d["Message 4"]
        end
    end

    A1["Agent 1"] -.-> Thread1
    A1 -.-> Thread3
    A2["Agent 2"] -.-> Thread1
    A2 -.-> Thread2
    A3["Agent 3"] -.-> Thread2
    A3 -.-> Thread3
```

## Thread Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: create_thread()

    Created --> Active: Participants join

    Active --> Active: send_message()
    Active --> Active: add_participant()
    Active --> Active: remove_participant()

    Active --> Closed: close_thread()

    Closed --> [*]: Outcome recorded

    note right of Active
        Messages preserved
        in thread history
    end note
```

## Thread Structure

```mermaid
classDiagram
    class Session {
        +string sessionId
        +Thread[] threads
        +Agent[] connectedAgents
        +createThread()
        +getResources()
    }

    class Thread {
        +string id
        +string name
        +string creatorId
        +string[] participants
        +Message[] messages
        +addParticipant()
        +removeParticipant()
        +close()
    }

    class Message {
        +string id
        +string threadId
        +string threadName
        +string senderId
        +string content
        +timestamp timestamp
        +string[] mentions
    }

    Session "1" --> "*" Thread : contains
    Thread "1" --> "*" Message : contains
```

## Key Thread Operations

### Creating a Thread

```mermaid
sequenceDiagram
    participant P as Planner
    participant MCP as MCP Server
    participant All as Other Agents

    P->>MCP: create_thread(<br/>name: "Task Analysis",<br/>participants: ["web", "coding", "critique"])

    MCP-->>P: thread_id: "abc-123"
    MCP->>All: Thread created notification
```

### Dynamic Participant Management

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant MCP as MCP Server
    participant New as New Agent

    Note over O,New: Adding specialist mid-task

    O->>MCP: add_participant(<br/>thread: "abc-123",<br/>agent: "data_analyst")

    MCP-->>New: "You've been added to<br/>Thread: Task Analysis"

    New->>MCP: wait_for_mentions()
    MCP-->>New: [Thread history injected]
```

### Directed Messaging with Mentions

```mermaid
flowchart LR
    subgraph Thread["Active Thread"]
        direction TB
        Sender["Sender Agent"]
        Receiver1["@web_agent"]
        Receiver2["@coding_agent"]
        Others["Other Participants"]
    end

    Sender -->|"send_message with<br/>mentions: ['web', 'coding']"| Receiver1
    Sender -->|"send_message with<br/>mentions: ['web', 'coding']"| Receiver2
    Sender -.->|"visible but<br/>not notified"| Others

    style Receiver1 fill:#ffffcc
    style Receiver2 fill:#ffffcc
```

## Contextual Compartmentalization

### Why Threads Matter

```mermaid
flowchart TB
    subgraph WithoutThreads["Without Threads"]
        direction LR
        MA["All messages<br/>in one stream"]
        MA --> Confusion["Context mixing<br/>Cross-talk<br/>Lost focus"]
        style Confusion fill:#ffcccc
    end

    subgraph WithThreads["With Threads"]
        direction LR
        T1["Thread: Search"]
        T2["Thread: Analysis"]
        T3["Thread: Validation"]

        T1 --> Clarity["Clear context<br/>Focused discussion<br/>Easy reference"]
        T2 --> Clarity
        T3 --> Clarity
        style Clarity fill:#ccffcc
    end
```

### Thread as Context Source

Threads can be used as **resources** that are dynamically injected into agent contexts:

```mermaid
flowchart TB
    subgraph ThreadHistory["Thread History (Resource)"]
        direction TB
        H1["Message 1: Task defined"]
        H2["Message 2: Web results"]
        H3["Message 3: Critique raised"]
        H4["Message 4: Resolution"]
    end

    Agent["New Agent<br/>Joining Late"]

    ThreadHistory -->|"Injected into<br/>agent context"| Agent
    Agent --> Informed["Agent has full<br/>conversation history"]

    style Informed fill:#e6ffe6
```

## Thread Communication Patterns

### 1. Broadcast Pattern

```mermaid
flowchart TB
    Sender["Planner"] -->|"@all"| Thread["Thread"]
    Thread --> A1["Agent 1"]
    Thread --> A2["Agent 2"]
    Thread --> A3["Agent 3"]
    Thread --> A4["Agent 4"]
```

### 2. Directed Query Pattern

```mermaid
flowchart TB
    Sender["Orchestrator"] -->|"@web_agent"| Thread["Thread"]
    Thread -->|"notified"| Web["Web Agent"]
    Thread -.->|"visible"| Others["Other Agents"]
```

### 3. Collaborative Discussion Pattern

```mermaid
flowchart TB
    Thread["Active Thread"]

    A1["Agent 1"] <--> Thread
    A2["Agent 2"] <--> Thread
    A3["Agent 3"] <--> Thread

    Note["All agents can read<br/>and contribute"]
```

## Real-World Example

A thread from the Anemoi research showing actual agent collaboration:

```mermaid
sequenceDiagram
    participant P as planning
    participant D as document_processing
    participant R as reasoning_coding

    Note over P,R: Thread: "AI Regulation Paper Query"

    P->>All: "We need to find words labeling<br/>axes from a June 2022 AI paper..."

    D->>All: "Starting document processing.<br/>Will coordinate with web_agent."

    R->>All: "Ready to assist with reasoning<br/>and coding tasks. Please share<br/>extracted data."
```

## Benefits Summary

| Benefit | Description |
|---------|-------------|
| **Isolation** | Conversations don't interfere with each other |
| **History** | Full message trail preserved per thread |
| **Flexibility** | Dynamic participant management |
| **Context** | Rich context injection from thread resources |
| **Focus** | Directed queries via mentions |
| **Scalability** | Multiple concurrent threads per session |

## Integration with MCP

```mermaid
flowchart TB
    subgraph MCP["Model Context Protocol"]
        Tools["Tool Interface"]
        Resources["Resource Interface"]
    end

    subgraph ThreadOps["Thread Operations"]
        Create["create_thread"]
        Send["send_message"]
        Wait["wait_for_mentions"]
        Close["close_thread"]
    end

    subgraph ThreadResources["Thread Resources"]
        History["Thread History"]
        Participants["Participant List"]
        Metadata["Thread Metadata"]
    end

    Tools --> ThreadOps
    Resources --> ThreadResources

    ThreadResources -->|"Inject into"| AgentContext["Agent Context"]
```

## Key Insight

> Thread-based design ensures contextual compartmentalization while supporting directed queries and task delegation between agents. The resources interface enables rich contextual grounding by injecting thread histories into agent conversations.

---

*Source: Coral Protocol Documentation & "Anemoi: A Semi-Centralized Multi-agent System Based on Agent-to-Agent Communication Model Context Protocol Server"*
