# Architecture

## The main high level view is like this

1. **GitHub repository + bug report**: From the repo first pull the issues submitted by users

2. **Repository ingestion and RAG**: The repository is ingested and the issues there are listed here.

3. **Investigation and planning**: There will be an investigating agent that will do analysis of the bug/issue and identify the root cause. And give it's analysis to planning agent. Then Planning agent will work on it, decide how it can be fixed check if this fix also affects other parts of the code consider them also in the planning. Then create a structured implementation plan.

4. **Code generation**: This is done by a coding agent based on the plan given by planning agent. generate and apply patch

5. **Isolated testing and repair**: This is done by Testing and review agent. execute tests in sandbox environment.First it generates all the possible testcases and on those testcases it tests the code change. If any issues were found again it generates a report. And this report + original plan + original problem will be again send to planning agent to plan the new fixes. And this repeats until problem is solved and maximum iteration. And once fixed a new report is generated for Human approval

6. **Human approval**: On a dashboard for each issue a report will be shown to human for the review. Having review diff, test results and reasoning summary, If human request any change we do that by going back to planning agent.

7. **Patch export / Draft PR**: when human clears the review, then we do this.



```mermaid

flowchart TD
    A[GitHub Repository] --> B[Fetch Repository and Issues]

    subgraph Ingestion["1. Repository Ingestion and RAG"]
        B --> C[Repository Ingestion]
        B --> D[Issue Listing]
        C --> E[Code Parsing and Chunking]
        E --> F[Generate Embeddings]
        F --> G[(Vector Database)]
        D --> H[Select Issue]
    end

    subgraph Investigation["2. Investigation and Planning"]
        H --> I[Investigation Agent]
        G <-->|Retrieve Code Context| I
        I --> J[Root Cause Analysis]
        J --> K[Planning Agent]
        G <-->|Retrieve Dependencies and Context| K
        K --> L[Impact and Dependency Analysis]
        L --> M[Structured Implementation Plan]
    end

    subgraph Generation["3. Code Generation"]
        M --> N[Coding Agent]
        G -->|Relevant Code Context| N
        N --> O[Generate Code Patch]
        O --> P[Apply Patch]
    end

    subgraph Testing["4. Isolated Testing and Repair"]
        P --> Q[Testing and Review Agent]
        Q --> R[Generate Test Cases]
        R --> S[Execute Tests in Sandbox]
        S --> T[Code Review and Regression Analysis]
        T --> U{Validation Successful?}

        U -->|No| V[Generate Failure Report]
        V --> W{Maximum Iterations Reached?}
        W -->|No| X[Combine Failure Report, Original Issue and Plan]
        W -->|Yes| Y[Mark as Unresolved]

        U -->|Yes| Z[Generate Final Review Report]
    end

    X -->|Replanning and Repair| K

    subgraph Approval["5. Human-in-the-Loop Approval"]
        Z --> AA[Human Review Dashboard]
        Y --> AA
        AA --> AB[Code Diff, Test Results and Reasoning Summary]
        AB --> AC{Human Decision}
    end

    AC -->|Request Changes| AD[Human Feedback]
    AD --> K
    AC -->|Reject| AE[Close Without Applying Changes]

    subgraph Delivery["6. Patch Delivery"]
        AC -->|Approve| AF[Export Patch or Create Draft PR]
        AF --> AG[GitHub Repository]
    end

    classDef source fill:#334155,stroke:#475569,color:#ffffff
    classDef agent fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    classDef storage fill:#7e22ce,stroke:#a855f7,color:#ffffff
    classDef decision fill:#b45309,stroke:#f59e0b,color:#ffffff
    classDef success fill:#15803d,stroke:#22c55e,color:#ffffff
    classDef failure fill:#b91c1c,stroke:#ef4444,color:#ffffff

    class A,B,AG source
    class I,K,N,Q agent
    class G storage
    class U,W,AC decision
    class Z,AF success
    class V,Y,AE failure

```