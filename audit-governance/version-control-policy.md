# Version Control Policy

[![ISO 19011:2018](https://img.shields.io/badge/ISO-19011%3A2018-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/70017.html) [![ISO 15489-1:2016](https://img.shields.io/badge/ISO-15489--1%3A2016-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/62542.html) [![Open Access](https://img.shields.io/badge/Open%20Access-MIT%20Press%202012-E67E22?labelColor=E67E22&style=flat-square)](https://cyber.harvard.edu/hoap/Open_Access_(the_book)) [![Semantic Versioning](https://img.shields.io/badge/Semver-2.0.0-000000?labelColor=000000&style=flat-square)](https://semver.org/) [![Keep a Changelog](https://img.shields.io/badge/Keep%20a-Changelog-E67E22?labelColor=E67E22&style=flat-square)](https://keepachangelog.com/) [![OSINT Foundation](https://img.shields.io/badge/OSINT-Foundation%20Standards-1A7A4A?labelColor=000000&style=flat-square)](https://www.osintfoundation.com/osint/Standards.asp) [![ODNI](https://img.shields.io/badge/ODNI-IC%20OSINT%20Strategy-1B2A4A?labelColor=1B2A4A&style=flat-square)](https://www.dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf) [![Zenodo](https://img.shields.io/badge/Zenodo-Best%20Practice-blue?style=flat-square)](https://help.zenodo.org/) [![GitHub](https://img.shields.io/badge/GitHub-Release%20Management-000000?labelColor=000000&style=flat-square)](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) [![OpenTimestamps](https://img.shields.io/badge/OpenTimestamps-Bitcoin%20Timestamp-0070B8?labelColor=0070B8&style=flat-square)](https://opentimestamps.org) [![Arweave](https://img.shields.io/badge/Arweave-Permanent%20Storage-222326?labelColor=FF6700&style=flat-square)](https://www.arweave.org/yellow-paper.pdf)


## Table of Contents

- [Purpose](#purpose)
- [Scope](#scope)
- [Classification Rules](#classification-rules)
- [Maintenance Policy](#maintenance-policy)
- [Citation of the Report and the Dataset](#citation-of-the-report-and-the-dataset)
- [Guiding Standards](#guiding-standards)
- [Implementation](#implementation)
- [Release Workflow](#release-workflow)
  - [Version Numbering Scheme](#version-numbering-scheme)
  - [Standard Release Process](#standard-release-process)
  - [Rationale for Post-Release Verification](#rationale-for-post-release-verification)
  - [Verification Efficiency Principle](#verification-efficiency-principle)
  - [Implementation in Practice](#implementation-in-practice)
- [Rationale](#rationale)
- [References](#references)

## Purpose
This audit maintains detailed version history reflecting quality management, records management, and research transparency standards applied to regulatory accountability investigation.

## Scope

This version history records significant revisions and major updates to the audit documentation. Minor corrections, typographical fixes, and formatting changes are not individually logged here but are fully captured in the repository's commit history.

## Classification Rules

### Definition of a Major Update

A major update (X.0.0) is a substantive change that materially affects the structure, methodology, scope, or interpretive conclusions of the audit. This includes changes that alter analytical frameworks, introduce or remove primary datasets or evidence classes, or meaningfully revise established findings.

### Blockchain Release Rule

Blockchain verification is applied only to major updates (X.0.0) or to releases designated as stable reference points following a sustained period of inactivity or external citation requirements. Patch-level corrections and minor updates are excluded to ensure blockchain timestamps reflect stable, publication-relevant versions rather than routine iterative changes.

## Maintenance Policy

The repository is updated for material new evidence, significant corrections, substantive methodological or analytical changes, major developments in related oversight proceedings, or publication-related revisions. Routine procedural developments, minor correspondence and other changes that do not materially affect the research record may not result in an update.

Best efforts are made to document substantive changes. The Version History log is maintained on a best-efforts basis and is not exhaustive. For a complete record of all changes, refer to the repository's [commit history](https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/commits/main). The [commit activity chart](https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/graphs/commit-activity) shows the number of commits over time. It does not show how significant a change was.

**Live and fixed versions:** The live repository and website may include changes made since the latest release. Following Keep a Changelog principles¹¹, significant unreleased changes are recorded at the top of the Version History until the next release. Each tagged GitHub release¹² and its Zenodo version DOI¹⁸ is the fixed version for citation and checking. The repository distinguishes between revisions to the live working record and formally issued releases. This approach is informed by the records integrity principles of ISO 15489-1:2016², the audit report preparation, dating and distribution provisions of ISO 19011:2018 (6.5.1 and 6.5.2)¹, and the Revision and Release principles described by Klump et al. (2021)³⁰. DataCite's versioning guidance³¹ covers identifying and linking individual versions. Git commits record changes to the live repository; tagged GitHub releases and their Zenodo version DOIs identify the released versions intended for citation and checking. The live repository may be ahead of the latest release. Files identified as belonging to a release must correspond to that release.

**Review and improvement:** The Version History records every change. Changes that affect ratings or how evidence is described are also reviewed against the audit criteria, and the decision is recorded in the [Audit Review and Improvement Log](audit-review-and-improvement-log.md). This follows the monitoring and improvement guidance in ISO 19011:2018 (5.6 and 5.7).

**Archive records:** Each platform record (Zenodo, Mendeley Data and the Internet Archive) is a snapshot as at the release it was made for, and the repository is the live version. The aim is to refresh these records with the release ZIP at each release, not for each wording change in between.²⁸,²⁹ This is an aim, not a fixed rule. A record may be updated between releases where there is good reason, such as an error, a platform requirement or a new related publication. Metadata can be edited without a new version, but a change to the files calls for one.²⁸ The Harvard Dataverse record is the exception: it holds a single workbook, held on Harvard Dataverse only, and is not refreshed with the release ZIP. The Bitcoin and Arweave records identify the release ZIP by its SHA-256 hash and do not change.

## Citation of the Report and the Dataset

The audit has two related but separate outputs:

- **The report**, *Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan*, sets out the audit's method, findings and conclusions. Its resource type is report.
- **The dataset**, *A documentation dataset for the Australian COVID-19 Vaccine Safety Monitoring Plan*, holds the evidence matrix and data on which the findings rest. Its resource type is dataset.

Each output keeps its own title and is cited for what it contains: the report for the audit's findings and conclusions, and the dataset for reuse of the evidence matrix and data. Where a platform allows, each record names the other as related work.

The Zenodo record for each release is typed as a report, because the report is the principal output. The `CITATION.cff` file is typed as a dataset, because the Citation File Format allows only `software` or `dataset`.

## Guiding Standards

**ISO 19011:2018 - Guidelines for Auditing Management Systems**
- **Evidence-Based Approach** (Principle 6): Documentation of corrections, enhancements, and evidence additions through iterative refinement as FOI responses, OAIC submissions, Senate testimony, and peer collaboration provide new verifiable evidence.

**ISO 15489-1:2016 - Records Management**
- **Transparency**: All version changes publicly visible—every FOI response, OAIC submission update, and methodology refinement documented and traceable.
- **Integrity**: Records protected against unauthorised alteration through Git version control and blockchain timestamping, enabling retrospective changes to be identified and the integrity of preserved versions to be verified.
- **Accountability**: Clear responsibility for version changes with documented rationale—corrections, evidence additions, and analytical refinements explicitly identified.
- **Availability**: Complete version history retrievable through GitHub and long-term archives (Zenodo, SSRN, Mendeley Data, Harvard Dataverse, SocArXiv, National Library of Australia, Arweave, blockchain), enabling independent verification by oversight bodies.

**Open Access Principles**
- **Free accessibility**: All versions publicly available without paywalls or restrictions, enabling OAIC, Ombudsman, ANAO, Parliament, and peer reviewers to access the complete evidence base [Suber, 2012](https://cyber.harvard.edu/hoap/Open_Access_(the_book)).³,⁴
- **Reusability**: Content licensed under CC BY 4.0 enabling adaptation and reuse with attribution by researchers, oversight bodies, and FOI applicants.
- **Persistent identifiers**: Zenodo DOIs provide persistent citability for regulatory proceedings, academic citation, and parliamentary reference.
- **Version transparency**: Full evolution of findings visible—showing how TGA FOI responses, OAIC reviews, and Senate testimony shaped analysis since February 2022.

See also: [Open Access Framework](../README.md#open-access-framework)

**Open Source Intelligence (OSINT) Methodology**
- **Systematic collection**: Structured evidence gathering from FOI releases, OAIC submissions, Senate Hansard, TGA publications, and official databases following IC tradecraft standards [ODNI, 2024](https://www.dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf).
- **Source verification**: Cross-referencing TGA statements across FOI responses, OAIC submissions, Senate testimony, and published reports to identify inconsistencies and contradictions [Glassman & Kang, 2012](https://doi.org/10.1016/j.chb.2011.11.014).⁵
- **Transparent documentation**: Complete search methodology documented—FOI request scope, OAIC-directed searches, disclosure log analysis—following IC sourcing requirements [ODNI, 2024](https://www.dni.gov/files/documents/ICD/ICS-206-01.pdf) and professional OSINT standards [OSINT Foundation, 2024](https://www.osintfoundation.com/osint/Standards.asp).
- **Replicability**: Evidence collection process structured to enable oversight bodies to independently verify findings using identical FOI/OAIC/Senate sources, following professional OSINT standards [OSINT Foundation, 2024](https://www.osintfoundation.com/osint/Standards.asp).

**Research Integrity Standards**
- **Reproducibility**: Detailed changelogs document how findings evolved as TGA responses contradicted earlier positions—enabling reviewers to trace analytical development, and a citation that gives the version lets a reader confirm they hold the version cited.²¹,²⁷
- **Falsifiability**: Version history creates a dated, versioned record of claims at each point—TGA can disprove findings by producing contradicting documentation.²²
- **Intellectual honesty**: Corrections openly acknowledged rather than silently fixed—arithmetic errors, citation corrections, and analytical refinements explicitly documented.

## Implementation

This audit employs comprehensive version control combining records management standards with OSINT investigative methodology:

- **Git version control**: Every FOI response incorporation, OAIC submission update, and methodology refinement tracked with descriptive commit messages.
- **Version numbering**: Major versions (e.g., 2.0.0) mark substantive changes meeting the Major Update criteria, such as major new FOI or OAIC evidence, significant Senate evidence, or material changes to the audit methodology or findings; patch-level releases (e.g., 1.9.2, 1.9.3, 1.9.4) document corrections, evidence additions, and analytical refinements that do not meet that threshold.
- **Structured changelogs**: Human-readable history documenting what changed (new evidence), why it changed (FOI response, OAIC finding), and what remained unchanged (core findings).
- **OSINT documentation**: FOI request methodology, OAIC search scope analysis, disclosure log sweep, and source verification processes documented in Appendix A of [Main Audit Report](../analysis/documentation-gap-analysis-audit-report.pdf) for independent replication.
- **Long-term archiving**: Zenodo DOI, Mendeley Data DOI, Harvard Dataverse DOI, SSRN and SocArXiv preprint deposits, blockchain timestamping (Bitcoin, Arweave), National Library of Australia and Internet Archive web snapshots help the version history survive potential GitHub removal.¹⁷
- **Version-agnostic filenames**: Documents use stable filenames with version control through Git tags—enabling persistent citation in OAIC submissions, Ombudsman complaints, and Senate references.
  
**See:** [Complete Version History](version-history.md) and [Audit Review and Improvement Log](audit-review-and-improvement-log.md)

## Release Workflow

This audit follows a structured release process ensuring blockchain verification integrity while maintaining version control transparency:

### Version Numbering Scheme

**Semantic Versioning Adapted for Audit Context:¹⁰**
- **Major versions (X.0.0)**: Fundamental methodology changes or scope revisions
- **Minor versions (1.X.0)**: Content updates including new FOI evidence, analytical enhancements, or findings refinements
- **Patch versions (1.9.X)**: Technical corrections or minor documentation updates without substantive content changes

### Standard Release Process

Following ISO 15489-1:2016 records management principles² and OSINT documentation standards⁶,⁷,⁸,⁹, releases follow this workflow:

**Phase 1: Content Finalisation**
1. Finalise all content changes (new FOI evidence, analytical updates, methodology refinements)
2. Update version number and date in README and CITATIONS
3. Document changes in version-history.md following Keep a Changelog principles¹¹
4. Commit changes to Git with descriptive message

**Phase 2: Release and Academic Archival**
1. Create Git tag (e.g., `v1.9.1`)
2. Push to GitHub and create GitHub Release¹²
3. Upload to Zenodo and obtain DOI
4. Zenodo concept DOI automatically captures all versions¹⁸; each version has its own DOI, and a citation gives the version so a reader can confirm they hold the version cited²⁷
5. Update DOI badge in README
6. Update version-history.md archive note: "Zenodo DOI current. Blockchain and Arweave verification pending."

**Phase 3: Blockchain Verification**
1. Download the release ZIP once and record its SHA-256. Use that file for every step
2. Create the Bitcoin timestamp with OpenTimestamps (OP_RETURN transaction)¹⁴,¹⁵ and keep the pending proof
3. Upload the same ZIP to Arweave decentralised storage¹⁶
4. After Bitcoin confirmation, upgrade the proof²⁶ and record the block number, block hash and transaction ID
5. Download the Arweave copy and confirm that its SHA-256 matches²³. Until it does, record the check as pending
6. Keep the ZIP, proofs and screenshots in at least two separate locations²⁴,²⁵
7. Update the verification records, version-history.md, the README archive note ("Zenodo DOI current. Bitcoin timestamp: [tx]. Arweave: [ID].") and the GitHub Release notes

### Rationale for Post-Release Verification

Blockchain verification occurs after public release rather than before to ensure cryptographic integrity of the published version:

- **Authenticity principle²**: Blockchain verifies the published version with stable DOI, not a pre-release draft—this ensures verification references the canonical academic record
- **ISO 15489-1:2016 alignment²**: Blockchain verification provides proof of existence at a point in time for the publicly accessible version—the published version is identified by its SHA-256 hash, and verification proves when it was fixed
- **OSINT standards⁶,⁸,⁹**: Verification metadata documents *when* the published evidence was fixed, not *what* evidence contains—this separation ensures independent verification of investigative findings
- **Audit trail transparency¹³**: Sequential workflow (content → release → verification) creates clear evidence sequence: findings documented, then publicly released with DOI, then cryptographically proven to exist at that time
- **Flexibility**: Allows minor corrections before cryptographic timestamping while maintaining complete transparency through version control

This workflow ensures the blockchain verifies the published, DOI-referenced version accessible to oversight bodies, following records management best practices for accountability infrastructure¹⁸⁻²⁰.

### Verification Efficiency Principle

This workflow minimises complexity while maintaining verification integrity. Following OSINT reproducibility standards⁷,⁸ and ISO 19011:2018 risk-based approach¹, the three-phase process uses the minimum steps necessary to achieve cryptographic proof:

- **Single version per release**: Content and verification combined in one version (e.g., v1.9.1) rather than multiple patches, reducing version tracking overhead
- **Sequential workflow**: Linear progression (content → release → verification) enables independent verification at each stage
- **Persistent results**: Each phase produces persistent or independently verifiable outputs (Git commits, GitHub releases, Zenodo DOI, blockchain transactions)
- **Minimal dependencies**: Three verification mechanisms (Git, Zenodo, Bitcoin/Arweave) provide redundancy without excessive complexity

Simpler verification workflows reduce error opportunities while increasing transparency—oversight bodies can reproduce the verification chain without navigating multiple version variants or complex metadata structures.

### Implementation in Practice

**Example workflow for v1.X.X release:**
```
v1.X.X (Content Finalisation)
├─ New evidence added
├─ Analysis updated  
├─ version-history.md documented
├─ Archive note set to: "Zenodo DOI current. Blockchain and Arweave verification pending"
└─ Content committed to Git

v1.X.X (Release and Academic Archival)
├─ Git tagged and pushed to GitHub
├─ GitHub Release created (triggers Zenodo upload automatically)
└─ Verified on Zenodo (Concept DOI: 10.5281/zenodo.17731054)

v1.X.X (Blockchain Verification)
├─ Bitcoin timestamp recorded¹⁴,¹⁵ (tx: OP_RETURN abc123...)
├─ Arweave storage confirmed¹⁶ (tx: xyz789...)
├─ Proof upgraded after Bitcoin confirmation²⁶
├─ Arweave download-back SHA-256 matched²³
├─ ZIP, proofs and screenshots backed up separately²⁴,²⁵
├─ version-history.md updated with verification details
├─ GitHub Release notes updated
└─ Archive note updated to: "Zenodo DOI current. Bitcoin timestamp: [tx]. Arweave: [ID]."
```

This structured approach ensures the blockchain verifies the published version with stable DOI, enabling independent verification by oversight bodies following IC OSINT verification standards.⁷,⁸

A practical [release checklist](../audit-governance/release-checklist.md) provides step-by-step guidance for executing the three-phase workflow, covering content finalisation, release and academic archival, and blockchain verification.

## Rationale

Regulatory accountability research faces inherent information asymmetry—TGA controls internal records while citizens rely on disclosed material subject to FOI redactions, practical refusals, and contradictory institutional positions.

This audit applies transparency and records management standards to its own methodology, modelling the accountability expected of public institutions, while employing OSINT principles to systematically gather and verify TGA's publicly available statements.

Detailed version control combined with OSINT documentation serves multiple accountability purposes:

1. **Documents evolution**: Shows how findings developed as TGA positions shifted—initial FOI refusals (2022), OAIC-directed sample searches (September 2024), subsequent practical refusal (June 2025), and Senate testimony confirming no systematic tracking (October 2025).
2. **Prevents retrospective revision**: Creates a dated, versioned record, which makes silent correction of claims detectable if TGA later produces contradicting documentation—all prior versions remain accessible.
3. **Demonstrates rigour**: Shows systematic, evidence-based OSINT methodology rather than predetermined conclusions—findings emerged from documented contradictions in TGA's own statements.
4. **Enables verification**: Allows ANAO, OAIC, Ombudsman, Parliament, and peer reviewers to examine both analytical development and independently replicate FOI/Senate/OAIC evidence gathering.
5. **Builds trust**: Transparent error correction demonstrates intellectual honesty—documented OSINT methodology enables oversight bodies to verify investigative approach meets IC standards.

Version history combined with OSINT documentation enables accountability infrastructure—proving claims evolved through systematic evidence gathering from TGA's own statements while meeting international standards for records integrity, audit quality, and intelligence community investigative methodology.

## References

**International Standards:**

1. ISO 19011:2018 - Guidelines for Auditing Management Systems. [International Organization for Standardization](https://www.iso.org/standard/70017.html).

2. ISO 15489-1:2016 - Information and documentation — Records management — Part 1: Concepts and principles. [International Organization for Standardization](https://www.iso.org/standard/62542.html).

**Open Access:**

3. Suber, P. (2012). *Open Access*. MIT Press. Chapter 10: Self-Help. <https://cyber.harvard.edu/hoap/Open_Access_(the_book)>

4. Suber, P. (n.d.). How to make your own work open access. Harvard Open Access Project. <https://cyber.harvard.edu/hoap/How_to_make_your_own_work_open_access>

**OSINT Methodology:**

5. Glassman, M., & Kang, M. J. (2012). Intelligence in the internet age: The emergence and evolution of Open Source Intelligence (OSINT). *Computers in Human Behavior*, 28(2), 673–682. <https://doi.org/10.1016/j.chb.2011.11.014>

6. Office of the Director of National Intelligence. (2024). *The IC OSINT Strategy 2024-2026*. <https://www.dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf>

7. Office of the Director of National Intelligence. (2024). Intelligence Community Directive, 206: Sourcing Requirements for Disseminated Analytic Products. Technical Amendment <https://www.dni.gov/files/documents/ICD/ICD-206.pdf>

8. OSINT Foundation. (2024). *Principles for OSINT Professionals*. <https://www.osintfoundation.com/osint/Standards.asp>

9. Office of the Director of National Intelligence. (2024). *Intelligence Community Directive, ICS-206-01*. <https://www.dni.gov/files/documents/ICD/ICS-206-01.pdf>

**Version Control and Release Management:**

10. Preston-Werner, T. (2013). Semantic Versioning 2.0.0. <https://semver.org/spec/v2.0.0.html>

11. Keep a Changelog. <https://keepachangelog.com/>

12. GitHub. (2024). Managing releases in a repository. GitHub Docs. <https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository>

13. GitHub. (2024). Reviewing the audit log for your organisation. GitHub Docs. <https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization>

**Blockchain Verification and Archival:**

14. OpenTimestamps. (2024). OpenTimestamps: Scalable, trustless, distributed timestamping with Bitcoin. https://opentimestamps.org

15. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. <https://bitcoin.org/bitcoin.pdf>

16. Williams, S., Diordiiev, V., Berman, L., Raybould, I., & Uemlianin, I. (n.d.). *Arweave: A protocol for economically sustainable information permanence* (Yellow Paper, draft 1). <https://arweave.org/yellow-paper.pdf>

17. Internet Archive. (2024). Wayback Machine. <https://web.archive.org/>
    
18. Zenodo Support. (n.d.). What is DOI versioning? <https://support.zenodo.org/help/en-gb/1-upload-deposit/97-what-is-doi-versioning>

**Records Management:**

19. National Archives of Australia. (n.d.). *Information Management Standard for Australian Government* (aligned with AS ISO 15489.1:2017). https://www.naa.gov.au/information-management/standards/information-management-standard-australian-government

20. National Archives of Australia. (2015). *Australian Government Recordkeeping Metadata Standard (AGRkMS) Version 2.2*. https://www.naa.gov.au/sites/default/files/2019-09/AGRkMS-Version-2.2-June-2015_tcm16-93990_1.pdf

**Research Transparency:**

21. Nosek, B. A., et al. (2015). Promoting an open research culture. *Science*, 348(6242), 1422–1425. <https://doi.org/10.1126/science.aab2374>

22. Munafò, M. R., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour*, 1(0021). <https://doi.org/10.1038/s41562-016-0021>

**Release Verification:**

23. Digital Preservation Coalition. (n.d.). *Digital Preservation Handbook: Fixity and checksums*. <https://dpconline.org/handbook/technical-solutions-and-tools/fixity-and-checksums>

24. NDSA Levels of Preservation Revisions Working Group. (2019). *Levels of Digital Preservation Matrix V2.0*. <https://osf.io/2mkwx/>

25. Guttman, B., White, D. R., & Walraven, T. (2022). *Digital evidence preservation: Considerations for evidence handlers* (NIST IR 8387). National Institute of Standards and Technology. <https://doi.org/10.6028/NIST.IR.8387>

26. OpenTimestamps. (n.d.). *OpenTimestamps client* [README]. <https://github.com/opentimestamps/opentimestamps-client>

**Data Citation and Versioning:**

27. Dataverse Project. (n.d.). *Data Citation Best Practices*. <https://dataverse.org/best-practices/data-citation/>

28. Zenodo. (n.d.). *Manage versions*. <https://help.zenodo.org/docs/deposit/manage-versions>

29. The Turing Way Community. (n.d.). *Citable versioning*. <https://book.the-turing-way.org/communication/citable/citable-versioning>

30. Klump, J., Wyborn, L., Wu, M., Martin, J., Downs, R. R., & Asmi, A. (2021). Versioning data is about more than revisions: A conceptual framework and proposed principles. *Data Science Journal*, 20(1), 12. <https://doi.org/10.5334/dsj-2021-012>

31. DataCite. (n.d.). *Versioning*. DataCite Support. <https://support.datacite.org/docs/versioning>

**Last updated**: 2 January 2027

[↑ Back to top](#table-of-contents)
