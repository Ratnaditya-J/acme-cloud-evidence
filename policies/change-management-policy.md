# Change Management Policy

**Document ID:** POL-CM-2024-007
**Version:** 2.4
**Effective Date:** 2025-06-01
**Review Date:** 2026-01-15
**Owner:** Director of Engineering, Acme Cloud
**Classification:** Internal

## 1. Purpose

Establish a controlled process for managing changes to Acme Cloud production systems, ensuring stability, security, and auditability of all modifications.

## 2. Scope

All changes to production infrastructure, application code, database schemas, network configurations, and security controls.

## 3. Change Categories

### Standard Changes (Pre-Approved)
- Dependency version bumps (patch level only)
- Documentation updates
- Non-production environment changes
- Approved pipeline: auto-merge after CI passes

### Normal Changes
- Feature deployments
- Configuration changes
- Infrastructure modifications
- Requires: 1 peer review + 1 team lead approval

### Emergency Changes
- Security patches for CVE severity ≥ 7.0
- Production incident remediation
- Requires: 1 approval (any senior engineer) + post-deployment review within 48 hours
- Must be logged in PagerDuty incident timeline

## 4. Change Process

### 4.1 Request
- All changes submitted as GitHub Pull Requests
- PR template requires: description, risk assessment, rollback plan, test evidence
- Linked to Jira ticket for traceability

### 4.2 Review
- Minimum 1 peer code review for all changes
- Security review required for: auth changes, data model changes, API surface changes, dependency additions
- CODEOWNERS enforced for sensitive directories (`/infra`, `/security`, `/auth`)

### 4.3 Testing
- CI pipeline must pass: unit tests, integration tests, security scan (Snyk), lint
- Staging deployment + smoke test required for Normal and Emergency changes
- Load testing required for changes affecting >10% of request paths

### 4.4 Deployment
- Blue-green deployments via ArgoCD
- Canary rollout: 5% → 25% → 50% → 100% over 30 minutes
- Automated rollback on error rate >1% or p99 latency >500ms
- Deploy windows: Mon-Thu 09:00-16:00 UTC (exceptions require on-call approval)

### 4.5 Post-Deployment
- Deployment notification in #eng-deploys Slack channel
- 15-minute monitoring period (deployer watches dashboards)
- Deployment record auto-created in change log

## 5. Audit Trail

- All PRs retain full history (commits, reviews, approvals, CI results)
- Deployment events logged in Datadog with PR reference
- Change advisory board (CAB) reviews weekly change summary every Monday
- Monthly change metrics reported to leadership: volume, failure rate, MTTR

## Revision History

| Version | Date       | Author        | Changes                               |
|---------|------------|---------------|---------------------------------------|
| 2.4     | 2025-06-01 | R. Patel      | Added canary rollout requirements     |
| 2.3     | 2025-02-01 | R. Patel      | Added emergency change process        |
| 2.2     | 2024-09-01 | A. Kim        | CODEOWNERS enforcement                |
| 2.0     | 2024-04-01 | A. Kim        | Migrated to GitOps model              |
