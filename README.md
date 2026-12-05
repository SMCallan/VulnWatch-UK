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
**2026-12-05**

- **KEV catalogue:** 1,814 known exploited vulnerabilities (version 2026.12.04)
- **New since last snapshot:** 3
- **Known ransomware use:** 362
- **EPSS model date:** 2026-12-04

**New since last snapshot**

| CVE | Vendor / product | Vulnerability | Added | Due | Ransomware | EPSS |
|---|---|---|---|---|---|---|
| [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Microsoft Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | 2026-12-04 | 2026-12-07 | Unknown | 1.5% |
| [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Ping Identity PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | 2026-12-04 | 2026-12-07 | Unknown | 0.7% |
| [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Ping Identity PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | 2026-12-04 | 2026-12-07 | Unknown | 0.6% |

[Full digest →](digests/2026-12-05.md) · [All digests](digests/)
<!-- digest:end -->

---

Data: [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/). For lawful security research and authorised testing only.
