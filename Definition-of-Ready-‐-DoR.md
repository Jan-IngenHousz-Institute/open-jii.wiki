The definition of ready (DoR) is a set of criteria that ensures backlog items are actionable, clear, and feasible before (development) work begins. DoR improves communication, efficiency, and reduces errors by aligning team expectations upfront.

A user story or feature is **Ready** when it meets the following criteria, combining the INVEST framework and detailed requirements:

## INVEST Criteria
- **Independent:**  
  The feature is self-contained and does not depend on incomplete stories or external blockers.
  
- **Negotiable:**  
  Implementation details allow flexibility and can be adjusted in collaboration with the team.
  
- **Valuable:**  
  Clearly communicates the business or user value the feature delivers.
  
- **Estimable:**  
  Defined clearly enough for the team to provide an accurate estimate.
  
- **Small:**  
  Appropriately sized to fit into a single sprint or manageable change cycle.
  
- **Testable:**  
  Contains clear and testable acceptance criteria.

## User Story Details
- **Why:**  
  Clearly explains the rationale behind the story.

- **Who:**  
  Specifies the user or persona for whom the feature is being built.

- **What:**  
  Clearly describes the problem to be solved or functionality required.

## Acceptance Criteria
- Must represent a complete, accurate, and up-to-date description of the feature.
- Includes primary user flow and, where applicable, alternative flows.
- Defines the most critical test cases explicitly.
- Clearly specifies any applicable business logic:
  - Validation rules
  - Calculation rules
  - Filtering rules
  - Data mapping
- Lists clearly all information that must be displayed to the user.

## Non-functional Requirements (when applicable)
- Performance criteria are defined clearly.
- Security requirements are identified and documented.
- Any data migration requirements are clearly outlined.

## Additional Readiness Criteria
- Clearly describes the feature's relation to and impact on existing features within the platform.
- Dependencies are identified, and no external dependencies exist that would prevent story completion.
- If the feature requires frontend development, **approved designs or mockups must be attached**.

## Process
```mermaid
flowchart LR
    A[Ticket is added to Backlog] --> B[Ticket needs to be made Ready]
    B --> C[Ticket with content]
    C --> D{Team verifies if ticket is really ready}
    D -- No --> B
    D -- Yes --> E[Set ticket status to 'Ready']
    E --> F[Ticket is Ready]
    F --> H[Ticket is picked up and moved to 'In progress']

classDef black fill:#000,color:#fff
classDef yellow fill:#ffdd57,color:#000
classDef orange fill:#ff7f50,color:#000
classDef green fill:#00cc66,color:#000

class A,C,F,G,H black
class B,E yellow
class D orange
```

A story is considered **Ready** only when all of these criteria are satisfied.