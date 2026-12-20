# agent-network

A small hierarchical network of AI agents for document evaluation.
Design notes only. No data, no configuration.

```
Main
 └── First Evaluator
      └── Department Manager
           ├── Evaluator 1
           ├── Evaluator 2
           └── Evaluator 3
                └── Devil's Lawyer
                     └── AI Council
```

```mermaid
flowchart TD
    M[Main] --> FE[First Evaluator]
    FE --> DM[Department Manager]
    DM --> E1[Evaluator 1]
    DM --> E2[Evaluator 2]
    DM --> E3[Evaluator 3]
    E1 --> DL[Devil's Lawyer]
    E2 --> DL
    E3 --> DL
    DL --> AC[AI Council]
    AC --> M
```

- **Main**: the only agent that talks to people. Receives the task, returns the result.
- **First Evaluator**: reads the task once, decides if it is complete, passes it down.
- **Department Manager**: splits the work and runs the three evaluators.
- **Evaluators 1–3**: do the actual work, one slice each.
- **Devil's Lawyer**: argues against every result. Does not rewrite, only objects.
- **AI Council**: decides between the evaluators and the Devil's Lawyer. Sends the verdict back to Main.

Rule: whoever produces a result never verifies it.
