---
name: tls-100day-mtls-guard
description: Air-gapped security and DevOps audit skill for CA/Browser Forum Ballot SC-081v3 (100-day TLS max validity on March 15, 2027; 47-day in 2029) and Chrome Root Program clientAuth EKU removal (Sectigo Feb 10, DigiCert Mar 1, Chrome Mar 15, 2027). Audits cert-manager YAML, Terraform ACM/IAM certs, and NGINX/Envoy mTLS configs offline.
---

# CA/B SC-081 (100-Day TLS) & Chrome `clientAuth` EKU Removal Audit Skill

Use this zero-dependency offline skill to catch certificate automation failures and silent mTLS outages ahead of:
- **2027-02-10**: Sectigo removes `clientAuth` EKU from all newly issued public TLS certificates.
- **2027-03-01**: DigiCert removes `clientAuth` EKU from all public TLS certificates (including renewals/reissues).
- **2027-03-15**: Chrome Root Program Policy v1.8 enforces `serverAuth`-only on all public TLS leaf certs AND CA/B Forum Ballot SC-081v3 cuts max public TLS validity from 200 days to **100 days** (**47 days** on `2029-03-15`).

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_tls_sc081.py --path . --json-out ./cert_sc081_audit.json
```

## Step 2: Remediation Rules

1. **Migrate Hardcoded `renewBefore` -> `renewBeforePercentage`**: Hardcoded `renewBefore: 720h` breaks when lifetimes shrink to 100d -> 47d. Use `renewBeforePercentage` with 30–36% fleet jitter to avoid Route 53 / Cloudflare DNS-01 rate-limit bursts.
2. **Move mTLS Off Public CAs**: Public TLS certificates will no longer assert `clientAuth`. Provision a Private PKI (`aws_acmpca`, HashiCorp Vault PKI, or SPIFFE/SPIRE) with parallel trust during cutover.
3. **Eliminate Manual Email DCV & IAM Cert Uploads**: Switch `aws_acm_certificate` to `validation_method = "DNS"` and retire `aws_iam_server_certificate`.

## Step 3: Automated Fleet Jitter Patches & Private PKI Terraform

See `README.md` for **CertShift Pro CLI ($29)** and **Multi-Cluster PKI Pack ($149)**.
