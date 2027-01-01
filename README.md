<p align="center">
  <a href="https://ag.tavardt.com/au/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Exposed Files & Privacy Act NDB & OAIC Auditor

[![CI](https://github.com/TAVARDT-Australia/exposed-files-ndb-oaic-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Australia/exposed-files-ndb-oaic-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/au/exposed-files-scanner/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Australian Privacy Act 1988 Notifiable Data Breaches (NDB) scheme (OAIC 30-day assessment) and ACSC Essential Eight perimeter hygiene.

***

## 1. Critical Routes & Soft-404 False-Positive Filtering

Unlike naive scanners that only check HTTP 200, this auditor validates content signatures (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) and discards HTML soft-404 pages.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.com.au
python scanner.py https://your-site.com.au --markdown --strict
```

```text
============================================================================
  TAVARDT: Exposed Files & Privacy Act NDB & OAIC Auditor
============================================================================
  Target: https://your-site.com.au
  Score:  [####################] 100/100 (Grade A+)
  Status: SECURE (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Australia/exposed-files-ndb-oaic-auditor@v1
        with:
          target: https://your-site.com.au
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this help prevent Notifiable Data Breaches (NDB) in Australia?

Under the Privacy Act 1988 NDB scheme, eligible data breaches must be assessed within 30 days and notified to the OAIC. Detecting exposed `.env`, `.sql`, or `.git` files prevents unauthorised access before it escalates.

### 2. How does it avoid false positives on SPA catch-all routes?

It validates file signatures (`ref:` in `.git/HEAD`, `KEY=VALUE` in `.env`, SQL statements in `.sql`) and discards HTML soft-404 pages.

### 3. What should Australian teams do if a secret file is exposed?

Remove the file from public directories, harden web server/WAF rules, and rotate all exposed API keys and credentials immediately.

### 4. Can this gate Pull Requests in GitHub Actions?

Yes. Use `strict: "true"` in the Action to fail any build where an exposed file is confirmed.

### 5. Is the scan non-destructive?

Yes. It runs 12 read-only HTTP GET checks with zero exploitation payloads.

***

## Useful Links

* **Free Web Scanner:** https://tools.tavardt.com/au/exposed-files-scanner/
* **Corporate Portal:** https://ag.tavardt.com/au/
* **Technical Contact:** https://ag.tavardt.com/au/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
