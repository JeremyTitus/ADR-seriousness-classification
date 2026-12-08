# Serious vs Non-Serious Case Assessment Report
## ICH E2A seriousness and expectedness classification

**Repository:** adr-seriousness-classification
**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Cases assessed:** 25 (SYN-PV-005 to SYN-PV-029)
**Framework:** ICH E2A clinical safety data management — definitions and standards
for expedited reporting
**Disclaimer:** All cases and identifiers are fictional. This is educational
analysis, not clinical care or a regulatory submission.

---

## 0. Glossary

| Term | Meaning as used here |
|---|---|
| Seriousness | Regulatory category under ICH E2A. A case is serious if it meets ≥1 of six criteria: death, life-threatening, hospitalisation/prolongation, disability/incapacity, congenital anomaly, medically important. |
| Severity | Clinical intensity (mild/moderate/severe). **Not** the same as seriousness, and **not** scored in this report. |
| Expectedness | Whether the reaction is listed in the Reference Safety Information (here, Synthetic Core Data Sheet v1.0). Known = listed; Unexpected = not listed, or more severe/frequent than listed. |
| ICH E2A | International guideline defining seriousness criteria and expedited reporting standards. |
| Expedited reporting | Fast-track individual case submission within a fixed clock (7 or 15 calendar days). |
| Periodic reporting | Aggregate submission at intervals (PSUR/PBRER). |
| Day 0 | Date the company or authority first receives the four minimum ICSR criteria. The reporting clock starts here. |
| RSI | Reference Safety Information — the approved label used to judge expectedness. |
| Medically important | ICH E2A criterion 6: an event that is not death/life-threatening/hospitalisation/disability/congenital anomaly but may jeopardise the patient and may require intervention to prevent one of those outcomes. |
| Quad cell | The seriousness × expectedness cell a case falls into. |
| Signal | A new, unexpected, serious event appearing disproportionately. Not assessed here. |
| Causality | Whether the drug caused the event. Independent of seriousness; not assessed here. |

---

## 1. Objective

Classify each case as serious or non-serious against the ICH E2A criteria, record
its expectedness against the reference safety information, place it in the
seriousness × expectedness matrix, and assign the applicable reporting route and
timeline.

## 2. Data source and a discrepancy to note

`classification_cases.csv` contains **25 case records**, SYN-PV-005 to SYN-PV-029.
Each record carries a narrative, age, sex, suspect product, dose, route,
indication, reaction, onset interval, expectedness reference, seriousness,
dechallenge, rechallenge, concomitant medicines and reporter type.

The task brief states "review 5 distinct patient case scenario files". **The data
supplied contains 25.** This report classifies **all 25**. Selecting five at
random would discard 80% of the available evidence and would make the resulting
matrix unrepresentative. If the brief intended a five-case subset, the selection
rule is not stated and cannot be inferred; classifying all 25 is the defensible
response and the discrepancy is recorded here rather than silently resolved.

`synthetic_product_reference.csv` provides the Reference Safety Information:
seven products with their reaction listed as Known, and Losartan/fatigue listed as
Unexpected, all against "Synthetic Core Data Sheet v1.0".

## 3. Seriousness criteria applied (ICH E2A)

| # | Criterion | Definition |
|---|---|---|
| 1 | Death | The event resulted in death. |
| 2 | Life-threatening | At the time of the event the patient was at immediate risk of death. Does not include an event that hypothetically might have caused death if more severe. |
| 3 | Hospitalisation or prolongation | Inpatient admission, or extension of an existing admission. |
| 4 | Disability / incapacity | Persistent or significant disruption of the ability to conduct normal life functions. |
| 5 | Congenital anomaly / birth defect | Exposure in pregnancy resulting in a defect. |
| 6 | Medically important | Not meeting criteria 1–5, but jeopardising the patient and requiring intervention to prevent one of them. |

**Severity is not a seriousness criterion.** Mild, moderate and severe are clinical
descriptors and do not appear in this list. A severe event without a criterion is
non-serious; a mild event with a criterion is serious.

## 4. Reporting routes and timelines (ICH E2A)

| Seriousness | Expectedness | Route | Timeline |
|---|---|---|---|
| Serious | Unexpected | **Expedited** | **15 calendar days** from Day 0 |
| Serious | Unexpected, **fatal or life-threatening** | **Expedited** | **7 calendar days** from Day 0 |
| Serious | Expected | Periodic | PSUR/PBRER cycle |
| Non-serious | Unexpected | Periodic | PSUR/PBRER cycle |
| Non-serious | Expected | Periodic | PSUR/PBRER cycle |

**Jurisdictional variation (stated for accuracy, not to override ICH E2A):**
EU GVP Module VI requires **all serious ICSRs, expected or unexpected, within 15
calendar days**, and non-serious ICSRs within 90 days. US FDA requires serious
*unexpected* within 15 days and fatal/life-threatening unexpected within 7 days.
The ICH E2A expedited-vs-periodic split in the table above is the primary basis
for this report; the EU position is noted in the matrix's final column where it
differs.

**Clock start cannot be calculated here.** Day 0 is the date of receipt of a valid
ICSR. No receipt date is present in the dataset for any case. The timelines in
this report are therefore the **applicable rule**, not a computed due date. This
is recorded as a limitation, not worked around by inventing a date.

## 5. Method

1. Read the recorded `Seriousness` value for each case.
2. Mapped that value to the specific ICH E2A criterion it represents:
   "Hospitalisation" → criterion 3; "Medically important" → criterion 6;
   "Not serious" → no criterion met.
3. Recorded expectedness from `ExpectednessReference` and verified it against
   `synthetic_product_reference.csv` for the product/reaction pair.
4. Placed each case in the seriousness × expectedness matrix.
5. Assigned the reporting route and timeline from the table in Section 4.
6. Checked for any case whose recorded seriousness is not obviously supported by
   the reaction term alone, and flagged those for justification (Section 8).
7. Did **not** re-grade seriousness on clinical grounds where the source records a
   named criterion. Where the source records a criterion, that is the
   classification; where the basis is questionable, it is flagged rather than
   overridden.

## 6. Results

### 6.1 Seriousness

| Recorded value | ICH E2A criterion | Cases | Count |
|---|---|---|---|
| Medically important | 6 | 005, 006, 007, 009, 011, 012, 013, 017, 021, 025, 026, 027, 029 | **13** |
| Hospitalisation | 3 | 010, 014, 015, 018, 020, 023, 024 | **7** |
| Not serious | — | 008, 016, 019, 022, 028 | **5** |

**Serious: 20 of 25. Non-serious: 5 of 25.**

No case meets criteria 1 (death), 2 (life-threatening), 4 (disability) or 5
(congenital anomaly). Seriousness in this dataset rests entirely on criterion 3
(hospitalisation) and criterion 6 (medically important).

### 6.2 Expectedness

| Value | Cases | Count |
|---|---|---|
| Known (expected) | All except 008, 016, 024 | **22** |
| Unexpected | 008, 016, 024 | **3** |

All three unexpected cases are Losartan/fatigue, consistent with the reference
safety information, which lists fatigue as Unexpected for Losartan and every other
product/reaction pair as Known. No case is unexpected for any reason other than
the label status of its product/reaction pair — the dataset records no case of a
known reaction occurring with greater severity or frequency than labelled.

### 6.3 The seriousness × expectedness matrix

| | **Expected (Known)** | **Unexpected** | **Row total** |
|---|---|---|---|
| **Serious** | **19 cases** | **1 case** (SYN-PV-024) | **20** |
| **Non-serious** | **3 cases** (019, 022, 028) | **2 cases** (008, 016) | **5** |
| **Column total** | **22** | **3** | **25** |

**The Serious + Unexpected cell contains exactly one case.**

### 6.4 Reporting route

| Route | Cell | Cases | Count |
|---|---|---|---|
| **Expedited — 15 calendar days** | Serious + Unexpected | SYN-PV-024 | **1** |
| Periodic (PSUR/PBRER) | Serious + Expected | 19 cases | **19** |
| Periodic (PSUR/PBRER) | Non-serious + Expected | 019, 022, 028 | **3** |
| Periodic (PSUR/PBRER) | Non-serious + Unexpected | 008, 016 | **2** |

**No case requires 7-day reporting**, because no serious unexpected case is fatal
or life-threatening. **24 of 25 cases are periodic-reporting cases.**

This distribution is a direct consequence of the dataset's construction: 22 of 25
product/reaction pairs are labelled Known, so expectedness cannot pull many cases
into the expedited cell. A reader expecting a spread of expedited cases is
expecting something this dataset cannot produce.

## 7. Classification matrix

Full per-case matrix is in [`classification_matrix.md`](./classification_matrix.md).
Summary of the matrix's key columns:

| Case | Product | Reaction | Criterion | Serious | Expectedness | Cell | Route | Timeline |
|---|---|---|---|---|---|---|---|---|
| SYN-PV-005 | Ciprofloxacin | Tendon pain | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-006 | Sertraline | Dizziness | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-007 | Omeprazole | Headache | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-008 | Losartan | Fatigue | — | **No** | **Unexpected** | Non-serious + Unexpected | Periodic | PSUR/PBRER |
| SYN-PV-009 | Amoxicillin | Rash | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-010 | Atorvastatin | Myalgia | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-011 | Metformin | Nausea | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-012 | Amlodipine | Peripheral oedema | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-013 | Ciprofloxacin | Tendon pain | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-014 | Sertraline | Dizziness | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-015 | Omeprazole | Headache | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-016 | Losartan | Fatigue | — | **No** | **Unexpected** | Non-serious + Unexpected | Periodic | PSUR/PBRER |
| SYN-PV-017 | Amoxicillin | Rash | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-018 | Atorvastatin | Myalgia | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-019 | Metformin | Nausea | — | **No** | Known | Non-serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-020 | Amlodipine | Peripheral oedema | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-021 | Ciprofloxacin | Tendon pain | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-022 | Sertraline | Dizziness | — | **No** | Known | Non-serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-023 | Omeprazole | Headache | 3 — Hospitalisation | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| **SYN-PV-024** | **Losartan** | **Fatigue** | **3 — Hospitalisation** | **Yes** | **Unexpected** | **Serious + Unexpected** | **Expedited** | **15 calendar days** |
| SYN-PV-025 | Amoxicillin | Rash | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-026 | Atorvastatin | Myalgia | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-027 | Metformin | Nausea | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-028 | Amlodipine | Peripheral oedema | — | **No** | Known | Non-serious + Expected | Periodic | PSUR/PBRER |
| SYN-PV-029 | Ciprofloxacin | Tendon pain | 6 — Medically important | Yes | Known | Serious + Expected | Periodic | PSUR/PBRER |

## 8. Recorded vs verified seriousness — flagged classifications

The source records a seriousness value per case. That value is the classification.
It is **not**, however, an explanation. For four cases the reaction term alone
does not obviously justify the recorded criterion, and the basis would need
stating. These are flagged rather than re-graded, because overriding a recorded
seriousness criterion without clinical information would be a worse error than
recording the flag.

| Case | Product / reaction | Recorded | Why it is flagged |
|---|---|---|---|
| SYN-PV-007 | Omeprazole / headache | Medically important | Headache is rarely medically important unless severe or intractable. Basis not stated. |
| SYN-PV-011 | Metformin / nausea | Medically important | Nausea is medically important only if it causes dehydration, weight loss or requires intervention. Basis not stated. |
| SYN-PV-027 | Metformin / nausea | Medically important | Same as SYN-PV-011. |
| SYN-PV-028 | Amlodipine / peripheral oedema | Not serious | Consistent on its face, but amlodipine oedema can be medically important if severe enough to impair mobility or require dose change. Recorded as not serious; noted as the case closest to the boundary. |

**Note the contrast with SYN-PV-019 (metformin/nausea, recorded Not serious).** Two
metformin/nausea cases are recorded as medically important (011, 027) and one as
not serious (019), with no information distinguishing them. That inconsistency is
a data-quality observation worth recording: the same product/reaction pair cannot
reliably be both serious and non-serious without stated criteria. It does not
change the per-case classification, which follows the source.

**Cases where the recorded criterion is clearly supported by the reaction term**
include the ciprofloxacin tendon pain cases (005, 013, 021, 029 — tendinopathy is
a recognised medically important event), the amoxicillin rash cases (009, 017, 025
— severe cutaneous reactions are medically important), the atorvastatin myalgia
cases (010, 018, 026 — myalgia with hospitalisation or with rhabdomyolysis risk is
medically important), and all seven hospitalisation cases, where criterion 3 is
self-evident from the record.

## 9. Notable individual cases

**SYN-PV-024 — Losartan / fatigue — the only expedited case.**
Serious (criterion 3, hospitalisation) and Unexpected (fatigue is not listed for
losartan in the reference safety information). This combination places it in the
Serious + Unexpected cell and triggers **15-day expedited reporting**. It is the
dataset's only serious unexpected case, and therefore its only signal candidate.
Also note that it is one of the stronger-evidence cases on causality grounds
(positive dechallenge and positive rechallenge), although causality is outside
this report's scope.

**SYN-PV-008 and SYN-PV-016 — Losartan / fatigue — non-serious but unexpected.**
These sit in the Non-serious + Unexpected cell. They do **not** require expedited
reporting, but they are worth noting for a different reason: combined with
SYN-PV-024, all three unexpected cases in the dataset are the same product/reaction
pair. Three unexpected reports of the same event for the same product is the kind
of pattern that periodic aggregate review exists to surface. This report does not
perform signal detection; it records the observation.

**SYN-PV-019, 022, 028 — the non-serious expected cases.** No reporting urgency.
They belong in the periodic report and require no individual action.

## 10. Limitations

1. **Day 0 cannot be established.** No receipt date is present for any case. All
   timelines in this report are the applicable rule, not a calculated due date. In
   real operation the clock starts on receipt of the four minimum criteria, and
   none of those dates is recorded here.
2. **Seriousness is recorded, not independently verified.** The dataset states a
   seriousness value. It does not state which criterion was applied, what
   intervention was required, or when any admission occurred. Where the recorded
   value is questionable on its face, it is flagged (Section 8) rather than
   re-graded.
3. **Inconsistent seriousness for the same product/reaction pair.** Metformin/nausea
   appears as medically important in two cases and not serious in one, with no
   distinguishing information. This is a source data-quality issue.
4. **No severity data at all.** Severity (mild/moderate/severe) is not recorded
   anywhere, so the seriousness/severity distinction can be stated but not
   illustrated from this dataset.
5. **Expectedness is limited to label status.** No case records a known reaction
   occurring more severely or frequently than labelled, which is the second route
   to an "unexpected" classification. Expectedness here is therefore purely a
   lookup against the reference safety information.
6. **No causal assessment.** Causality is independent of seriousness and is not
   assessed. A serious case is not necessarily a drug-caused case.
7. **Medical history absent in all 25 cases**; 15 cases have unknown sex; 6 cases
   show a coded dechallenge field that contradicts the narrative outcome
   (SYN-PV-007, 008, 014, 016, 023, 025).
8. **No denominator.** Case counts cannot be converted into incidence or
   comparative risk. Reporting frequency is not evidence of causation.
9. **Synthetic data.** Nothing here generalises to real clinical practice.
10. **Brief/data discrepancy.** The brief refers to five case files; the dataset
    contains 25. All 25 are classified (Section 2).

## 11. Conclusion

All 25 cases were classified against ICH E2A criteria. **Twenty are serious** — 13
on criterion 6 (medically important) and 7 on criterion 3 (hospitalisation) — and
**five are non-serious**. Against the reference safety information, **22 are
expected and 3 are unexpected**. Crossing the two axes:

- **19 cases: Serious + Expected** → periodic reporting.
- **1 case: Serious + Unexpected** (SYN-PV-024, losartan/fatigue/hospitalisation)
  → **expedited, 15 calendar days**.
- **3 cases: Non-serious + Expected** → periodic reporting.
- **2 cases: Non-serious + Unexpected** (SYN-PV-008, SYN-PV-016) → periodic
  reporting.

**Only SYN-PV-024 requires expedited individual reporting.** No case requires
7-day reporting, because no serious unexpected case is fatal or life-threatening,
and no case meets the death, life-threatening, disability or congenital anomaly
criteria.

Two caveats belong alongside that conclusion. First, **the reporting clock cannot
be calculated** because no receipt date (Day 0) exists in the dataset — the 15-day
figure is the applicable rule, not a due date. Second, **four recorded
classifications would benefit from a stated basis**, and one product/reaction pair
(metformin/nausea) is recorded as both serious and non-serious across cases without
distinguishing information. These are recorded as data-quality observations rather
than resolved by assumption.

Seriousness has been treated throughout as a regulatory category, not as a measure
of severity, and no causality assessment or signal evaluation has been performed.

---

## Appendix A — Timeline decision tree

1. Does the case meet any of criteria 1–6? → **No** → non-serious → periodic.
2. → **Yes** → serious. Is the reaction listed in the RSI for this product?
3. → **Yes** → expected → periodic.
4. → **No** → unexpected. Is the case fatal or life-threatening?
5. → **No** → **expedited, 15 calendar days**.
6. → **Yes** → **expedited, 7 calendar days**.

Day 0 = date of receipt of the four minimum criteria. If any of the four is
missing, the case is not yet a valid ICSR and the clock has not started.

## Appendix B — Severity vs seriousness, worked

| Scenario | Severity | Seriousness | Why |
|---|---|---|---|
| Severe migraine, managed at home | Severe | **Non-serious** | No ICH E2A criterion met. |
| Mild rash, admitted for investigation | Mild | **Serious** | Criterion 3, hospitalisation. |
| Nausea with dehydration needing IV fluids | Moderate | **Serious** | Criterion 6, medically important. |
| Nausea tolerated, no intervention | Mild | **Non-serious** | Criterion 6 not met. |
