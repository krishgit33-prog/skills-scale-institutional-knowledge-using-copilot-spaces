# OctoAcme — Release & Deployment Guide

## Purpose
Standardize how OctoAcme releases features to production to reduce risk and improve observability.

## Release Types
- Patch: hotfixes addressing critical production issues
- Minor: incremental features and improvements
- Major: significant functionality or breaking changes

## Pre-release requirements
- All acceptance criteria met and PRs merged
- Passing CI and security scans
- Release notes drafted
- Rollback / mitigation plan documented
- Smoke tests prepared

## Deployment Checklist
- [ ] Deployment window scheduled (if needed)
- [ ] Backup or snapshot (if applicable)
- [ ] Deploy to staging and run smoke tests
- [ ] Deploy to production (automated pipeline preferred)
- [ ] Run post-deploy verifications
- [ ] Announce release to stakeholders and support

## Rollback & Incident Playbook
- If a deployment fails or causes a critical issue:
  - Assign an incident owner and classify impact and severity
  - Notify on-call, Security where applicable, Support/Operations, and stakeholders
  - Capture a timestamped incident timeline and send the first update promptly
  - Roll back to the last known-good release when the release is the likely cause and rollback criteria are met
  - Preserve evidence and logs before remediation changes where possible
  - Triage root cause and capture follow-up actions in the backlog

## Severity and Rollback Guidance
- Sev 1: widespread or severe customer impact, data risk, or critical service loss. Page the incident owner, engage Security/Support/Operations immediately, and consider rollback as the first mitigation.
- Sev 2: significant but contained impact or major degradation. Assign an incident owner, provide frequent updates, and set a rollback or mitigation decision deadline.
- Sev 3: limited impact with a workable workaround. Track through the normal incident process and decide whether rollback or a follow-up fix is safer.

Rollback is generally preferred when the release is identified as the primary cause, the rollback is known to be safe, and user impact is increasing faster than a fix can be verified. The Technical Lead recommends rollback, the incident owner authorizes the action, and stakeholder communications explain customer impact and recovery status.

## Post-Deploy Verification
- Confirm health checks and key service indicators
- Run critical end-to-end smoke tests
- Verify usage, error, latency, and security signals
- Confirm Support/Operations has release and rollback information
- Record evidence, owners, and unresolved risks in the release record

## Release Notes Template
- Release name / number:
- Date:
- Summary:
- Notable changes:
- Migration steps (if any):
- Known issues:
