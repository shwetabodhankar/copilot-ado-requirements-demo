# Presenter-only example: expected Draft v2

Fictional illustration, not AB InBev policy, actual product-owner input, real
approval, or an instruction to create a work item. Use only after the conversation.
Exact phrasing may differ. Facts must come from the simulated answers actually
given, not from this answer key.

## Draft v2

- Demo ID: ABI-DEMO-001
- Title: [SIMULATED DEMO ABI-DEMO-001] View delivery status for authorized outlet orders
- Intended user: signed-in retail outlet users in the fictional North-region pilot.
- Outcome: reduce the need to call sales for delivery-status information.
- Current problem: customers contact sales to ask where deliveries are.
- In scope: read-only status on an existing web-portal order detail page for
  authorized outlets and orders placed within the last 30 elapsed days inclusive.
- Out of scope: maps, driver details, predicted delivery times, notifications,
  order changes, new authentication, other regions, older orders.

## Acceptance criteria

- **AC-01 Authorized view:** Given a signed-in pilot user has existing access
  to the order's outlet and the order is within the pilot time window, when
  they open its order detail page and source data is available, then show its
  order reference, source status, and last-updated date/time with timezone.
  Supported demo statuses are Confirmed, Dispatched, Out for delivery, Delivered.
- **AC-02 Access boundary:** Given a user lacks existing authorization for the
  outlet, when they try to access its order, including by direct link, then no
  delivery-status data for that order is disclosed.
- **AC-03 Stale data:** Given a returned source timestamp is more than 30 elapsed
  minutes old, when status is shown, then visibly display "May be out of date"
  with the timestamp. At exactly 30 minutes old, do not apply this stale label.
- **AC-04 Unavailable data:** Given status cannot be retrieved or its source
  timestamp is missing, when the user requests delivery status, then display
  "Status temporarily unavailable" and retain the existing support route.
  Do not fabricate a status or imply that unavailable data is current.
- **AC-05 Pilot boundary:** Given an order is outside the fictional North pilot
  or was placed more than 30 elapsed days ago, when its detail page is viewed,
  then do not expose this pilot delivery-status feature. An order placed exactly
  30 elapsed days ago is included when other access/scope conditions hold.
- **AC-06 Read-only behavior:** Given an eligible user views status, when they
  use this feature, then no order-changing controls are introduced by it.

## Dependencies and open decisions

- Existing order-status source is assumed for the fictional scenario; interface,
  supported timestamps/statuses, availability, and update cadence are unverified.
- Engineering explicitly acknowledges source capability as a feasibility risk
  for refinement, not an established integration or delivery commitment.
- Product follow-up, nonblocking for clarity: establish a delivery-status call
  baseline. No reduction percentage is promised.
- Technical decisions remain with engineering: integration, caching/refresh,
  access enforcement, UI implementation, monitoring, sizing, and delivery plan.

Readiness is **Ready for engineering refinement** only if the actual conversation
has resolved relevant business gaps and both roles reviewed this exact version.
Otherwise retain **Draft for review** or **Blocked** as appropriate.
Review records must reflect what happened; do not copy approvals from this file.

## Expected ADO mapping

| Field | Value |
| --- | --- |
| System.Title | Title above |
| System.Description | HTML with fictional disclaimer, demo ID/version, intent, scope, risks, open decisions, engineering boundaries, and actual review evidence |
| Microsoft.VSTS.Common.AcceptanceCriteria | HTML of the agreed criteria |
| System.Tags | Simulated-Demo; ABI-DEMO-001 |
| System.AreaPath | AgileProject |
| System.IterationPath | AgileProject |

Do not set a sprint, assignee, estimate, priority, parent, or state on create.
Show any server-required additions for approval rather than inventing values.
