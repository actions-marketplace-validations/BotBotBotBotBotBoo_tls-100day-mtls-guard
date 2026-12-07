# CertShift — CA/B SC-081 (100-Day TLS) & Chrome `clientAuth` EKU Removal Auditor

Air-gapped, zero-dependency GitHub Action, AI Coding Agent `SKILL.md`, and offline auditor built for platform, SRE, and security teams ahead of the **February 10 – March 15, 2027** public TLS & mTLS cutoffs.

- **Live Air-Gapped SC-081 & mTLS Auditor (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/tls-100day-mtls-guard/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **ShiftOps Suite Hub**: https://botbotbotbotbotboo.github.io/shiftops/

---

## Mandatory 2027 Cutoffs Covered

| Cutoff Date | Mandate | What Breaks |
| --- | --- | --- |
| **2027-02-10** | Sectigo removes `clientAuth` EKU from public TLS | B2B webhooks, VPNs & mTLS using Sectigo public certs |
| **2027-03-01** | DigiCert removes `clientAuth` EKU from public TLS | Renewals/reissues drop `clientAuth` silently |
| **2027-03-15** | Chrome Root Program Policy v1.8 (`serverAuth` only) | All public TLS leaf certs drop `clientAuth` EKU |
| **2027-03-15** | CA/B Forum Ballot SC-081v3 (100-day max validity) | Hardcoded `cert-manager` `renewBefore`, manual DCV & IAM cert uploads |

---

## Free GitHub Action Usage (Zero Network Calls)

```yaml
name: SC-081 100-Day TLS & mTLS Audit
on: [push, pull_request]

jobs:
  certshift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/tls-100day-mtls-guard@v1
        with:
          path: "."
          fail-on-found: "false"
```

---

## Automated `renewBeforePercentage` Jitter & Private PKI Migration Kit

- **CertShift Pro CLI ($29 one-time, instant ZIP download)**: [Get Pro CLI](https://buy.polar.sh/polar_cl_OLUN2owze5Ns89m0Aso4IZ5C0yoMAt3EARye41mRrFS)
- **CertShift Multi-Cluster PKI & Security Team Pack ($149 one-time, white-label)**: [Get PKI Pack](https://buy.polar.sh/polar_cl_ZuEDCgXaEM9MCFF9cKmH9VrgqmceUiaJHd5Ke1ZQX0f)

---

## Security & Privacy

- **Zero Server Uploads**: Audits `cert-manager` YAML, Terraform, NGINX, and Envoy configs strictly in Python 3 stdlib or local browser memory (`CSP: default-src 'none'`).
- **Independent Utility**: Not affiliated with CA/Browser Forum, Google, DigiCert, or Sectigo.
