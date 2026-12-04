# The Aequitas Foundation — Standards & RFC Governance

Public standards, Requests for Comment (RFCs), and open community governance proposals maintained by **The Aequitas Foundation, Inc.** (Delaware Non-Stock Corporation, IRC § 501(c)(6)).

This repository is the public forum where **Member-Governed Communities (MGCs)**, legal scholars, auditors, and certified governance software platforms collaborate on:
- **Governance Track Specifications** (Tracks #1–#7)
- **Zero-PII Cryptographic Receipt & Hashing Standards**
- **Platform Relayer Certification & Parity Rules**
- **Evidentiary & Self-Authentication Formats** (`FRE 902(11)/(13)`, `Fla. Stat. §§ 90.902(11), 90.803(6)`)

> **Zero-PII Public Forum Rule:** Never post homeowner names, unit addresses, account balances, private dispute exhibits, or personally identifiable information (PII) in Issues, Pull Requests, or Discussions. Any submission containing member PII will be removed immediately.

## Repository Structure

```text
aequitas-governance/
├── rfcs/
│   ├── 0000-template.md       # Canonical RFC template
│   └── 0001-rfc-process.md    # Formal Aequitas RFC & public comment lifecycle
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── rfc-proposal.md    # Pre-RFC proposal & discussion template
│   └── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── README.md
```

## RFC Lifecycle

1. **Pre-RFC Discussion (GitHub Issue)** — Open an issue using the *RFC Proposal* template to gather early feedback on scope, statutory alignment, and Zero-PII impact.
2. **Draft (Pull Request)** — Copy `rfcs/0000-template.md` into `rfcs/XXXX-short-title.md` and submit a Pull Request.
3. **Public Comment Period** — Substantive standards RFCs remain open for a minimum **30-day public comment period** so boards, members, attorneys, and competing platforms can review equally.
4. **Standards Review & Adoption** — After addressing public comments and verifying commercial neutrality, the Foundation's multi-class Standards Committee / Board votes to mark the RFC `Adopted`, `Deferred`, or `Withdrawn`.

## Related Institutional Resources

- **Institutional Web Portal:** `https://aequitasnexus.foundation` ([`aequitas-foundation-web`](https://github.com/aequitasnexusfoundation/aequitas-foundation-web))
- **Standalone Public Verifier:** `https://verify.aequitasnexus.foundation`
- **General Inquiries:** `info@aequitasnexus.foundation`
- **Platform Certification Desk:** `certify@aequitasnexus.foundation`
