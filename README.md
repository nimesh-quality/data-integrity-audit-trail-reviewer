# Data Integrity Audit Trail Reviewer

Rule-based review of computerised-system audit trails for pharmaceutical
GMP/GDP data integrity. Parses audit-trail exports (CSV/JSON), flags
suspicious activity, scores ALCOA+ attributes, and produces HTML/JSON
reports with severity, evidence and recommended QA follow-up.

> **Prototype disclaimer:** This is a prototype/pilot tool, **not a
> validated GMP system**. It does not by itself make any system compliant
> with 21 CFR Part 11 or EU GMP Annex 11. Findings require QA
> investigation; absence of findings does not prove compliance. No
> external AI/LLM is used — every flag is a deterministic, explainable rule.

## What it flags

| Rule | Severity | ALCOA+ |
|---|---|---|
| Shared login (same user, 2 workstations within minutes) | Critical | Attributable |
| Generic/shared account (`admin`, `operator`, …) | Major | Attributable |
| Backdating (entry ≥24 h after activity, or before it) | Critical | Contemporaneous |
| Retrospective entry (≥60 min after activity) | Major | Contemporaneous |
| Deletion (critical if no reason documented) | Critical/Major | Complete |
| Audit trail disabled/cleared; system clock changed | Critical | Complete/Consistent |
| Time gap in audit trail (≥12 h) | Major | Complete |
| Out-of-hours / weekend activity | Minor | Contemporaneous |
| Repeated modifications of same record (testing-into-compliance signal) | Major | Accurate |
| Duplicate identical entries | Minor | Accurate |
| Admin/privileged changes (roles, permissions, methods, specs) | Major | Attributable |
| Missing reason for change | Major | Complete |
| Missing old/new values | Major | Complete |
| Failed-login bursts | Major | Attributable |

Each finding includes timestamp, user, record, evidence and a recommended
follow-up. ALCOA+ scoring deducts 15/7/3 points per critical/major/minor
finding from the affected attribute (100 = no findings).

## Input format

CSV or JSON with columns (aliases accepted, e.g. `username`, `batch_id`):

```
timestamp,user,action,record_id,old_value,new_value,reason,workstation,event_time
2026-12-21 09:30:00,jsmith,value_changed,BATCH-1042,98.7,99.1,,QC-PC-01,
```

`event_time` (when the activity actually occurred) is optional; when
present it enables retrospective-entry and backdating detection.

## Run

```bash
# CLI (exit code 2 if critical findings)
python3 src/cli.py data/sample_audit_trail.csv
python3 src/cli.py data/sample_audit_trail.csv --json
python3 src/cli.py data/sample_audit_trail.csv --html report.html

# Web dashboard
python3 src/app.py            # http://127.0.0.1:8790
#   /          paste CSV/JSON and review
#   /sample    review of bundled sample data
#   /api/review  POST raw CSV/JSON -> JSON report

# Tests
python3 tests/test_reviewer.py
```

Python 3 standard library only — no dependencies, no data leaves the machine.

Sample data (`data/sample_audit_trail.csv`, synthetic) deliberately
contains backdating, a deletion without reason, shared-login evidence,
a generic admin account, missing reasons, repeated modifications, a
failed-login burst, out-of-hours entry and audit-trail time gaps:
21 events → 3 critical, 10 major, 2 minor, ALCOA+ 87/100.

## Regulatory references

- **MHRA GxP Data Integrity Guidance** — ALCOA+ principles, audit-trail
  review expectations, data governance.
- **21 CFR Part 11** — §11.10(d) limiting system access to authorised
  individuals; §11.10(e) secure, computer-generated, time-stamped audit
  trails recording operator entries/actions, date/time, and not obscuring
  previously recorded information; §11.10(g) authority checks.
- **EU GMP Annex 11** — §9 audit trails (capture creation/change/deletion,
  reason for change, regular review); §12 security / access control;
  §14 electronic signatures. Note: revised Annex 11 was in consultation
  in 2025 — verify current EudraLex text before GMP use.
- **EU GMP Chapter 4** (documentation) and **Chapter 1** (PQS, data
  integrity as part of quality management); **ICH Q9** risk-based review
  frequency; **FDA Data Integrity and Compliance With Drug cGMP**
  guidance (2018) — shared logins, audit-trail review, second-person review.
- US FDA Form 483 data-integrity observations commonly cite shared
  logins, deleted data, backdating and absent audit-trail review — the
  exact patterns this tool screens for.

## Honest limitations / roadmap

- Rule-based screening only; it cannot judge intent or replace QA
  investigation, SOPs, training, or second-person audit-trail review.
- No direct connectors to LIMS/CDS/ERP audit trails yet (CSV/JSON import).
- No user accounts, e-signatures, or persistent storage in this prototype.
- Validation (IQ/OQ/PQ), access control, backup/archive and SOPs would be
  required before any regulated production use.
- Roadmap: vendor export adapters, trend reporting across review periods,
  deviation/CAPA linkage, configurable site working-hours/shift patterns.

## Licence

MIT — see LICENSE.
