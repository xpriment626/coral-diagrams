# Multi-Agent Debate Pattern

## What is Multi-Agent Debate?

Multi-agent debate allows multiple AI agents to **argue, critique, and converge** on solutions through structured discussion. Unlike simple task delegation, debate enables genuine refinement of ideas through iterative interaction.

## The Information-Theoretic Advantage

```mermaid
flowchart TB
    subgraph Centralized["Centralized Replanning"]
        direction TB
        R1["Shared Info (R):<br/>• Execution trajectories<br/>• Agent descriptions"]
        R1 --> Decision1["Planner Decision<br/>π_cent(R)"]
    end

    subgraph Debate["Multi-Agent Debate"]
        direction TB
        R2["Shared Info (R)"]
        S1["Private Signal S₁<br/>(Web Agent's knowledge)"]
        S2["Private Signal S₂<br/>(Code Agent's knowledge)"]
        S3["Private Signal S₃<br/>(Doc Agent's knowledge)"]

        R2 --> Combined["Combined<br/>(R, S₁, S₂, S₃)"]
        S1 --> Combined
        S2 --> Combined
        S3 --> Combined
        Combined --> Decision2["Collective Decision<br/>π_semi(R, S₁:k)"]
    end

    style Combined fill:#90EE90
    style Decision2 fill:#90EE90
```

### The Blackwell Dominance Theorem

> **For any 0-1 loss, the success probability satisfies:**
> P[π_semi(R, S₁:k) = a*] ≥ P[π_cent(R) = a*]

**Translation**: Decisions based on richer information (from debate) can never be worse—and are typically better—than those based on limited information.

## Debate Flow Architecture

```mermaid
flowchart TB
    subgraph DebateProcess["Multi-Agent Debate Process"]
        direction TB

        Execute["Task Execution<br/>Worker produces result rw"]
        Execute --> Critique

        subgraph CritiquePhase["Critique Phase"]
            Critique["Critique Agent Evaluates"]
            Critique -->|"accept"| Accept["Result Accepted"]
            Critique -->|"uncertain"| Question["Questions Raised"]
        end

        Question --> Contribution

        subgraph ContributionPhase["Contribution Phase"]
            Contribution["All Agents Contribute"]
            Progress["Progress Assessment"]
            Alternative["Alternative Suggestion"]
            Revised["Revised Plan Proposal"]

            Contribution --> Progress
            Contribution --> Alternative
            Contribution --> Revised
        end

        Progress --> Iterate
        Alternative --> Iterate
        Revised --> Iterate

        Iterate["Iterative Refinement"]
        Iterate --> Execute
        Accept --> Consensus
    end

    Consensus["Consensus & Submission"]
```

## Two Types of Debate Drivers

### 1. Critique-Agent Driven Debate

```mermaid
sequenceDiagram
    participant W as Web Agent
    participant C as Critique Agent
    participant P as Planner
    participant A as Answer Agent

    W->>All: "Reggie Jackson had 74 walks"

    rect rgb(255, 230, 230)
        Note over C: Critique Agent Intervenes
        C->>W: "Have you compared with<br/>other players' walks?"
    end

    W->>All: "Roy White had 75 walks,<br/>more than Jackson"

    rect rgb(230, 255, 230)
        Note over C: Critical correction made
        C->>P: "Roy White has most walks.<br/>Need his at-bats."
    end

    W->>All: "Roy White: 519 at-bats"
    A->>All: "Final answer: 519"
```

### 2. Worker-Agent Driven Debate

```mermaid
sequenceDiagram
    participant W as Web Agent
    participant R as Reasoning Agent
    participant P as Planner
    participant C as Critique

    W->>All: "Blocked by reCAPTCHA,<br/>cannot access page"

    rect rgb(230, 230, 255)
        Note over R: Worker Agent Proposes Alternative
        R->>All: "Suggest: programmatic methods<br/>or APIs to access"
    end

    P->>R: "Approved. Please proceed."
    C->>R: "Confirm your approach."

    R->>All: "Found via CrossRef API:<br/>accessed 4 November 2018"
```

## Attribution Analysis

When comparing Anemoi (with debate) vs OWL (without debate):

```mermaid
pie title "Why Anemoi Succeeded Where OWL Failed"
    "Multi-Agent Debate (Worker-Driven)" : 40
    "Stochastic Worker Behavior" : 52
    "Multi-Agent Debate (Critique-Driven)" : 8
```

```mermaid
pie title "Why OWL Succeeded Where Anemoi Failed"
    "Stochastic Worker Behavior" : 86
    "Other Factors" : 14
```

**Key Insight**: 48% of Anemoi's unique wins came from multi-agent debate, while 86% of OWL's unique wins were just luck.

## Debate vs Traditional Coordination

| Aspect | Traditional Coordination | Multi-Agent Debate |
|--------|-------------------------|-------------------|
| **Information Flow** | Unidirectional (top-down) | Multidirectional |
| **Error Detection** | At task boundaries | Continuous |
| **Refinement** | Requires replanning | In-place iteration |
| **Agent Autonomy** | Passive executors | Active contributors |
| **Recovery** | Re-execute from scratch | Targeted fixes |

## The Consensus Protocol

Before submitting an answer, agents vote:

```mermaid
flowchart TB
    R["Candidate Solution R*"]

    R --> V1["Agent 1: approve ✓"]
    R --> V2["Agent 2: approve ✓"]
    R --> V3["Agent 3: reject ✗"]
    R --> V4["Agent 4: approve ✓"]

    V1 --> C["Consensus Function C({vᵢ})"]
    V2 --> C
    V3 --> C
    V4 --> C

    C -->|"Majority approve"| Submit["Submit Answer"]
    C -->|"No consensus"| Debate["Continue Debate"]
```

## Real-World Impact

**Example: Finding the correct Yankee player's at-bats**

Without debate:
1. Web Agent finds "Reggie Jackson: 74 walks, 525 at-bats"
2. Verification task → same agent → confirms Jackson
3. **Wrong answer: 525**

With debate:
1. Web Agent finds "Reggie Jackson: 74 walks"
2. Critique Agent asks "Have you checked all players?"
3. Web Agent reports "Roy White: 75 walks (more than Jackson)"
4. Group pivots to Roy White
5. **Correct answer: 519**

---

*Source: "Anemoi: A Semi-Centralized Multi-agent System Based on Agent-to-Agent Communication Model Context Protocol Server"*
