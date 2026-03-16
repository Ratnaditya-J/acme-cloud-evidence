# Third-Party Vendor Security Review — 2025

**Document ID:** ASM-VR-2025-001
**Review Period:** 2025-01-01 to 2025-12-31
**Performed by:** Security & Compliance Team
**Classification:** Confidential

## Vendor Inventory (Critical & High-Risk)

| Vendor | Service | Risk Tier | SOC 2 | Last Review | Status |
|--------|---------|-----------|-------|-------------|--------|
| AWS | Cloud infrastructure | Critical | Type II (2025-09) | 2025-10-15 | ✅ Approved |
| Datadog | Monitoring & SIEM | Critical | Type II (2025-06) | 2025-07-20 | ✅ Approved |
| Okta | Identity & SSO | Critical | Type II (2025-08) | 2025-09-10 | ✅ Approved |
| Stripe | Payment processing | Critical | PCI-DSS L1 + SOC 2 | 2025-04-15 | ✅ Approved |
| GitHub | Source control | High | SOC 2 Type II (2025-07) | 2025-08-05 | ✅ Approved |
| Snowflake | Data warehouse | High | SOC 2 Type II (2025-05) | 2025-06-12 | ✅ Approved |
| PagerDuty | Incident management | High | SOC 2 Type II (2025-03) | 2025-04-18 | ✅ Approved |
| Snyk | Security scanning | Medium | SOC 2 Type II (2025-04) | 2025-05-20 | ✅ Approved |
| Proofpoint | Email security | Medium | SOC 2 Type II (2025-06) | 2025-07-15 | ✅ Approved |

## Review Process

1. **Annual SOC 2 report review** — Verify Type II report covers current period, review complementary user entity controls (CUECs)
2. **Security questionnaire** — SIG Lite questionnaire for new vendors; delta review for renewals
3. **Contract review** — Verify data processing agreement, breach notification clause (≤72 hours), right to audit
4. **Continuous monitoring** — SecurityScorecard rating tracked monthly (threshold: B+ minimum)

## Findings

- **AWS:** No exceptions noted. CUECs implemented (encryption at rest, VPC isolation, CloudTrail enabled).
- **Datadog:** One CUEC gap identified (log retention configured for 15 days vs. recommended 30 days). Remediated 2025-08-01.
- **Okta:** No exceptions. MFA enforced for all admin accounts per CUEC requirements.

## Upcoming Reviews

| Vendor | Next Review | Trigger |
|--------|-------------|---------|
| AWS | 2026-04 | Annual + new SOC 2 report |
| Datadog | 2026-03 | Contract renewal |
| Stripe | 2026-04 | Annual |
