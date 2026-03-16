# Data Classification Policy

**Document ID:** POL-DC-2025-002
**Version:** 1.3
**Effective Date:** 2025-07-01
**Review Date:** 2026-01-01
**Owner:** CISO, Acme Cloud
**Classification:** Internal

## 1. Classification Levels

| Level | Label | Description | Examples |
|-------|-------|-------------|----------|
| 1 | **Public** | No business impact if disclosed | Marketing materials, public docs, open-source code |
| 2 | **Internal** | Low impact; internal use only | Internal wikis, team meeting notes, non-sensitive configs |
| 3 | **Confidential** | Moderate impact; need-to-know | Customer metadata, financial projections, architecture docs |
| 4 | **Restricted** | Severe impact; strict access | PII/PHI, encryption keys, credentials, source code (proprietary) |

## 2. Handling Requirements

### Storage
- **Public/Internal**: Any approved storage system
- **Confidential**: Encrypted at rest (AES-256), access-logged storage only
- **Restricted**: Encrypted at rest + in transit, hardware-backed key management (AWS KMS), access requires MFA

### Transmission
- **All levels**: TLS 1.2+ required for transmission
- **Confidential/Restricted**: End-to-end encryption for email (S/MIME or PGP)
- **Restricted**: No transmission via Slack, email attachments, or shared drives; use approved secure transfer only

### Retention & Disposal
- **Customer data**: Retained per contract terms; deleted within 30 days of contract termination
- **Audit logs**: 13 months minimum (SOC 2 requirement)
- **Restricted data**: Cryptographic erasure on disposal; physical media destruction (NIST 800-88)

## 3. Labeling

All documents must include classification level in header/metadata. Code repositories tagged in `.github/CLASSIFICATION` file. Database tables annotated in data catalog (Amundsen).

## 4. Annual Review

Data owners must review and reaffirm classification of all assets annually. Last review completed: 2025-12-15 (94% of assets reviewed on schedule).
