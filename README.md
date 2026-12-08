# ADR Seriousness & Case Classification

Seriousness and expectedness classification of 25 fictional, de-identified ICSR
case narratives (SYN-PV-005 to SYN-PV-029), applying ICH E2A criteria, with
reporting route and timeline assigned per case.

## Deliverables
- [`seriousness_assessment_report.md`](./seriousness_assessment_report.md) — the Serious vs Non-Serious Case Assessment Report: framework, method, results, flagged classifications, timeline rules, limitations.
- [`classification_matrix.md`](./classification_matrix.md) — the full 25-case classification matrix and the seriousness × expectedness cross-tabulation.

## Headline findings
- **20 of 25 cases are Serious** (13 medically important, 7 hospitalisation);
  **5 are Non-serious.**
- **22 of 25 are Expected (known)**; **3 are Unexpected** (SYN-PV-008, 016, 024).
- **Only 1 of 25 cases falls in the Serious + Unexpected cell** (SYN-PV-024,
  losartan/fatigue, hospitalisation, unexpected) and therefore requires
  **expedited 15-day reporting**. The other 24 are periodic-reporting cases.
- **No case meets the death, life-threatening, disability or congenital anomaly
  criteria.**
- **Day 0 cannot be established for any case** — the dataset contains no receipt
  date — so every timeline here is the applicable *rule*, not a calculated due
  date.
- 4 cases recorded as "Medically important" carry reactions whose basis for that
  classification is not stated in the source and would require justification.

## Scope
Seriousness and expectedness classification and reporting-route assignment only.
No causality assessment, no signal evaluation, and no benefit-risk judgement is
performed. Seriousness is not severity.

## Limitations
No receipt dates (Day 0 unknown); no admission dates or narrative detail behind
any seriousness call; medical history absent in all 25 cases; 15 cases have
unknown sex; 6 cases show a coded dechallenge field that contradicts the
narrative outcome.

All cases and identifiers are fictional. Not clinical care, not a regulatory submission.
