# Penetration Test Summary — Q4 2025

**Engagement ID:** PT-2025-Q4-001
**Performed by:** NCC Group
**Test Period:** 2025-11-04 to 2025-11-15
**Report Date:** 2025-12-01
**Classification:** Confidential

## Scope

- External attack surface: api.acmecloud.io, app.acmecloud.io, *.acmecloud.io
- Internal network: Engineering VPC, staging environment
- Cloud infrastructure: AWS us-east-1, us-west-2 (production accounts)
- API endpoints: REST API v2, GraphQL endpoint, WebSocket connections

## Methodology

OWASP Testing Guide v4.2, PTES, NIST SP 800-115. Black-box external, gray-box internal.

## Findings Summary

| Severity | Count | Remediated | Open |
|----------|-------|------------|------|
| Critical | 0     | 0          | 0    |
| High     | 1     | 1          | 0    |
| Medium   | 3     | 3          | 0    |
| Low      | 5     | 4          | 1    |
| Info     | 8     | N/A        | N/A  |

## Critical/High Findings

### HIGH-001: Insecure Direct Object Reference in Billing API
- **Endpoint:** `GET /api/v2/invoices/{invoice_id}`
- **Description:** Authenticated users could access invoices belonging to other organizations by enumerating invoice IDs
- **CVSS:** 7.5 (High)
- **Remediated:** 2025-11-20 (PR #4521) — Added organization-scoped authorization check
- **Verified:** 2025-11-22 by NCC Group retest

## Medium Findings

### MED-001: Missing Rate Limiting on Authentication Endpoint
- **Endpoint:** `POST /api/v2/auth/login`
- **Remediated:** 2025-11-25 — Added rate limiting (10 req/min per IP)

### MED-002: Verbose Error Messages in GraphQL
- **Endpoint:** `/graphql`
- **Remediated:** 2025-12-01 — Disabled introspection in production, sanitized error responses

### MED-003: S3 Bucket Policy Overly Permissive
- **Resource:** `acme-staging-artifacts` bucket
- **Remediated:** 2025-11-18 — Restricted to VPC endpoint access only

## Open Items

### LOW-005: HTTP Security Headers Missing on Marketing Site
- **Resource:** www.acmecloud.io (static marketing site, no sensitive data)
- **Risk acceptance:** Approved by CISO (2025-12-05), tracked as SEC-EXCEPTIONS-142
- **Planned fix:** Q1 2026 marketing site redesign

## Next Assessment

Scheduled: Q2 2026 (April). Vendor: Pending RFP (evaluating NCC Group, Bishop Fox, Trail of Bits).
