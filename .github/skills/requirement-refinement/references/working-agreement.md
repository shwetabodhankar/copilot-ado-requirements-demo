# Simulated working agreement

This is a fictional starting point for a beverage-distribution demo, not
AB InBev policy. Replace it with agreed discovery findings before a customer pilot.

## Shared responsibilities

- Product lead owns the user problem, business intent, scope, and business rules.
- Engineering lead reviews feasibility risks, testability, and dependencies.
- Engineering owns solution design, architecture, sizing, implementation tasks,
  and delivery planning. A clear story is not a sprint commitment.
- The agent facilitates; it does not invent requirements or approve its own work.

## What "ready for engineering refinement" means

Apply these expectations only when relevant to the specific story:

| Dimension | Evidence needed | A question is worthwhile when... |
| --- | --- | --- |
| User and outcome | Who benefits and what problem changes | The answer changes scope or behavior |
| Scope | In/out boundaries and applicable channel/cohort | Different interpretations imply different work |
| Observable behavior | Concrete normal flow and testable outcomes | A tester could not determine pass/fail |
| Access and data | Applicable ownership or visibility boundaries | Data could be shown to an unintended user |
| Failure behavior | Material unavailable/stale/empty cases | Users could be misled or unable to proceed |
| Dependencies | Known source or business constraints | A requirement assumes an unconfirmed capability |
| Success evidence | Business benefit; agreed measure if available | "Better/faster" is otherwise not evaluable |

Do not force a numeric business KPI for every story. An unknown desired metric
can be a follow-up, not a blocker, if expected behavior is already testable.
Do not demand every nonfunctional requirement for every change.

## Readiness decisions

- **Blocked:** unresolved business scope, access rule, or observable failure/
  acceptance behavior prevents a shared interpretation.
- **Draft for review:** behavior is described but product/engineering review is
  incomplete, or a dependency needs explicit acknowledgement.
- **Ready for engineering refinement:** no blocking business ambiguity; product
  and engineering have reviewed the same version; remaining technical decisions
  are listed and owned by engineering.

An unconfirmed source capability is either a blocker or an explicitly acknowledged
feasibility risk, never an assumed integration fact. New material constraints
discovered in review can change the readiness decision.

## Writing rules

Use plain language. Distinguish:

- Confirmed by product owner.
- Confirmed by engineering lead.
- Proposed; not yet agreed.
- Open decision, with owner and blocking/nonblocking status.

Acceptance criteria describe outcomes, not a chosen database, vendor, API shape,
polling mechanism, or deployment architecture. Consider access and failure cases
where applicable. "Works correctly" and "near real time" alone are not testable.
