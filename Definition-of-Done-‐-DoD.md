# Definition of Done (DoD)

> **Disclaimer**: Currently, we operate using **a dual environment** (no separate test/staging, just dev&prod).  
> Not all features involve traditional code changes (e.g., Databricks notebooks, data pipelines).  
> The definition below accommodates these scenarios.

A User Story or Ticket is considered **Done** when all applicable criteria below are met:

## 1. Development & Implementation
- [ ] Ticket moved from "Ready" to "In Progress".
- [ ] Implementation or configuration solution has been researched, selected, and agreed upon.
- [ ] Code, notebook, or pipeline has been developed according to team standards and guidelines.
- [ ] Developer tests the implemented solution.
- [ ] Appropriate automated tests (unit, integration, or data validation) have been created and pass, if applicable.
- [ ] Documentation (technical and/or user-facing) has been updated and verified.

## 2. Review
- [ ] Work has been peer-reviewed (code, notebook, or pipeline review).
- [ ] Review feedback addressed and approved.

## 3. Functional Testing & Validation
- [ ] Functional validation has been successfully completed.
- [ ] Data validation and/or pipeline validation tests have passed.
- [ ] Cross-browser/device testing has passed (if UI related).
- [ ] UX/UI checks performed by a designer, if applicable.
- [ ] All test findings or data issues have been reported, fixed, and retested.

## 4. Deployment & Monitoring
- [ ] Solution deployed successfully to the Production environment.
- [ ] Monitoring & observability confirmed post-release.
- [ ] Ticket status updated to "Done".

---

## Process Flowchart (MermaidJS)

```mermaid
flowchart LR
    A["Ticket is Ready"] --> B["Ticket moved to 'In Progress'"]
    B --> C["Research solution & approach"]
    C --> D["Implement solution (code, notebook, pipeline)"]
    D --> E["Developer tests the solution"]
    E --> F["Automated tests/data validations (if applicable)"]
    F --> G["Update documentation"]
    G --> H["Peer review & feedback"]
    H --> I{"Approved?"}
    I -- "No" --> H
    I -- "Yes" --> J["Functional/Data validation testing"]
    J --> K["UX/UI check (if applicable)"]
    K --> L{"All tests passed?"}
    L -- "No" --> M["Report & fix issues"]
    M --> J
    L -- "Yes" --> N["Deploy solution to Production"]
    N --> O["Monitoring & observability check"]
    O --> P["Mark Ticket as Done"]

classDef box fill:#EFF7FF,stroke:#74A3FF,stroke-width:2px,color:#000
class A,B,C,D,E,F,G,H,J,K,M,N,O,P box
classDef decision fill:#FFD966,stroke:#BF9000,stroke-width:2px,color:#000
class I,L decision
```