# Access Control Policy

**Document ID:** POL-AC-2024-003
**Version:** 3.2
**Effective Date:** 2025-08-01
**Review Date:** 2026-02-01
**Owner:** VP Engineering, Acme Cloud
**Classification:** Internal

## 1. Purpose

This policy establishes requirements for controlling access to Acme Cloud information systems, ensuring that only authorized personnel can access resources appropriate to their role.

## 2. Scope

Applies to all employees, contractors, and third-party users who access Acme Cloud production systems, staging environments, and internal tooling.

## 3. Access Control Requirements

### 3.1 Principle of Least Privilege
All access grants must follow least-privilege principles. Users receive only the minimum permissions required to perform their job functions.

### 3.2 Authentication
- All production systems require multi-factor authentication (MFA)
- SSO via Okta is mandatory for all internal applications
- Service accounts use short-lived tokens (max 1 hour) with automatic rotation
- API keys must be scoped to specific services and rotated every 90 days

### 3.3 Authorization
- Role-based access control (RBAC) is enforced across all systems
- Four standard roles: viewer, operator, auditor, admin
- Role assignments require manager approval and Security team review
- Privileged access (admin, root, superuser) requires VP-level approval and is time-boxed to 4 hours

### 3.4 Access Reviews
- Quarterly access reviews for all production systems (Q1, Q2, Q3, Q4)
- Monthly review for privileged/admin access
- Automated deprovisioning within 24 hours of employee termination
- Annual recertification of all service accounts

## 4. Password Requirements

- Minimum 14 characters
- Must include uppercase, lowercase, number, and special character
- No reuse of last 12 passwords
- Account lockout after 5 failed attempts (30-minute cooldown)

## 5. Remote Access

- VPN required for all access to internal networks
- Split-tunnel VPN prohibited; all traffic routed through corporate gateway
- Device compliance check (OS patch level, disk encryption, endpoint protection) required before VPN connection

## 6. Monitoring

- All authentication events logged to centralized SIEM (Datadog)
- Failed login attempts trigger alerts after 3 consecutive failures
- Privileged session recording enabled for all admin access
- Logs retained for 13 months minimum

## 7. Exceptions

Exceptions to this policy require written approval from the CISO and must be reviewed quarterly. All exceptions are tracked in Jira (project: SEC-EXCEPTIONS).

## Revision History

| Version | Date       | Author        | Changes                          |
|---------|------------|---------------|----------------------------------|
| 3.2     | 2025-08-01 | J. Martinez   | Added service account rotation   |
| 3.1     | 2025-03-15 | J. Martinez   | Updated MFA requirements         |
| 3.0     | 2024-11-01 | S. Chen       | Major revision for SOC 2 prep    |
| 2.0     | 2024-01-15 | S. Chen       | Added RBAC framework             |
