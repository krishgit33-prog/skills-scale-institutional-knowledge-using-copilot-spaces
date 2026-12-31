# OctoAcme — Risk Management & Communication

## Purpose
Explain how to identify, manage, and communicate risks and dependencies.

## Risk Register
Maintain a simple table with:
- ID
- Description
- Impact (High/Med/Low)
- Likelihood (High/Med/Low)
- Owner
- Mitigation plan
- Status

## Risk Lifecycle
- Identify: during planning and ongoing execution
- Assess: estimate impact and likelihood
- Mitigate: reduced via actions, contingency plans
- Monitor: review at weekly syncs and update status

## Stakeholder Communication
- Identify stakeholder groups and communication needs (e.g., engineering, sales, support)
- Provide regular updates (weekly or milestone-based)
- Use a single source of truth (project README or release doc) for status

## Communication Templates
Weekly Status Template:
- Progress this week:
- Next steps:
- Risks & blockers:
- Ask / decisions needed:

Incident Communication
- Triage summary
- Actions being taken
- Expected timeline
- Post-incident blameless retrospective scheduled

## Escalation Paths
- Team-level -> PM -> Product Lead -> Sponsor
- For security incidents, follow the security incident runbook and notify Security on-call

## Decision Ownership
Use a shared decision log with the date, context, options considered, decision, owner, approvers, rationale, and follow-up actions.

| Decision type | Recommended owner | Approvers or consulted roles |
| --- | --- | --- |
| Customer outcome and backlog priority | Product Manager | Sponsor, stakeholders, Technical Lead |
| Delivery scope, schedule, and dependencies | Project Manager | Product Manager, Technical Lead |
| Technical approach and implementation trade-offs | Technical Lead | Developers, QA, Product Manager |
| Release timing and go/no-go evidence | Project Manager | Product Manager, Technical Lead, QA Lead |
| Risk acceptance or mitigation change | Risk owner | Project Manager, Product Manager, Sponsor when impact exceeds tolerance |
| Production rollback or incident response | Incident Commander or on-call owner | Technical Lead, Security, Support/Operations |

Escalate decisions when they exceed delegated authority, change approved scope or commitments, create high customer impact, or require cross-team approval. Record the decision before implementation where practical, and communicate the outcome in the next status update.

## Escalation Response Targets
- Team-level blocker: raise in the daily standup; resolve or assign an owner the same day.
- Cross-team or delivery-impacting issue: the PM or risk owner escalates to the dependent team and Product Lead within one business day.
- Sponsor decision or major commitment change: the PM prepares context and options, then requests a decision within the agreed stakeholder cadence or sooner for material impact.
- Security or severe production incident: follow the incident runbook immediately, notify Security and the incident owner, and bypass normal cadence.

## Incident Communication Template
- Severity and affected customers/services:
- Triage summary and current impact:
- Actions being taken:
- Incident owner and decision authority:
- Expected next update time:
- Mitigations, rollback options, and dependencies:
- Post-incident retrospective owner and timing:
