# Incident Response Plan

**Document ID:** POL-IR-2024-011
**Version:** 2.1
**Effective Date:** 2025-09-01
**Review Date:** 2026-03-01
**Owner:** CISO, Acme Cloud
**Classification:** Internal

## 1. Purpose

Define Acme Cloud's process for detecting, responding to, and recovering from security incidents to minimize impact and ensure regulatory compliance.

## 2. Incident Severity Classification

| Severity | Criteria | Response Time | Example |
|----------|----------|---------------|---------|
| SEV-1 (Critical) | Data breach, full service outage, active compromise | 15 minutes | Customer data exfiltration, ransomware |
| SEV-2 (High) | Partial outage, privilege escalation, vulnerability exploitation | 30 minutes | API degradation >50% users, unauthorized admin access |
| SEV-3 (Medium) | Security policy violation, suspicious activity | 4 hours | Failed MFA brute force, anomalous data access pattern |
| SEV-4 (Low) | Policy exception, minor misconfiguration | 24 hours | Expired certificate (non-prod), unused admin account |

## 3. Incident Response Team

| Role | Primary | Backup | Contact |
|------|---------|--------|---------|
| Incident Commander | On-call SRE Lead | VP Engineering | PagerDuty rotation |
| Security Lead | CISO | Senior Security Eng | PagerDuty rotation |
| Communications | Head of Customer Success | CEO | Direct page |
| Legal | General Counsel | External counsel (Wilson Sonsini) | Email + phone |

## 4. Response Phases

### 4.1 Detection & Triage
- Automated alerts from Datadog, Falco, GuardDuty
- Employee reporting via #security-incidents Slack channel or security@acmecloud.io
- SOC monitoring (CloudStrike Falcon) 24/7 with 15-minute acknowledgment SLA
- Triage within 30 minutes: classify severity, assign IC, open incident channel

### 4.2 Containment
- Isolate affected systems (network segmentation, credential rotation)
- Preserve forensic evidence (snapshot affected instances, preserve logs)
- Activate war room (Zoom bridge + dedicated Slack channel: #inc-YYYYMMDD-NNN)
- Communicate status to stakeholders every 30 minutes for SEV-1/2

### 4.3 Eradication
- Remove threat actor access
- Patch exploited vulnerabilities
- Rotate all potentially compromised credentials
- Verify no persistence mechanisms remain

### 4.4 Recovery
- Restore from known-good backups if needed
- Gradual service restoration with enhanced monitoring
- Verify data integrity (checksums, reconciliation)
- Customer communication for SEV-1/2 (status page, email, account managers)

### 4.5 Post-Incident
- Blameless postmortem within 5 business days
- Root cause analysis (RCA) documented in Confluence
- Action items tracked in Jira (project: SEC-INCIDENTS)
- Lessons learned shared in monthly engineering all-hands
- Policy/process updates implemented within 30 days

## 5. Notification Requirements

| Event | Notify | Timeline |
|-------|--------|----------|
| Confirmed data breach | Affected customers | 72 hours (GDPR), 60 days (state laws) |
| Material security incident | Board of Directors | 48 hours |
| Law enforcement involvement | General Counsel | Immediately |
| Regulatory reporting | Compliance team → regulators | Per applicable law |

## 6. Testing

- Tabletop exercises: quarterly (all severity levels)
- Full simulation: annually (SEV-1 scenario with external red team)
- Last exercise: 2025-12-10 (ransomware scenario, 47 participants)
- Next exercise: 2026-03-20 (supply chain compromise scenario)

## Revision History

| Version | Date       | Author     | Changes                          |
|---------|------------|------------|----------------------------------|
| 2.1     | 2025-09-01 | M. Okafor  | Added tabletop exercise schedule |
| 2.0     | 2025-04-01 | M. Okafor  | Complete rewrite for SOC 2       |
| 1.5     | 2024-08-01 | J. Martinez| Added severity matrix            |
