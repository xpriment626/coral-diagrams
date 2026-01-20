# Semi-Centralized Agent Topology

## The Topology Spectrum

Multi-agent systems can be organized along a spectrum from fully centralized to fully decentralized. The **semi-centralized** approach captures the best of both worlds.

```mermaid
flowchart LR
    subgraph Centralized["Fully Centralized"]
        direction TB
        C1[Controller]
        C1 --> W1a[Worker]
        C1 --> W1b[Worker]
        C1 --> W1c[Worker]
    end

    subgraph SemiCentral["Semi-Centralized"]
        direction TB
        P[Planner]
        P --> W2a[Worker]
        P --> W2b[Worker]
        P --> W2c[Worker]
        W2a <--> W2b
        W2b <--> W2c
        W2a <--> W2c
    end

    subgraph Decentralized["Fully Decentralized"]
        direction TB
        W3a[Worker] <--> W3b[Worker]
        W3b <--> W3c[Worker]
        W3c <--> W3a[Worker]
        W3a <--> W3d[Worker]
        W3b <--> W3d
    end

    style SemiCentral fill:#e6ffe6,stroke:#00aa00
```

## Why Semi-Centralized?

| Architecture | Pros | Cons |
|--------------|------|------|
| **Centralized** | Clear control, predictable | Single point of failure, bottleneck |
| **Decentralized** | Resilient, scalable | Coordination chaos, no global view |
| **Semi-Centralized** | Guided coordination + flexible collaboration | Balanced complexity |

## The Anemoi Architecture

```mermaid
flowchart TB
    Task[/"Task Input"/]

    subgraph SemiCentralized["Semi-Centralized MAS"]
        direction TB

        subgraph Coordination["Coordination Layer"]
            Planner["Planner Agent<br/>(Initial Plan)"]
            Critique["Critique Agent<br/>(Quality Assurance)"]
            Answer["Answer-Finding Agent<br/>(Final Submission)"]
        end

        subgraph Workers["Worker Layer"]
            Web["Web Agent"]
            Doc["Document Agent"]
            Code["Reasoning & Coding Agent"]
        end

        subgraph MCPServer["A2A MCP Server"]
            Thread["Communication Thread"]
        end
    end

    Task --> Planner
    Planner <--> Thread
    Critique <--> Thread
    Answer <--> Thread
    Web <--> Thread
    Doc <--> Thread
    Code <--> Thread

    style Thread fill:#ffeb99
    style Planner fill:#99ccff
```

## Agent Roles & Responsibilities

```mermaid
mindmap
    root((Anemoi Agents))
        Planner
            Initial task decomposition
            Coordination initiation
            Plan refinement
        Critique Agent
            Evaluate contributions
            Challenge assumptions
            Ensure evidence backing
        Answer-Finding Agent
            Compile final response
            Coordinate consensus
            Submit answer
        Web Agent
            Web searches
            URL extraction
            Browser actions
        Document Agent
            PDF processing
            Image analysis
            Audio/Video handling
        Reasoning & Coding Agent
            Code execution
            Excel processing
            Logical reasoning
```

## Communication Pattern

The semi-centralized architecture follows a structured 7-step workflow:

```mermaid
sequenceDiagram
    participant All as All Agents
    participant P as Planner
    participant W as Workers
    participant C as Critique
    participant A as Answer Agent

    Note over All: 1. Agent Discovery
    All->>All: list_agents()

    Note over P: 2. Thread Initialization
    P->>All: create_thread(participants)

    Note over P: 3. Initial Planning
    P->>All: Broadcast plan π₀

    Note over W: 4. Task Execution
    W->>W: Execute assigned subtasks

    Note over All: 5. Multi-Agent Debate
    W->>All: Share results
    C->>All: Critique & questions
    W->>All: Refinements

    Note over P,A: 6. Consensus
    P->>All: "Vote on solution R*"
    All-->>A: approve/reject

    Note over A: 7. Submission
    A->>A: submit(R*)
```

## Key Advantages

### 1. Reduced LLM Dependency
```mermaid
flowchart LR
    subgraph Traditional["Traditional (Centralized)"]
        BigLLM["Large LLM<br/>(Required)"] --> Result1[Result]
    end

    subgraph SemiCentral["Semi-Centralized"]
        SmallLLMs["Small LLMs<br/>(GPT-4.1-mini)"] --> Collab["Collaborative<br/>Refinement"]
        Collab --> Result2[Result]
    end

    style BigLLM fill:#ffcccc
    style SmallLLMs fill:#ccffcc
```

### 2. Adaptive Plan Updates
Workers can propose plan changes in real-time based on execution feedback.

### 3. Genuine Multi-Agent Debate
Agents engage in iterative discussions—not just one-shot context passing.

## Performance Comparison

On GAIA benchmark with small LLMs (GPT-4.1-mini):

```mermaid
xychart-beta
    title "Accuracy Comparison (%)"
    x-axis ["Anemoi (Semi-Central)", "OWL (Centralized)"]
    y-axis "Accuracy %" 0 --> 70
    bar [63.64, 61.82]
```

## The Mathematical Constraint

The semi-centralized topology is formally defined by an asymmetric communication constraint:

> **(aᵢ → aⱼ) ∈ C ⟹ (i = o) ∨ (j = o)**

Where `o` is the orchestrator. This means:
- The orchestrator can communicate with any agent
- All other agents communicate through (or with) the orchestrator
- Workers can also communicate directly with each other (the "semi" part)

---

*Source: "Anemoi: A Semi-Centralized Multi-agent System Based on Agent-to-Agent Communication Model Context Protocol Server"*
