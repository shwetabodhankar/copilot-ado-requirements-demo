# Product-to-engineering Copilot demo

Fictional beverage-distribution scenario for an initial show-and-tell. Nothing
here represents AB InBev's actual systems, requirements, policies, or approval.
No Azure DevOps work item has been created by preparing this pack.

## Start here

1. Follow [desktop app setup](setup/desktop-app.md).
2. Use the [presenter script](demo/presenter-script.md) in a fresh session.
3. Keep the [expected draft](demo/expected-draft.md) for comparison, not as input
   to the initial conversation.

## What is included

| Component | Purpose |
| --- | --- |
| [Copilot instructions](.github/copilot-instructions.md) | Scope, safety, and behavior; also suitable for the app's repository Instructions field |
| [Requirement refinement skill](.github/skills/requirement-refinement/SKILL.md) | Adaptive questioning, drafting, review, and conditional ADO submission |
| [Simulated working agreement](.github/skills/requirement-refinement/references/working-agreement.md) | Fictional readiness expectations and engineering boundaries |
| [Draft template](.github/skills/requirement-refinement/references/draft-template.md) | Consistent draft and write-preview shape |
| [Read-only MCP configuration](.github/mcp.json) | Remote Azure DevOps MCP, with writes disabled |
| [Write-enabled example](setup/mcp-write-enabled.example.json) | Narrower write-capable configuration to enable deliberately |
| [Presenter script and checks](demo/presenter-script.md) | Role-play, prompts, negative cases, and evaluation |

## Target and verification

- Organization: `sbodhankar0209`
- Project: `AgileProject`
- Project URL: <https://dev.azure.com/sbodhankar0209/AgileProject>
- Project ID: `74723002-77d2-4152-a707-b9dd8e0e8be3`
- Team: `AgileProject Team`
- Work item type: `User Story`
- Verified through this assistant session's MCP on 2026-12-03: project identity,
  enabled User Story type, Title/Description/Acceptance Criteria/Tags/Area Path/
  Iteration Path fields, default area `AgileProject`, and root backlog iteration.
- The team's default iteration is Sprint 1. This demo explicitly targets the
  root backlog iteration `AgileProject`, not a sprint commitment.
- Desktop app sign-in, skill discovery, and its own MCP connection still require
  the checks in the setup guide. Success in this assistant session does not
  establish that the separate desktop app is connected.

## Important limits

Instructions and skills guide behavior; they do not enforce security or prove
two people approved. Read-only MCP filtering disables writes through that server
connection, not through every other tool the user may have. For the live demo,
leave broad auto-approval off and review the actual write tool request.

This is a facilitator-led role-play, not durable multi-user workflow software.
Production would need authenticated reviewers, version-bound persisted approvals,
server-side write gating, audit, concurrency handling, and idempotency.
