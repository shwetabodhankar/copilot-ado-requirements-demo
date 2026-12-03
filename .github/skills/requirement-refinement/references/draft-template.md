# Requirement draft template

Use this shape with real values or explicit unknowns. Do not populate from the
presenter's example unless the user supplied or agreed to those facts.

## Draft vN

- Demo ID: ABI-DEMO-001
- Fictional scenario: not an actual AB InBev requirement
- Title:
- Readiness: Blocked / Draft for review / Ready for engineering refinement
- Intended user and business outcome:
- Current problem:
- In scope:
- Out of scope:
- Confirmed business rules and source:
- Acceptance criteria:
  - AC-01: Given ... When ... Then ...
- Dependencies and feasibility risks:
- Open decisions: decision, owner, blocking/nonblocking
- Technical decisions reserved for engineering:
- Product-owner review: not reviewed / reviewed vN; real or simulated
- Engineering-lead review: not reviewed / reviewed vN; real or simulated

## ADO write preview

Only produce this after read-only target/schema/duplicate verification:

- Operation: CREATE or UPDATE exact item ID
- Organization: sbodhankar0209
- Project: AgileProject
- Work item type: User Story
- Draft version and exact version-bound review status:
- Duplicate-check result and checked item IDs:
- For update: current item ID/revision and changed versus preserved fields
- Exact field values:
  - System.Title: [SIMULATED DEMO ABI-DEMO-001] ...
  - System.Description: complete HTML containing demo ID, version, fictional
    disclaimer, outcome, scope, confirmed rules, dependencies, open decisions,
    engineering-owned choices, and actual review evidence
  - Microsoft.VSTS.Common.AcceptanceCriteria: complete HTML criteria
  - System.Tags: Simulated-Demo; ABI-DEMO-001
  - System.AreaPath: AgileProject
  - System.IterationPath: AgileProject
- Unset on create: State, Assigned To, estimate, priority, parent; server defaults
  may apply. On update, preserve fields outside the explicitly approved changes.
- Additional required fields, if any: show explicitly; never guess
- Required approval phrase: CREATE ABI-DEMO-001 vN IN AgileProject
  (or UPDATE <item-id> ABI-DEMO-001 vN IN AgileProject)

Do not invoke a write tool while producing this preview. A review is not approval
to write, and a copied template is not evidence that a review actually happened.
