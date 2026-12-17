# VulnWatch UK

Vulnerability-intelligence portal that combines CISA's **Known Exploited Vulnerabilities** (KEV) catalogue with FIRST's **EPSS** exploit-likelihood scores, with quick links to NVD, CVE.org, Exploit-DB, AttackerKB and OSV.

**Live site:** https://smcallan.github.io/VulnWatch-UK/

## Daily snapshot

A [GitHub Actions workflow](.github/workflows/daily-snapshot.yml) runs every morning at 06:17 UTC. Each step is its own commit, so the git history doubles as a day-by-day log of what's being exploited:

1. **KEV:** snapshots the full catalogue to [`data/kev.json`](data/kev.json) and notes what's new
2. **EPSS:** fetches scores for every KEV CVE to [`data/epss-kev.json`](data/epss-kev.json)
3. **Top 100:** saves the 100 CVEs most likely to be exploited to [`data/epss-top100.json`](data/epss-top100.json)
4. **Digest:** writes a readable summary to [`digests/`](digests/)
5. **History:** appends daily metrics to [`data/history.csv`](data/history.csv)
6. **README:** refreshes the summary below

The site reads the latest snapshot first, which is fast and same-origin, and falls back to the live feeds if it's missing.

Run it locally with `python3 scripts/snapshot.py` (writes files only) or `--commit` (one commit per step).

## Latest

<!-- digest:start -->
**2026-12-17**

- **KEV catalogue:** 1,850 known exploited vulnerabilities (version 2026.12.16)
- **New since last snapshot:** 22
- **Known ransomware use:** 366
- **EPSS model date:** 2026-12-16

**New since last snapshot**

| CVE | Vendor / product | Vulnerability | Added | Due | Ransomware | EPSS |
|---|---|---|---|---|---|---|
| [CVE-2022-32793](https://nvd.nist.gov/vuln/detail/CVE-2022-32793) | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-16 | 2026-12-19 | Unknown | 1.2% |
| [CVE-2022-26771](https://nvd.nist.gov/vuln/detail/CVE-2022-26771) | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-16 | 2026-12-19 | Unknown | 1.1% |
| [CVE-2024-3157](https://nvd.nist.gov/vuln/detail/CVE-2024-3157) | Google Chromium | Google Chromium Out-of-Bounds Write Vulnerability | 2026-12-16 | 2026-12-30 | Unknown | 0.9% |
| [CVE-2026-120017](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) | SAP NetWeaver AS ABAP and ABAP Platform | SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability | 2026-12-16 | 2026-12-19 | Unknown | 0.4% |
| [CVE-2025-29927](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) | Vercel Next.js | Vercel Next.js Improper Authorization Vulnerability | 2026-12-16 | 2026-12-19 | Unknown | 99.2% |
| … and 17 more | | | | | | |

[Full digest →](digests/2026-12-17.md) · [All digests](digests/)
<!-- digest:end -->

---

Data: [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/). For lawful security research and authorised testing only.
