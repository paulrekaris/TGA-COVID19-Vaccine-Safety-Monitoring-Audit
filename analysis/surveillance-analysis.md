# Surveillance Data Analysis

[![ISO 19011:2018](https://img.shields.io/badge/ISO-19011%3A2018-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/70017.html) [![ANAO](https://img.shields.io/badge/ANAO-Better%20Practice-00558B?labelColor=00558B&style=flat-square)](https://www.anao.gov.au/work/insights/performance-audit-process) [![ICH E2E](https://img.shields.io/badge/ICH-E2E%20Pharmacovigilance-004B87?labelColor=004B87&style=flat-square)](https://www.tga.gov.au/resources/resources/international-scientific-guidelines-adopted-australia/ich-topic-e-2-e-pharmacovigilance-planning-pvp) [![EMA GVP IX](https://img.shields.io/badge/EMA-GVP%20Module%20IX-003399?labelColor=003399&style=flat-square)](https://www.ema.europa.eu/en/documents/scientific-guideline/guideline-good-pharmacovigilance-practices-gvp-module-ix-signal-management-rev-1_en.pdf) [![CIOMS](https://img.shields.io/badge/CIOMS-Good%20Pharmacovigilance%20Practices-003B6F?labelColor=003B6F&style=flat-square)](https://cioms.ch/publications/product/practical-aspects-of-signal-detection-in-pharmacovigilance/)

## Table of Contents

- [Key Takeaways](#surveillance-data-analysis-key-takeaways)
- [Introduction and Context](#introduction--context)
- [Visual Timeline: Surveillance Degradation Pattern](#visual-timeline-surveillance-degradation-pattern)
- [Methodology: Report Selection and Sampling](#methodology-report-selection--sampling)
- [Analysis of TGA Surveillance Reports](#analysis-of-tga-surveillance-reports)
- [Critical Findings and Evidence](#critical-findings--evidence)
  - [Finding 1: Absence of Documented Data Source Reconciliation](#finding-1-absence-of-documented-data-source-reconciliation)
  - [Finding 2: Observable Surveillance Intensity Degradation](#finding-2-observable-surveillance-intensity-degradation)
  - [Finding 3: Unexplained Expected Rates Methodology Gap](#finding-3-unexplained-expected-rates-methodology-gap)
  - [Finding 4: Zero Plan Framework References](#finding-4-zero-plan-framework-references)
  - [Finding 5: Inadequate OAIC Search Scope](#finding-5-inadequate-oaic-search-scope-excluded-advisory-body-evidence)
- [International Standards Assessment](#international-standards-assessment)
- [Implications and Conclusions](#implications--conclusions)
- [References](#references)

---
> ## Surveillance Data Analysis: Key Takeaways
> 
> **What This Analysis Documents:**
> 
> - **Extensive monitoring occurred but Plan framework invisible:** TGA collected 140,000+ DAEN reports, 6.8M+ AusVaxSafety survey responses, investigated 150 signals, and published 150+ safety reports across 33 months—yet zero Plan references appeared in any public report
> 
> - **Observable surveillance degradation across five distinct periods (Mar 2021–Nov 2023):** Weekly detailed reports with detailed signal assessments (Period 1: Mar–Dec 2021) transitioned to biweekly with "expected rates" language introduced (Period 2: Jan–Jun 2022), then fortnightly standardised reassurance (Period 3: Jul–Dec 2022), minimal detail "no new concerns" messaging (Period 4: Jan–Jun 2023), and finally wind-down to cessation without evaluation (Period 5: Jul–Nov 2023)—demonstrating systematic degradation from enhanced to routine surveillance without documented assessment against the Plan’s enhanced monitoring requirements
> 
> - **No documented reconciliation of two major surveillance systems:** DAEN passive reporting and AusVaxSafety active surveillance operated in parallel without documented integration methodology despite the Plan Output 2.4 commitment to collaborate with AusVaxSafety
> 
> - **Documentation gap identified:** "Expected rates" language emerged mid-2022 as primary reassurance mechanism, replacing detailed signal investigations. Across all six sampled reports spanning 33 months, zero statistical methodology documentation accompanied "expected rates" assertions—no baseline data sources, calculation methodologies, confidence intervals, p-values, or power calculations published, against recognised good practice (CIOMS Working Group VIII asks that methods used in quantitative signal detection be clearly documented)
> 
> - **Internal capacity proven, public opacity maintained:** FOI 4029-03 proves TGA presented a Strategy 2.3 methodology to Advisory Committee on Vaccines (September 2021: PRR≥1/cases≥2, MaxSPRT, observed/expected analysis, AIR-denominator calculations)—demonstrating capacity to conduct and document statistical signal detection. Yet concurrent public safety reports from the same period contained zero Plan references and zero statistical methodology outputs. This methodology was not identified in the concurrent public safety reports.
> 
> - **Objective 5 could not be searched:** in its September 2024 OAIC submission the TGA said it was "unable to meaningfully interpret into a searchable item" the request as it applied to Objective 5, citing more than four branches and more than 40 third parties, and ran no sample search. FOI 4029-03 (D21-3141615) nonetheless contains relevant ACV governance evidence. The audit concludes that implementation of this objective cannot be traced or verified from the TGA's records.
> 
> - **Third-party data gap:** FOI 5275 (August 2024, independent applicant) received response that TGA does not hold "incidence data" related to cancer. This shows a data gap, not whether the Strategy 2.3 calculation was performed
> 
> - **Compensation barrier documented:** TGA investigated 150 safety signals and took 57 regulatory actions but refuses to provide signal investigation documentation to citizens whose treating doctors must form causation opinions on "balance of probabilities" standard. Of 4,962 COVID-19 Vaccine Claims Scheme claims received, 495 (10.0%) had been paid as at 30 June 2025, 3,650 were not payable or withdrawn, and 817 were still in progress. Claimants' treating doctors cannot access signal validation data that could support their causation assessments. This documentation gap creates structural unfairness: TGA holds population-level evidence for exact injury patterns (myocarditis in young males, menstrual disorders, GBS cases matching formal signal investigations) but treating doctors must opine without access to that evidence.
> 
> - **International transparency comparison:** US CDC published detailed signal-investigation analyses including statistical methodology; UK MHRA published safety assessments and substantial methodological information, although routine disclosure of signal-specific methodology was less comprehensive.
>
> - **Six reports systematically selected:** ISO 19011 sampling methodology ensures representative coverage across phases (enhanced/transition/routine), frequencies (weekly/biweekly/fortnightly), and timeline (first through final)
> 
> - **Complete archive preserved:** All 150+ reports maintained in National Library of Australia Trove and Internet Archive Wayback Machine enabling independent verification
> 
> - **ANAO performance principle violated:** "Performance information should enable assessment of whether outcomes achieved and outputs delivered as planned"—Plan's 19 outputs never tracked in public reports despite FOI 4029-03 proving TGA tracked Strategy 2.3 internally for Advisory Committee
>
> - **Senate QON 559 corroboration:** TGA's formal written answer to Question 20 (Strategy 2: Signal Detection) produces no statistical methodology outputs despite FOI 4029-03 proving methodology existed. Strategy 5 (Collaborations) omits AusVaxSafety entirely. The audit calculates that 93 of the 150 investigated signals reported in the QON (150 less 57 actions) have no publicly documented decision rationale. See [QON 559 Gap Analysis](tga-senate-qon-559-gap-analysis-2026.md)
> 
> - **Central finding validated:** Monitoring activities demonstrably occurred (150 signals investigated, 57 actions taken, 150+ reports published), but systematic documentation showing Plan functioned as operational accountability framework with enhanced monitoring distinct from routine "day-to-day processes" remains absent from accessible public records
> 
> - **Peer-reviewed support:** Malikova (2020) states that all actions and recommendations in signal management must be accurately tracked and documented at every stage (p. 2), as a sponsor obligation used here as a benchmark; relevant to Finding 1 (data source reconciliation absence) and Finding 3 (expected rates methodology gap)
>
> - **Standards Framework Applied:** ISO 19011:2018 (audit methodology), ANAO Better Practice Guide (performance information), ICH E2E Pharmacovigilance Planning (adopted by the TGA), EMA GVP Module IX (signal management; not adopted by the TGA), CIOMS Working Group VIII (signal detection)

---

## This surveillance analysis follows:

- **ISO 19011:2018** - Guidelines for auditing management systems
- **ANAO Reporting Meaningful Performance Information (2023)** - Performance assessment principles
- **ICH E2E** - Pharmacovigilance Planning (adopted by TGA)
- **EMA GVP Module IX** - Signal Management (comparative benchmark; not adopted by the TGA, which states its reporting requirements were informed by it, TGA FAQ, October 2023)
- **CIOMS Working Group VIII** - Practical Aspects of Signal Detection in Pharmacovigilance (2010)

---

## Introduction & Context

This systematic analysis examines TGA's COVID-19 vaccine safety surveillance reports published between March 2021 and November 2023, evaluating whether the February 2021 COVID-19 Vaccine Safety Monitoring Plan functioned as an operational accountability framework accessible to citizens.

**Scope:** Six reports systematically selected from 150+ published reports using ISO 19011 sampling methodology to provide representative coverage across surveillance phases (enhanced, transition, routine), publication frequencies (weekly, biweekly, fortnightly), and key programme milestones (initiation, peak, degradation, cessation).

**Assessment Framework:** This analysis applies professional audit standards ([ISO 19011:2018](ISO-19011-conformity-assessment-checklist.md)), Commonwealth performance reporting principles (ANAO Better Practice Guidance), and international pharmacovigilance requirements (ICH E2E, WHO/EMA GVP Module IX) to evaluate conformity between stated commitments and documented implementation.

**Context:** Between February 2021 and July 2023, Australia administered 68.4 million COVID-19 vaccine doses under provisional approval—the nation's largest deployment of provisionally approved medicines. In the COVID-19 vaccine rollout, provisional approval was accompanied by commitments to enhanced post-market surveillance, with the Safety Monitoring Plan specifying 17 numbered strategies to "strengthen the existing vaccine vigilance system."

**Key Question:** Do published surveillance reports demonstrate that the Plan's enhanced monitoring strategies were implemented as distinct, documentable processes beyond routine pharmacovigilance, enabling independent verification of the enhanced monitoring commitments accompanying the provisional-approval framework?

Named officers are cited in their official capacity; see the [Legal Disclaimer](../README.md#legal-disclaimer).

---

## Visual Timeline: Surveillance Degradation Pattern

| **Period** | **Frequency** | **Report Characteristics** | **Plan References** | **Methodology Transparency** | **Signal Detail** |
|------------|---------------|---------------------------|---------------------|------------------------------|-------------------|
| **Mar-Dec 2021** | Weekly | Detailed breakdowns, emerging signal investigations, comprehensive data presentation | Zero | High - detailed DAEN statistics, signal investigations described | Full investigation summaries for new signals (TTS, myocarditis, etc.) |
| **Jan-Jun 2022** | Weekly → Biweekly | Transition period, "expected rates" language introduced | Zero | Medium - aggregate data, methodology gaps emerging | Summary statements replacing detailed investigations |
| **Jul-Dec 2022** | Biweekly → Fortnightly | Standardised template, emphasis on reassurance | Zero | Low - "rates similar to expected" without statistical methodology | Minimal investigation detail, legacy warnings only |
| **Jan-Jun 2023** | Fortnightly | Minimal detail, "no new concerns" messaging | Zero | Minimal - aggregate summaries only | No new signal investigations, established profile statements |
| **Jul-Nov 2023** | Fortnightly → Cessation | Programme wind-down, final report Nov 2023 | Zero | None - cessation without evaluation | Cessation notice stating "routine monitoring continues" without public reports |

**Key Pattern:** Progressive degradation from enhanced (weekly, detailed) to routine (fortnightly, minimal) without documented assessment against the Plan’s enhanced monitoring requirements or reference to the Plan framework at any phase.

**Timeline Correlation:**
- **Sep 2021:** FOI 4029-03 shows TGA presented Strategy 2.3 methodology to Advisory Committee (PRR/MaxSPRT)
- **Sep 2021-Nov 2023:** Concurrent public reports contain zero Strategy 2.3 references despite internal presentation
- **Oct 2025:** Senate testimony described monitoring as "day-to-day processes", indicating no systematic tracking

---

## Methodology: Report Selection & Sampling

### ISO 19011 Sampling Principles

**ANAO Performance Information Principle Applied:** "Performance information should enable assessment of whether outcomes were achieved and outputs delivered as planned."

Six reports selected from 150+ corpus using systematic sampling criteria:

#### 1. Temporal Coverage (ISO 19011 §6.3)

Six reports at 6-9 month intervals spanning complete 33-month period from initiation through cessation, providing sufficient granularity whilst avoiding redundancy.

#### 2. Phase Representation

Two reports per phase: Enhanced (2021), Transition (2022), Routine (2023). Demonstrates observable surveillance intensity degradation over time.

#### 3. Frequency Variation Documentation

Weekly (Reports 1-2), Biweekly (Report 3), Fortnightly (Reports 4-6) captures all publication formats documenting intensity reduction.

#### 4. Strategic Milestone Capture

First report (baseline), peak rollout (maximum detail), transition points (format changes), final report (formal cessation) documents key programme inflection points.

#### 5. Core Finding Validation

Each report independently validates zero Plan framework references across diverse phases, frequencies, and content types.

### Sample Size Justification

Six reports selected to capture:
- Each surveillance phase (enhanced, transition, routine)
- All publication frequencies (weekly, biweekly, fortnightly)
- Key inflection points (initiation, peak, degradation, cessation)

This sampling provides sufficient evidence of systematic patterns without introducing redundancy from adjacent reports with similar characteristics. The sample size is appropriate for binary pattern identification (presence/absence of Plan framework references) rather than statistical frequency measurement. ISO 19011:2018 Section 6.5.4 permits sampling when examining all information is impractical, requiring samples be representative of the auditee and appropriate to audit objectives. The finding (zero Plan references across all sampled reports) is corroborated by TGA's OAIC-directed searches (531+ containers, zero Plan documentation), Senate testimony (“no single specific evaluation report outlining or benchmarking us against the elements of that plan”, indicating monitoring was not systematically tracked against Plan objectives), and systematic FOI review (500+ releases, zero additional references).

---

## Analysis of TGA Surveillance Reports

### Selected Reports with Data Source Integration

| **Report Date** | **Phase** | **Frequency** | **DAEN Reports** | **Serious %** | **Key Signals** | **AusVaxSafety** | **Plan References** | **Link** |
|-----------------|-----------|---------------|------------------|---------------|-----------------|------------------|---------------------|----------|
| **3 Mar 2021** | Phase 1: Enhanced Initiation | Weekly | 3,908 reports documented following 1.4M doses administered nationally. | 11.2% of reports classified as serious adverse events. | Anaphylaxis emerged as primary signal requiring intensive investigation during initial rollout. | Medical visits tracked through active surveillance with systems being established. | Zero Plan references, Zero Plan references, zero Plan-output tracking, zero strategy linkage documented. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-weekly-safety-report-3-march-2021) |
| **23 Dec 2021** | Phase 1: Peak Enhanced | Weekly | 87,000+ cumulative reports following 30M+ doses during peak national rollout. | 11.6% serious during peak enhanced monitoring representing maximum surveillance intensity. | Seven signals investigated: TTS, myocarditis, pericarditis, GBS, ITP, capillary leak, menstrual disorders. | 500,000+ survey responses collected providing population-level data independent of spontaneous reports. | Zero Plan references despite peak enhanced activities, zero output tracking, zero strategy documentation. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-weekly-safety-report-23-12-2021) |
| **28 Jul 2022** | Phase 2: Transition | Biweekly | Reporting rates stabilised post-peak rollout with ongoing passive surveillance continuing. | 10.8% serious as profile became established and surveillance transitioned to routine. | TTS and myocarditis showed stable patterns. "Expected vs observed" language introduced without methodology. | Active surveillance continued but integration with DAEN not documented in reports. | Zero Plan references. Frequency shift marked transition from enhanced to routine without documented assessment. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-28-07-2022) |
| **1 Dec 2022** | Phase 2: Established Routine | Fortnightly | Declining rates as uptake slowed and booster programmes stabilised following peak period. | 9.5% serious as post-market safety profile became well-established during maintenance phase. | GBS stable. "Rates similar to expected" emphasised without statistical methodology or confidence intervals. | Survey summaries in aggregate only without documented DAEN reconciliation methodology. | Zero Plan references. Fortnightly template standardised with legacy warnings but minimal investigation detail. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-01-12-2022) |
| **27 Jul 2023** | Phase 3: Mature | Fortnightly | Minimal reporting as mass campaigns concluded with ongoing surveillance of mature programme. | Below 9% serious with stable established profile and minimal new reports received. | No new signals. Legacy warnings maintained but minimal ongoing surveillance detail provided. | Minimal mentions as active programmes wound down following mass campaign conclusion. | Zero Plan references. "No new concerns" messaging with minimal information on monitoring activities. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-27-07-2023) |
| **2 Nov 2023** | Phase 3: Cessation | Final report | Minimal reporting at programme conclusion. Final cumulative statistics provided without comprehensive summary. | Stable at cessation with established pattern continuing through programme end. | No new signals. Cessation notice stated "routine monitoring continues" without public reports. | Programmes concluded concurrent with public reporting cessation. Final collection exceeded 3M responses. | Zero Plan references in final report. Cessation without output tracking, completion assessment, or evaluation. | [Report](https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-02-11-23) |

---

## Critical Findings & Evidence

### Finding 1: Absence of Documented Data Source Reconciliation

**ANAO Principle:** "Performance information should enable assessment of whether outcomes were achieved and outputs delivered as planned."

TGA operated two major systems concurrently: DAEN passive surveillance (140,000+ reports) and AusVaxSafety active surveillance (6.8M+ survey responses). Reports reference both but provide no reconciliation methodology, integration framework, or unified analysis approach. Between March 2021 and November 2023, TGA public COVID-19 vaccine safety reporting progressively declined across five reporting periods—from detailed weekly reports, to fortnightly and subsequently less frequent reporting, before regular reporting ceased in November 2023—with signal-specific detail also diminishing over time.

Malikova (2020) states that all actions taken and recommendations made in signal management must be accurately tracked and documented at every stage (p. 2), as a sponsor obligation used here as a benchmark.

**Evidentiary Basis:** All six reports reference both systems without documenting how discrepancies resolved or outputs combined for signal detection.

**Implication:** Cannot verify Plan Output 2.4 (active surveillance via AusVaxSafety) functioned as implemented strategy versus aspirational commitment.

---

### Finding 2: Observable Surveillance Intensity Degradation

**ANAO Principle:** "Performance information should enable assessment of whether outcomes were achieved and outputs delivered as planned."

Systematic degradation documented across 33 months:
- **Enhanced (2021):** Weekly, detailed breakdowns, emerging signal investigations
- **Transition (2022):** Biweekly, "expected rates" without methodology, summary statements
- **Routine (2023):** Fortnightly, "no new concerns," minimal detail, legacy warnings only

**Temporal Correlation:** Aligns with FOI 4029-03 (Sep 2021 enhanced monitoring presentation to ACV) and Dascombe testimony (Oct 2025: the Plan's themes “essentially describe our day-to-day processes”).

**Implication:** Observable shift from enhanced to routine monitoring contradicts the Safety Plan’s commitment to enhanced monitoring throughout the provisional-approval period.

Senate QON 559 (SQ25-001584) Strategy 2 answer provides direct corroboration — TGA's formal written answer to enhanced signal detection produces no statistical methodology outputs despite FOI 4029-03 proving methodology existed. See [QON 559 Gap Analysis](tga-senate-qon-559-gap-analysis-2026.md).

---

### Finding 3: Unexplained "Expected Rates" Methodology Gap

**Understanding "Expected Rates" Methodology:**

From mid-2022 onwards, TGA safety reports increasingly relied on "expected rates" language to provide public reassurance. This statistical approach compares observed adverse event frequencies in vaccinated populations against baseline population rates (background incidence) to determine whether events occur more frequently than would be expected by chance.¹

**Methodological good practice (audit's characterisation):** Such comparisons should be transparent and verifiable, typically including:¹
- Baseline data sources clearly identified
- Calculation methodologies documented
- Confidence intervals provided
- Statistical significance testing (p-values)
- Power calculations for detecting differences

**CIOMS Working Group VIII (paraphrased):** Methods used in quantitative signal detection should be clearly documented.

Malikova (2020) states that all actions taken and recommendations made in signal management must be accurately tracked and documented at every stage (p. 2), as a sponsor obligation used here as a benchmark.

**The gap:** TGA used "rates similar to expected" and "consistent with background rates" language extensively from mid-2022 onwards, but published zero statistical methodology to support these assertions across all sampled reports. Reports from mid-2022 onwards employ this reassurance language without publishing:
- Calculation methodologies
- Baseline data sources
- Statistical confidence intervals
- P-values or power calculations
- Whether incorporating enhanced monitoring (Plan Strategy 2.3 AIR-denominator) or routine baselines

This analysis examines whether this represents a systematic methodological transparency failure inconsistent with international pharmacovigilance standards TGA applies to industry sponsors.

### "Expected Rates" Evolution: Documented Pattern

| **Report Date** | **Phase/Frequency** | **Language Used** | **Methodology Provided?** | **Missing Elements** | **Documentation Gap** |
|-----------------|---------------------|-------------------|---------------------------|----------------------|----------------------------|
| **3 Mar 2021** | Enhanced/Weekly | None (signal focus: anaphylaxis investigation) | N/A | N/A | Pre-baseline establishment phase |
| **23 Dec 2021** | Peak Enhanced/Weekly | None (signal lists: TTS, myocarditis, pericarditis, GBS, ITP, capillary leak, menstrual disorders) | N/A | N/A | Raw signal investigations only |
| **28 Jul 2022** | Transition/Biweekly | "Expected vs observed" language introduced | No | Calculation methodology, baseline data sources, confidence intervals, p-values | Statistical transparency absent |
| **1 Dec 2022** | Routine/Fortnightly | "Rates similar to expected" (GBS emphasis) | No | Statistical methodology, confidence intervals, baseline sources | Unverifiable reassurance claims |
| **27 Jul 2023** | Mature/Fortnightly | "No new concerns" (implied stable profile) | No | Power calculations, population baselines, trend analysis | Reassurance without supporting evidence |
| **2 Nov 2023** | Cessation/Final | "Stable at cessation" (established pattern statement) | No | Retrospective methodology, comprehensive evaluation | No documented audit trail |

**Key Pattern:** "Expected rates" language emerged mid-2022 as primary reassurance mechanism, replacing detailed signal investigations. Despite TGA's demonstrated internal capacity to conduct statistical signal detection (FOI 4029-03: PRR≥1/cases≥2, MaxSPRT, observed/expected analysis presented to Advisory Committee on Vaccines, September 2021), zero methodology outputs appeared in concurrent public reports.

**CIOMS Working Group VIII (paraphrased):** Methods used in quantitative signal detection should be clearly documented, with consistent good practice in documenting analyses, reviews and decisions.

**Finding:** Across all six sampled reports spanning 33 months, zero statistical methodology documentation accompanied "expected rates" assertions. This represents systematic non-compliance with international pharmacovigilance standards TGA applies to industry sponsors.

**Evidentiary Basis:** Reports 4-6 use this language as primary reassurance mechanism. Zero reports document methodology.

**Implication:** Cannot verify if comparisons incorporated Plan Strategy 2.3 (AIR-denominator analysis) or routine surveillance baselines.

Senate QON 559 (SQ25-001584) Strategy 2 answer confirms this gap — TGA describes signal detection activities in general terms but produces no PRR outputs, no MaxSPRT results, and no AIR-denominator calculations in its formal parliamentary answer. See [QON 559 Gap Analysis](tga-senate-qon-559-gap-analysis-2026.md).

---

### Finding 4: Zero Plan Framework References

**ANAO Principle:** "Performance information should enable assessment of whether outcomes were achieved and outputs delivered as planned."

Systematic review reveals across 150+ reports spanning 33 months:
- Zero Plan references as organising framework
- Zero Plan-output tracking in the public reports (the reports are evidence for Outputs 1.1 and 4.1)
- Zero Strategy 2.3 outputs in public reports **despite ACV presentation** (FOI 4029-03, 29 Sep 2021): weekly PRR≥1/cases≥2 + MaxSPRT adoption
- Zero assessment of Plan delivery status at cessation

**Evidence of Organisational Capacity to Prepare Plan-Framework Materials:**

FOI 4029-03 (released January 2023) contains Advisory Committee on Vaccines Meeting 25 minutes (29 September 2021) documenting that TGA presented Strategy 2.3 methodology materials organised by Plan objectives to the advisory committee, including:

- Proportional Reporting Ratio (PRR) analysis methodology specification
- Maximised Sequential Probability Ratio Test (MaxSPRT) approach description
- Australian Immunisation Register (AIR) denominator-based framework discussion
- Statistical methods documentation
- Strategy 2.3 framework presentation to advisory body

This documentary evidence demonstrates TGA possessed organisational capacity to prepare materials organised by Plan objectives for advisory body presentation. However, concurrent public safety reports (September 2021 onwards) contained:
- Zero Strategy 2.3 references
- Zero PRR methodology outputs
- Zero MaxSPRT approach documentation
- Zero AIR-denominator analysis evidence
- Zero acknowledgement of Plan framework

**The Documentation Gap:**

TGA demonstrated to Advisory Committee on Vaccines (September 2021) organisational capacity to:
- Prepare materials organised by Plan Strategy 2.3 framework
- Present methodology documentation to advisory bodies
- Discuss implementation approaches in governance forums

Yet concurrent public safety reports provided:
- Zero Strategy 2.3 framework references
- Zero methodology outputs
- Zero evidence of Plan-organised reporting

**Comparative Context:** Government performance reports routinely track activities against published strategies. The absence of any such tracking during Australia's largest medical intervention—whilst simultaneously presenting Plan-organised materials to advisory bodies—represents an accountability gap between internal advisory body transparency and public reporting.

**Impact on Vaccine Injury Compensation:**

The absence of accessible signal investigation documentation affects compensation claimants whose treating doctors must provide causation opinions on the "balance of probabilities" standard. TGA investigated 150 signals, yet refuses to provide documentation to citizens. Of 4,962 claims received under the COVID-19 Vaccine Claims Scheme, 495 (10.0%) had been paid as at 30 June 2025. Of the 4,145 finalised claims, 3,650 (88.1%) were not payable or withdrawn, and 817 were still in progress (Services Australia, QB25-000044, as at 30 June 2025). Claimants' treating doctors cannot access signal validation data, risk quantification analyses, or statistical evidence that could support their causation assessments.

FOI 4029-03 demonstrates TGA prepared methodology materials for Advisory Committee discussion—but citizens seeking comparable information through Freedom of Information requests receive refusals stating documents "do not exist in consolidated form" or retrieval would require "unreasonable diversion of resources."

See [Compensation Analysis](compensation-analysis.md) for further detail.

**Implication:** FOI 4029-03 demonstrates TGA possessed organisational capacity to prepare Plan-organised materials for advisory body presentation. The systematic absence of this material from concurrent public reports prevents verification that the Plan functioned as operational accountability framework accessible to citizens.

Senate QON 559 (SQ25-001584) provides direct corroboration — TGA's formal written answer to the direct question "How has the TGA complied with the COVID-19 Vaccine Safety Monitoring Plan?" describes activities under each strategy but maps none to the Plan's numbered outputs. See [QON 559 Gap Analysis](tga-senate-qon-559-gap-analysis-2026.md).

---

### Finding 5: Inadequate OAIC Search Scope Excluded Advisory Body Evidence

**ANAO Principle Applied:** "Agencies should maintain consistent standards for information access and transparency."

**TGA's September 2024 OAIC Search (MR22/00538):**

TGA claimed "all reasonable steps" were taken through sample searches across pharmacovigilance and policy teams (one term returned 531 TRIM containers). However, this search methodology excluded:
- Advisory Committee on Vaccines (ACV) containers
- Advisory body meeting minutes systematically
- Container D21-3141615 (which holds FOI 4029-03)

**Why FOI 4029-03 Was Not Identified:**

The search focused on operational pharmacovigilance and policy team containers but did not systematically search advisory body containers where Cabinet-endorsed policy implementation would reasonably be expected to be discussed and monitored. Additionally, search terminology ("Safety Monitoring Plan") did not account for variations used in advisory contexts ("pharmacovigilance plan").

**Inadequate Search Scope for Policy Implementation Verification:**

Cabinet-endorsed policies are typically:
- Discussed in advisory committee forums
- Monitored through governance bodies
- Evaluated in strategic oversight contexts
- Documented in meeting minutes and presentations

TGA's search methodology excluded these governance-level document sources, creating a predictable blind spot for policy implementation evidence.

**Evidence Supporting Inadequate Scope Finding:**

**September 2021 - FOI 4029-03 (Advisory Committee on Vaccines):**

TGA presented Strategy 2.3 methodology materials organised by Plan objectives to advisory committee, demonstrating organisational capacity to:
- Prepare Plan-framework documentation
- Organise by Plan objectives for advisory body presentation
- Discuss implementation in governance forums

**September 2024 - OAIC Submission Search:**

TGA's search excluded Advisory Committee containers where this evidence exists, despite Cabinet-endorsed policy implementation reasonably being expected in advisory body discussions.

**June 2025 - FOI 25-0166 (Current OAIC Review MR25/01153):**

Applicant sought objective-specific Safety Plan implementation documentation comparable to materials in FOI 4029-03. TGA refused under section 24(1)(b), stating that identifying the documents would require "subjective interpretation of the relationship to that objective" and, with item 1, would substantially and unreasonably divert its resources.

**The Contradiction:**

FOI 4029-03 proves TGA prepared materials organised by Plan objectives (September 2021), yet:
- September 2024 OAIC search excluded containers where this evidence exists
- June 2025 practical refusal states that relating documents to objectives would require "subjective interpretation"

**Assessment Against "All Reasonable Steps" Standard:**

The OAIC "all reasonable steps" standard requires search methodology that is:
1. **Appropriately scoped** - covering all likely document locations
2. **Adequately termed** - using varied terminology
3. **Sufficiently broad** - not arbitrarily limited to operational teams
4. **Context-aware** - understanding how policies are discussed and monitored

In the audit's assessment, TGA's search methodology did not meet standards 1 and 3 (the OAIC, in AICmr 54, accepted the searches as reasonable steps for the report requested under FOI 3643):
- **Scope:** Excluded advisory body containers where governance occurs
- **Breadth:** Limited to operational teams, excluded governance forums

**Third-Party Verification:** FOI 5275 (August 2024, independent applicant) sought monthly incidence data for conditions the Comirnaty AusPAR identified as requiring monitoring. TGA response: "the documents you have requested do not exist...the TGA does not hold 'incidence data' related to cancer." This shows a data gap on cancer incidence data, not whether the Strategy 2.3 calculation was performed.

**Implication:** TGA's search methodology inadequacy prevented identification of FOI 4029-03, which demonstrates organisational capacity to prepare Plan-organised materials—directly relevant to assessing whether practical refusal based on claimed organisational impracticality is justified. An appropriately scoped search including advisory body containers would have identified this evidence, enabling proper assessment of TGA's practical refusal defence.

---

## International Standards Assessment

### CIOMS Working Group VIII (Signal Detection)

**Benchmark (paraphrased):** Consistent good practice in documenting analyses, reviews and decisions (Chapter VIII).

**Finding:** Reports provide summaries without systematic audit trails enabling verification. FOI 4029-03 demonstrates methodology documentation exists for advisory body presentation but outputs never published.

### EMA GVP Module IX (Signal Management)

**Benchmark (paraphrased):** Organisations should keep an audit trail of signal management activities, including analyses, decisions and rationale (section IX.B.5).

**Finding:** 150 signals investigated, zero disposition matrix published.

### ANAO Better Practice (Performance Information)

**Requirement:** "Performance reporting should track outputs against published commitments."

**Finding:** Plan specified 17 strategies across 5 objectives, the audit assesses 19 outputs including two governance outputs. Zero tracking in 150+ reports.

### Comparative International Practice

- **United States (CDC):** Publishes detailed signal reports with causality assessments enabling external verification
- **United Kingdom (MHRA):** Yellow Card summaries and published safety assessments with methodological information
- **Australia (TGA):** Minimal investigation transparency, no systematic methodology outputs in public reports

---

## Implications & Conclusions

### Data Source Integration Summary

| **System** | **Volume** | **Type** | **Plan Link** | **Public Trail** | **Claimant Access** |
|------------|------------|----------|---------------|------------------|---------------------|
| **DAEN** | 140,000+ reports | Passive spontaneous | No reconciliation with Output 2.4 documented | Database searchable but no signal investigation trails | Aggregate stats only, no causation data for 4,440 rejected/withdrawn claimants |
| **AusVaxSafety** | 6.8M+ AusVaxSafety survey responses gathered, 62K medical visits | Active proactive | No Output 2.4 linkage documented| Aggregate summaries only, no methodology | No individual case access |
| **Safety Reports** | 150+ published (33 months) | Synthesis communication | Zero Plan references | No PRR/MaxSPRT outputs, no audit trails | Reassurance only, no signal validation |

---

### Audit Conclusion

This analysis demonstrates extensive surveillance activities occurred: 140,000+ DAEN reports collected, 6.8M+ AusVaxSafety responses gathered, 150 signals investigated, 57 regulatory actions taken, 150+ reports published across 33 months.

FOI 4029-03 provides evidence that TGA prepared Strategy 2.3 methodology materials and presented these to the Advisory Committee on Vaccines in September 2021, demonstrating organisational capacity to prepare materials organised by Plan objectives for advisory body forums. In September 2024 the Department estimated 2,218+ pages of potentially relevant material for OAIC review (MR22/00538).

However, the systematic absence of Plan framework references in concurrent public reports, lack of documented data source reconciliation, unexplained methodology gaps in "expected rates" comparisons, observable surveillance degradation from enhanced to routine characteristics, and inadequate OAIC search scope that excluded advisory body containers collectively demonstrate a transparency gap between internal advisory body reporting and public accountability.

TGA's September 2024 search methodology excluded Advisory Committee containers where FOI 4029-03 exists—evidence of organisational capacity to prepare Plan-organised materials. This search scope inadequacy prevented identification of evidence directly relevant to assessing TGA's practical refusal defence claiming organisation by Plan objectives would be "impractical."

The systematic absence of Plan framework references across 150+ public reports, combined with evidence that Plan-organised materials were prepared for advisory bodies (FOI 4029-03) but excluded from concurrent public reporting and inaccessible through inadequately scoped FOI searches, demonstrates the Plan did not function as public accountability framework despite evidence of internal advisory body engagement.

**Standards Assessment:**
- **ISO 19011:** Audit evidence sufficient and appropriate
- **ANAO Principles:** Performance tracking against published strategy absent from public reports; advisory body received Plan-organised materials whilst public reports contained zero Plan references
- **CIOMS Working Group VIII:** Signal management documentation gaps identified
- **GVP IX:** No public audit trail of signal management activities despite 150 signal investigations

The question "Was the Plan implemented as operational accountability framework accessible to citizens?" cannot be resolved favourably. FOI 4029-03 demonstrates organisational capacity existed and materials were prepared for advisory body presentation, but systematic absence of this material from public reports and inadequate search methodology preventing identification through FOI processes demonstrates Plan-organised materials were prepared for an advisory-body context, but the systematic absence of comparable material from public reports prevents public verification of the Plan's implementation.

---

## References

1. World Health Organization. (2013). Vaccine Safety Basics: Learning Manual (Module 6: Signal Detection). p. 45-47. Background incidence rates and expected vs observed comparisons. https://iris.who.int/bitstream/handle/10665/340576/WHO-HIS-2013.06-eng.pdf

2. International Council for Harmonisation. (2004). ICH E2E Pharmacovigilance Planning. Step 4 Guideline. https://database.ich.org/sites/default/files/E2E_Guideline.pdf

3. Therapeutic Goods Administration. (2024). ICH Topic E 2 E – Pharmacovigilance Planning (PVP). International Scientific Guidelines Adopted in Australia. https://www.tga.gov.au/resources/resources/international-scientific-guidelines-adopted-australia/ich-topic-e-2-e-pharmacovigilance-planning-pvp

4. Therapeutic Goods Administration. (2021). COVID-19 vaccine weekly safety report – 03-03-2021. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-weekly-safety-report-03-03-2021

5. Therapeutic Goods Administration. (2021). COVID-19 vaccine weekly safety report – 23-12-2021. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-weekly-safety-report-23-12-2021

6. Therapeutic Goods Administration. (2022). COVID-19 vaccine safety report – 28-07-2022. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-28-07-2022

7. Therapeutic Goods Administration. (2022). COVID-19 vaccine safety report – 01-12-2022. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-01-12-2022

8. Therapeutic Goods Administration. (2023). COVID-19 vaccine safety report – 27-07-2023. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-27-07-2023

9. Therapeutic Goods Administration. (2023). COVID-19 vaccine safety report – 02-11-2023. https://www.tga.gov.au/news/covid-19-vaccine-safety-reports/covid-19-vaccine-safety-report-02-11-2023

10. Therapeutic Goods Administration. (2021). FOI 4029-03: Advisory Committee on Vaccines Meeting 25 Materials. https://www.tga.gov.au/sites/default/files/2023-01/foi-4029-03.PDF

11. Parliament of Australia. (2025). Senate Community Affairs Legislation Committee Estimates – 9 October 2025. Health Portfolio. Hansard sid=0003. https://www.aph.gov.au/Parliamentary_Business/Hansard/Hansard_Display?bid=committees/estimate/29000/&sid=0003

12. Therapeutic Goods Administration. (2024). FOI 5275: TGA response confirming it does not hold cancer incidence data requested by reference to the Comirnaty AusPAR (secured by this auditor under FOI 26-2581, decided 2 February 2026). https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/blob/main/primary-sources/foi/foi-5275-redacted.pdf

13. Malikova, M.A. (2020). Practical applications of regulatory requirements for signal detection and communications in pharmacovigilance. Therapeutic Advances in Drug Safety, 11, 1–15. Peer-reviewed pharmacovigilance reference establishing signal management as a documented process requiring tracked actions at every stage. https://doi.org/10.1177/2042098620909614

14. Parliament of Australia. (2025). Senate Question on Notice 559 — SQ25-001584: Covid-19 Vaccine Safety Monitoring Plan. Community Affairs Legislation Committee, Supplementary Budget Estimates 2025-26. TGA's formal written answer to direct Plan compliance question. https://www.aph.gov.au/Parliamentary_Business/Senate_estimates/ca/2025-26_Supplementary_Budget_estimates

15. Services Australia. (2025). COVID-19 Vaccine Claims Scheme, Question Time Brief QB25-000044 (updated 9 July 2025; claim counts as at 30 June 2025), released under FOI LEX 86604, PDF pp. 91-92. https://www.servicesaustralia.gov.au/sites/default/files/2025-12/lex-86604-documents.pdf

----

**Document Status:** Evidence-based analysis following ISO 19011, ANAO, ICH E2E, and GVP IX standards

**Last updated:** 24 December 2026

**Archive:** Complete 150+ report corpus preserved in National Library of Australia Trove and Internet Archive Wayback Machine

**Related Documentation:** 
- [Main Audit Report](documentation-gap-analysis-audit-report.pdf)
  
- [Compensation Analysis](https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/blob/main/analysis/compensation-analysis.md)


[↑ Back to top](#table-of-contents)
