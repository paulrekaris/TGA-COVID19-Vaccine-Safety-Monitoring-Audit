# Blockchain and Archival Verification Records

This audit is protected by multiple verification and archival methods including version control/reproducibility (GitHub), blockchain-based cryptographic verification (Bitcoin, Arweave), web archival services (Internet Archive Wayback Machine, direct upload, NLA Legal deposit + Australian Web Archive), source code archiving (Software Heritage), and academic repositories (Zenodo, Harvard Dataverse, SSRN, SocArXiv, Mendeley Data).

[![Permanent Archive](https://img.shields.io/static/v1?label=Permanent+Archive&message=Multi+Layer+Verification&color=2D6F4D&labelColor=512B58)](permanent-archive-records-2026-12-22.pdf) [![NLA](https://img.shields.io/static/v1?label=NLA&message=Web+Archive&color=2D6F4D&labelColor=512B58)](https://webarchive.nla.gov.au/tep/221557) [![National Library of Australia](https://img.shields.io/badge/National%20Library%20of%20Australia-Collection%20Development%20Policy-000000?labelColor=000000&style=flat-square)](https://www.library.gov.au/visit/about-us/corporate-information/collection-policies-and-plans/collection-development-policy)

[![ISO 19011:2018](https://img.shields.io/badge/ISO-19011%3A2018-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/70017.html) [![ISO 15489-1:2016](https://img.shields.io/badge/ISO-15489--1%3A2016-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/62542.html) [![ISO 14721:2025](https://img.shields.io/badge/ISO-14721%3A2025-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/87471.html) [![LOCKSS](https://img.shields.io/badge/LOCKSS-Lots%20of%20Copies%20Keep%20Stuff%20Safe-8C1515?labelColor=8C1515&style=flat-square)](https://www.lockss.org/) 

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.17731054-blue)](https://doi.org/10.5281/zenodo.17731054) [![Harvard Dataverse](https://img.shields.io/badge/Harvard%20Dataverse-10.7910%2FDVN%2FBDKZQJ-A51C30?labelColor=A51C30)](https://doi.org/10.7910/DVN/BDKZQJ) [![SSRN Author Page](https://img.shields.io/badge/SSRN-Author%20Page-0a4d8c?labelColor=0a4d8c)](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=10574598) [![SocArXiv](https://img.shields.io/badge/SocArXiv-10.31235%2Fosf.io%2Fsb4gz-C0392B?labelColor=C0392B)](https://osf.io/preprints/socarxiv/sb4gz) [![Mendeley Data](https://img.shields.io/badge/Mendeley%20Data-10.17632%2Fy5wmt6f8j9-000000?labelColor=000000&color=000000)](https://doi.org/10.17632/y5wmt6f8j9) [![NIH National Library of Medicine](https://img.shields.io/badge/NIH%20National%20Library%20of%20Medicine-Dataset%20Catalog-6B6B6B?labelColor=6B6B6B)](https://datasetcatalog.nlm.nih.gov/searchResults?filters=&sort=rel&query=Paul+Rekaris&page=1&size=10) 

[![Bitcoin Timestamp](https://img.shields.io/badge/Bitcoin%20Timestamp-3%20Dec%202026-F7931A?labelColor=000000&logo=bitcoin)](bitcoin-timestamp-verification-2026-12-05.png) [![Bitcoin Block Explorer](https://img.shields.io/badge/Bitcoin-Block%20978564-F7931A?labelColor=000000&logo=bitcoin)](https://mempool.space/block/00000000000000000000482f278dc3a237af2b2f50deb6705038626d1e79ce16) [![Arweave verify](https://img.shields.io/badge/Arweave-Verify%20on--chain-FF4E42)](https://viewblock.io/arweave/tx/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc) [![Arweave retrieve](https://img.shields.io/badge/Arweave-Retrieve%20files-000000)](https://turbo-gateway.com/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc) [![Internet Archive](https://img.shields.io/badge/Internet%20Archive-Full%20Repository-black?logo=internetarchive&logoColor=white)](https://archive.org/details/tga-covid-19-vaccine-safety-monitoring-audit-v-1.9.7) [![Software Heritage](https://img.shields.io/badge/Software%20Heritage-7%20Dec%202026-E20026?labelColor=E20026)](https://archive.softwareheritage.org/swh:1:dir:82c15e3922f79a70249ea4a74eb1d9aae64c8f7b;origin=https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit;visit=swh:1:snp:4de19fddac18246e2be363ca30fc29757ed41e31;anchor=swh:1:rev:aeeb66fa42345954dbc639d49fdcdd0d8ccd5aef)

## Research Infrastructure Architecture

| Function | Purpose | Mechanism | Question Answered |
|---|---|---|---|
| Scholarly dissemination | Discoverability and academic reach | SSRN, SocArXiv | Can it be found and read? |
| Research data preservation | Long-term access to evidence | Harvard Dataverse, Mendeley Data | Is the evidence independently accessible? |
| Citable archival record | Stable scholarly citation | Zenodo DOI | Can it be precisely cited? |
| Reproducibility and version control  | Transparency and independent replication, and version history | GitHub | Can the methodology be traced and replicated? |
| Long-term preservation | Protection against loss or suppression | NLA, Internet Archive, Software Heritage | Will it survive platform failure? |
| Cryptographic verification | Proof of existence and integrity | Bitcoin OpenTimestamps, Arweave | Did it exist at a specific point in time? |


## Table of Contents

- [Purpose and limits of the archival method](#purpose-and-limits-of-the-archival-method)
- [Case study: How a DOI record can be removed with little notice](#case-study-how-a-doi-record-can-be-removed-with-little-notice)
- [Rationale for Platform Selection](#rationale-for-platform-selection)
- [National Library of Australia – National edeposit (NED)](#national-library-of-australia--national-edeposit-ned)
- [National Library of Australia – Australian Web Archive (AWA)](#national-library-of-australia--australian-web-archive-awa)
- [Zenodo Archive](#zenodo-archive)
- [Harvard Dataverse – Harvard University Research Data Repository](#harvard-dataverse--harvard-university-research-data-repository)
- [SSRN – Social Science Research Network](#ssrn--social-science-research-network)
- [SocArXiv – OSF Preprints (Social Sciences)](#socarxiv--osf-preprints-social-sciences)
- [Mendeley Data – Elsevier Dataset Repository](#mendeley-data--elsevier-dataset-repository)
- [NIH National Library of Medicine – Dataset Catalog](#nih-national-library-of-medicine--dataset-catalog)
- [Bitcoin Timestamp (OpenTimestamps)](#bitcoin-timestamp-opentimestamps)
- [Arweave Permanent Storage](#arweave-permanent-storage)
- [Internet Archive (Wayback Machine)](#internet-archive-wayback-machine)
- [Internet Archive – Direct Upload](#internet-archive--direct-upload)
- [Software Heritage Archive](#software-heritage-archive)
- [Combined Verification](#combined-verification)
- [Update Policy](#update-policy)
- [References](#references)


## Purpose and limits of the archival method

The method avoids a single point of failure, because each risk below is covered by more than one layer. This is consistent with ISO 15489-1:2016¹ (records that stay authentic, reliable, intact and usable) and the LOCKSS principle² of keeping many copies. The audit makes findings about a public regulator, so a reader testing them needs to know which version said what and that it has not changed since. Checking a release needs only the release file and its timestamp proof.

The archive addresses five risks:

- **Platform failure.** Web content cited in scholarship often disappears: one study found about one in five science, technology and medicine articles cited web content that could no longer be reached³. Code hosting is no safer: when Gitorious and Google Code closed in 2015, more than 1.5 million projects had to move⁴. The audit is held on separate platforms: GitHub, Zenodo, Harvard Dataverse, Mendeley Data, SSRN and SocArXiv.
- **Loss in one country.** Copies sit in Australia (National Library of Australia), the United States (Harvard Dataverse, Internet Archive), Europe (Zenodo, Software Heritage) and the Netherlands (DANS, for Mendeley Data).
- **Alteration or backdating, including by rewriting repository history.** Releases 1.9.2 and 1.9.7 carry SHA-256 hashes and Bitcoin OpenTimestamps proofs⁵⁻⁷, with an Arweave copy of the archive.
- **Disputes over which version said what.** Ratings changed between releases, so each release is dated and versioned.
- **Loss of the evidence.** The repository holds the primary sources and Harvard Dataverse holds the coded register.

The design has limits:

- A timestamp shows that a file existed in a given form on a given date. It does not show that the ratings are correct.
- Each timestamp covers one release only.
- Records are snapshots with no guarantee of future availability. Several copies reduce the risk of loss without removing it.
- Independent scrutiny comes from review, not from preservation.
- Repository terms can reserve the right to remove deposited content at any time⁸, so a DOI on any one platform is not guaranteed. Each platform also applies its own rules on identifiers, duplicate deposits, licensing and metadata, and may apply them after a record is published.

In this folder, "permanent" describes an intention to retain and preserve the records indefinitely, not a guarantee that any storage system, archive or access point will exist or remain available forever. This follows ISO 14721 (OAIS, clause 1.1), under which long-term preservation may extend indefinitely even if the archive itself is not permanent, and ISO 15489-1¹ (clause 9.9), which recognises transfer to an archive for permanent retention as a disposition outcome for records (see Preservation Standard).

## Case study: How a DOI record can be removed with little notice 

> In late 2026, a repository holding a research dataset notified this depositor that the record breached its terms and would be removed. The depositor had been transparent in the record's metadata about where else the work was held, and earlier versions of the record had been published without objection. The record had already been cited and indexed elsewhere, meaning its removal risked breaking established links. This depositor sought a review, and the record was retained following negotiation with senior repository staff and agreement on a practical solution.
>
> **The risk.** A DOI does not, by itself, guarantee the continued availability of the underlying content. Copying a record across platforms provides protection against the failure of any one platform, but each repository operates under its own policies and retains its own authority over deposited content. A record can therefore be removed or restricted at any time, independently of any technical failure, including where the depositor believes the deposit complies with the repository's requirements and earlier versions were accepted.
>
> **Lessons.** Depositors should examine each repository's deposit policies before depositing, including provisions concerning separate identifiers, duplicate deposits, licensing and metadata, and should not assume that a deposit accepted today is guaranteed to remain hosted. Each repository should have a distinct preservation or dissemination role, with one clearly designated primary record for citation. Where removal cannot be avoided, the depositor should seek deaccession rather than deletion, so that the DOI continues to resolve to a landing page. A DOI alone should not be relied upon to establish the identity or contents of a particular release. The release file, its hash where recorded and independently verifiable timestamp evidence should be preserved separately from the repository record, which provides an independent means of establishing what was released and when, even if a repository subsequently restricts or removes the deposited material.

## Rationale for Platform Selection

Archival platforms were selected across three functional categories to prevent a single point of failure and to support dissemination, reproducibility, and national long-term preservation. Together they form a multi-layer stack consistent with the LOCKSS principle and ISO 14721 (OAIS), as set out below, while supporting verification of each release.

The multi-layer approach follows the LOCKSS principle ("Lots of Copies Keep Stuff Safe")², the long-established digital preservation practice of keeping many copies in separate places so that no single archive, platform or jurisdiction is a single point of failure for material of enduring public significance.

**Dissemination and Reach**
- **SSRN**: Preprint repository for social science, law, economics and public policy⁹; maximises reach across policy, law, and public administration communities
- **SocArXiv/OSF**: Primary open-access preprint repository for social science; registered by ORCID; hosted by the Center for Open Science

**Reproducibility and Archiving**
- **GitHub**: Live repository hosting complete methodology, evidence, and data for independent replication
- **Zenodo**: CERN-backed long-term archive; assigns versioned DOIs enabling precise academic citation; concept DOI captures all versions
- **Harvard Dataverse**: Harvard University research data repository; DOI-registered scholarly dataset archive supporting long-term preservation, discoverability, citation, and reproducibility
- **Mendeley Data**: Elsevier dataset repository powered by Digital Commons Data; DOI-supported, preserved long term by DANS (Dutch national research data repository, Royal Netherlands Academy of Arts and Sciences)¹⁰; FAIR data principles¹¹; companion dataset to SSRN preprint

**National Preservation and Decentralised Verification**
- **National Library of Australia (AWA)**: Legal deposit confirming heritage preservation as a significant Australian policy publication
- **Internet Archive**: International web preservation via direct upload and Wayback Machine snapshots
- **Software Heritage**: Non-profit archive of public source code, launched by Inria and partnered with UNESCO¹² ¹³; holds a capture of the repository and its commit history, identified by an intrinsic identifier (SWHID) that can be checked against the content
- **Arweave**: Decentralised blockchain storage; an altered copy would no longer match the recorded transaction¹⁴
- **Bitcoin timestamp**: OpenTimestamps OP_RETURN transaction; proof of existence recorded on the Bitcoin blockchain

The blockchain and decentralised storage layers provide tamper-evident verification aligned with OSINT methodology, the ISO 19011¹⁵ evidence-based approach, and ISO 15489-1:2016¹ records management principles, so that each release can be independently verified and no single platform failure removes the record.

---

## National Library of Australia – National edeposit (NED)

**Deposit ID:** NED508051  
**NLA Reference ID:** NED508051P1195319  
**Deposit Date:** 15 December 2026, 9:58 PM AEDT  
**Version:** v1.9.7 (November 2026, updated 14 December 2026)  
**Publisher:** Paul Rekaris  
**Access conditions:** Openly on the internet  

**Previous deposit**  
**Deposit ID:** NED504774  
**NLA Reference ID:** NED504774P1191058  
**Deposit Date:** 1 December 2026, 4:39 PM AEDT  
**Version:** v1.9.7  
**File:** TGA COVID 19 Vaccine Safety Monitoring Audit V 1.9.7  
**Publisher:** Paul Rekaris  
**Access conditions:** Openly on the internet  

**Previous deposit**  
**Deposit ID:** NED489686  
**NLA Reference ID:** NED489686P1157886  
**Deposit Date:** 15 September 2026, 5:14 PM AEST  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan — v1.9.5  
**Version:** v1.9.5  
**Year of publication:** 2026  
**Publication type:** New Multipart Monograph Title  
**Deposit method:** Online (General)  
**File:** documentation-gap-analysis-audit-report-v1_9_5.pdf  
**Publisher:** Paul Rekaris  
**Access conditions:** Openly on the internet  
**Discovery:** Discoverable via Trove (https://trove.nla.gov.au/)

**Previous deposit**  
**Deposit ID:** NED484448        
**NLA Reference ID:** NED484448P1148567                
**Deposit Date:** 19 August 2026, 1:49 PM AEST  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan – August 2026, v1.9.4  
**Version:** v1.9.4  
**Year of publication:** 2026  
**File:** documentation-gap-analysis-audit-report-v1_9_4.pdf  
**Publisher:** Paul Rekaris  
**Access conditions:** Openly on the internet  

**Previous deposit**  
**Deposit ID:** NED477153  
**NLA Reference ID:** NED477153P1133159  
**Deposit Date:** 14 July 2026, 10:16 AM AEST  
**Version:** v1.9.3 (16 June 2026)  
**File:** documentation-tga-covid19-vaccine-safety-monitoring-audit-rekaris-2026.pdf  
**Size:** 1.1 MB  
**Status:** Available via Trove

### Significance

National edeposit fulfils Commonwealth digital legal deposit requirements¹⁶. Registered with the National Library of Australia for long-term preservation as part of Australia's official national collection.

### Access

**Direct Link:** https://nla.gov.au/nla.obj-4238332288 (Multi-part monograph)   
**Trove Discovery:** https://trove.nla.gov.au/  

---

## National Library of Australia – Australian Web Archive (AWA)

**Archive ID:** 20260204014956 (first capture)  
**NLA Reference:** Australian Web Archive (AWA) selective capture  
**Archive Date:** 4 February 2026, 12:49 PM AEDT (first capture)  
**Title:** TGA COVID-19 Vaccine Safety Monitoring Audit  
**Target:** https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit  
**Status:** Publicly accessible via webarchive.nla.gov.au and Trove  
**Captures:** the [NLA title page](https://webarchive.nla.gov.au/tep/221557) lists, as at 24 December 2026, captures on 4 and 6 February 2026, then monthly from 10 March to 10 October 2026, and a capture on 21 December 2026.  
**Advice from the Library:** the Web Archiving section of the National Library of Australia advised by email on 22 December 2026 that a new capture of the repository was made on 21 December 2026 and that it will now capture the repository quarterly. That capture is now listed on the title page.

### Significance

AWA is a selective web archive operated by the National Library of Australia. The NLA selects content according to collection policies and priorities for material of national relevance and significance. Selection for AWA archiving means the Library chose to preserve this audit as part of Australia's national information heritage. Archival capture supports long-term public access to the evidence, methodology, and findings independent of third-party platforms.

### Access

**Direct Link:** https://webarchive.nla.gov.au/awa/20260204014956/https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/     
**Trove Discovery:** https://trove.nla.gov.au/  

---

## Zenodo Archive

**DOI:** 10.5281/zenodo.17731054 (all versions)  
**Version DOI:** 10.5281/zenodo.24706077  
**Version:** v1.9.7  
**Date:** 1 December 2026  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan     
**Author:** Paul Rekaris     
**Licence:** CC BY 4.0     
**Status:** PUBLISHED — Publicly Accessible     
**Registered:** ORCID   

### Significance

Zenodo is a general-purpose open research repository operated by CERN and developed under the European OpenAIRE programme. It provides DOI-backed long-term archiving for research outputs of all kinds. As the primary citable identifier for this audit, the Zenodo DOI provides stable academic referencing independent of any single platform. CERN backing provides institutional credibility and a long-term preservation commitment¹⁷. Each major release receives its own versioned DOI, enabling precise citation of specific versions, while a persistent concept DOI (10.5281/zenodo.17731054) links all versions and always resolves to the latest release.

### Access

**Direct Link:** https://doi.org/10.5281/zenodo.17731054

---

## Harvard Dataverse – Harvard University Research Data Repository

**DOI:** 10.7910/DVN/BDKZQJ  
**Published:** 11 May 2026 (version 13, 15 December 2026)  
**Title:** TGA COVID-19 Vaccine Safety Monitoring Plan: Implementation and Governance Evidence Register and Coded Findings (2021–2026)  
**Author:** Paul Rekaris  
**Licence:** CC BY 4.0  
**Status:** PUBLISHED — Publicly Accessible  
**Persistent Identifier Provider:** DataCite  
**Indexed:** DOI-registered scholarly repository infrastructure

### Significance

Harvard Dataverse is a research data repository run by Harvard University’s Institute for Quantitative Social Science and open to researchers worldwide. It provides DOI-backed archival preservation, citation infrastructure, metadata indexing, and long-term public access for research datasets. Publication in Harvard Dataverse supports transparency, reproducibility, discoverability, and independent verification of the audit evidence base. The repository forms part of the project’s multi-layer preservation architecture built around the LOCKSS principle (“Lots of Copies Keep Stuff Safe”), so that the evidence register and coded findings stay accessible if any single platform or jurisdiction fails¹⁸.

### Access

**Direct Link:** https://doi.org/10.7910/DVN/BDKZQJ

**How to cite:** Give the version shown on the record and the DOI, following the [Dataverse data citation standard](https://dataverse.org/best-practices/data-citation/). The record holds one workbook, held on Harvard Dataverse only, and the version lets a reader confirm they hold the version cited.

----

## SSRN – Social Science Research Network

**Submission Date:** January 12, 2026  
**Posted Date:** March 2026  
**Abstract ID:** 6333058  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan  
**Author:** Paul Rekaris  
**DOI:** 10.2139/ssrn.6333058  
**Author page:** [SSRN author page](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=10574598)  
**Companion Dataset** (Mendeley Data): 10.17632/y5wmt6f8j9  
**Licence:** CC BY 4.0  
**Status:** POSTED — Publicly Accessible

### Significance

SSRN is a preprint repository for social science, law, economics, and public policy research⁹, owned by Elsevier and registered by ORCID. Listing supports the audit appearing in academic search results and being found by researchers, parliamentary staff, legal practitioners, and journalists using academic search tools. The audit sits within the policy and governance research domain rather than medical preprint classification. Both SSRN and Mendeley Data are Elsevier platforms, providing discoverability within the same academic ecosystem and a direct preprint-to-dataset link.

### Access
**Direct Link:** https://ssrn.com/abstract=6333058  
**DOI:** https://doi.org/10.2139/ssrn.6333058   
**Companion Dataset (Mendeley Data):** https://data.mendeley.com/datasets/y5wmt6f8j9

---

## SocArXiv – OSF Preprints (Social Sciences)

**First submitted:** 16 March 2026              
**First accepted:** 17 March 2026              
**Version 7 submitted:** 17 December 2026  
**Version 7 accepted:** 17 December 2026  
**Preprint DOI (all versions):** 10.31235/osf.io/sb4gz  
**Version 7 DOI:** 10.31235/osf.io/sb4gz_v13  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan                   
**Author:** Paul Rekaris            
**Licence:** CC BY 4.0             
**Status:** ACCEPTED — Publicly Accessible and Searchable          
**Registered:** ORCID        

### Significance

SocArXiv is an open access preprint platform for the social sciences operated by the Center for Open Science, with the University of Maryland Libraries as its institutional home¹⁹. Volunteer moderators screen submissions for scholarly content before they appear. This is not peer review²⁰. Acceptance supports discoverability by social science researchers, policy analysts, and open science practitioners using OSF and ORCID. The audit was accepted following pre-moderation on 17 March 2026. Version 7, which carries the revised ratings, was accepted on 17 December 2026.

This version reflects the audit report as updated after release 1.9.7. It holds the main audit report PDF only and is not the hash-verified release file, which is the ZIP recorded in the Bitcoin and Arweave sections.

### Access

**All versions:** https://doi.org/10.31235/osf.io/sb4gz  
**Version 7:** https://doi.org/10.31235/osf.io/sb4gz_v13  
**Supplemental Materials:** https://osf.io/jvqyt            

---

## Mendeley Data – Elsevier Dataset Repository

**DOI:** 10.17632/y5wmt6f8j9 (all versions)  
**Original deposit date:** 12 March 2026  
**Title:** Documentation Gap Analysis: Independent Audit of TGA COVID-19 Vaccine Safety Monitoring Plan  
**Author:** Paul Rekaris  
**Licence:** CC BY 4.0  
**Status:** PUBLISHED – Publicly Accessible  
**Archived by:** Data Archiving and Networked Services (DANS)  

### Significance

Mendeley Data is Elsevier's dataset repository. It holds the companion dataset to the SSRN preprint, is DOI-supported, and is preserved long term by DANS¹⁰.

### Access

**Direct Link:** https://data.mendeley.com/datasets/y5wmt6f8j9  
**Companion preprint (SSRN):** 10.2139/ssrn.6333058  

---

## NIH National Library of Medicine – Dataset Catalog

**Catalogue:** NIH National Library of Medicine Dataset Catalog  
**Listed records:** Zenodo, Mendeley Data and Harvard Dataverse records of the audit, listed by version  
**Observed:** 15 November 2026

### Significance

The catalogue holds metadata only and links to the host repository²¹. The listing makes the audit's datasets discoverable to biomedical researchers beyond the host repositories.

### Access

**Search results:** https://datasetcatalog.nlm.nih.gov/searchResults?filters=&sort=rel&query=Paul+Rekaris&page=1&size=10  
**Harvard Dataverse record:** https://datasetcatalog.nlm.nih.gov/dataset?q=0003018440

---

## Bitcoin Timestamp (OpenTimestamps)

### Version 1.9.7 (current)
**Date:** 3 December 2026 AEDT  
**Bitcoin Block:** 978564  
**Block Hash:** [00000000000000000000482f278dc3a237af2b2f50deb6705038626d1e79ce16](https://mempool.space/block/00000000000000000000482f278dc3a237af2b2f50deb6705038626d1e79ce16)  
**SHA-256:** `284a2bb9dd241a17f29540568b9281b022862d71bdbfe2b1cd6eac9d5a33172b`  
**Status:** VERIFIED — Bitcoin Attestation Confirmed  
**Proof File:** [TGA-COVID19-Vaccine-Safety-Monitoring-Audit-1.9.7.zip.ots](TGA-COVID19-Vaccine-Safety-Monitoring-Audit-1.9.7.zip.ots)  
**Verification Screenshot:** [View](bitcoin-timestamp-verification-2026-12-05.png) (verified 5 December 2026)

### Version 1.9.2 (previous)
**Date:** 29 March 2026 AEDT  
**Time:** 3:29 PM AEDT  
**Bitcoin Block:** 942725  
**Block Hash:** [00000000000000000001835be8e30d6d83c3b4296f06ee5d8fcdc9d0aafd3e4a](https://mempool.space/block/00000000000000000001835be8e30d6d83c3b4296f06ee5d8fcdc9d0aafd3e4a)  
**SHA-256:** `eb0cbfc1b582f861b7c103120a491640ee3c1c4f1ac3606c80d0751564610347`  
**Status:** VERIFIED — Bitcoin Attestation Confirmed  
**Proof File:** [TGA-COVID19-Vaccine-Safety-Monitoring-Audit-v1.9.2.zip.ots](TGA-COVID19-Vaccine-Safety-Monitoring-Audit%20v1.9.2.zip.ots)  
**Verification Screenshot:** [View](bitcoin-timestamp-verification-2026-03-29.png)

### Significance
Bitcoin blockchain timestamps provide cryptographic proof that this audit existed in its verified form by a specific point in time. Unlike institutional archives, a timestamp cannot practically be altered after the fact without detection, because that would require rewriting the Bitcoin blockchain⁵⁻⁷, which makes it suitable for proving that a release existed in a given form on a given date. In a test of OpenTimestamps on 4,702 files, every deliberately altered file and timestamp was detected, with no false results. The same study found that Bitcoin attestation took about 45 minutes on average and up to about 7 hours²², so a timestamp shows that a file existed by a given time, not at the moment it was submitted.

### Verification 
**Version 1.9.7**
1. Download the [.ots proof file](TGA-COVID19-Vaccine-Safety-Monitoring-Audit-1.9.7.zip.ots) above
2. Download the matching ZIP from Arweave:  
   https://turbo-gateway.com/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc   
3. Go to https://opentimestamps.org   
4. First drop the `.ots` file, then drop the ZIP file   
5. The tool will confirm: "Bitcoin block 978564 attests existence as of 2026-12-03 AEDT"   

**Version 1.9.2**
1. Download the [.ots proof file](TGA-COVID19-Vaccine-Safety-Monitoring-Audit%20v1.9.2.zip.ots) above
2. Download the matching ZIP from Arweave:  
   https://turbo-gateway.com/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps   
3. Go to https://opentimestamps.org   
4. First drop the `.ots` file, then drop the ZIP file   
5. The tool will confirm: "Bitcoin block 942725 attests existence as of 2026-03-29 AEDT"   

---
## Arweave Permanent Storage   
### Deposited Version: v1.9.7 (current)   
**Upload / Confirmation Date:** 3 December 2026, 2:20:59 PM AEDT   
**Transaction ID:** `0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc`   
**File:** TGA-COVID19-Vaccine-Safety-Monitoring-Audit-1.9.7.zip   
**Size:** 66.15 MiB (69.4 MB)   
**Status:** CONFIRMED — publicly retrievable   

Retrieve via [turbo-gateway](https://turbo-gateway.com/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc) or [arweave.net](https://arweave.net/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc). 

Verify on-chain: [ViewBlock](https://viewblock.io/arweave/tx/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc)

Transaction independently verified via ViewBlock explorer ([screenshot](arweave-transaction-verification-2026-12-06.png)) on 6 December 2026 (block 2,054,733; 1,908 confirmations as at that date). The file retrieved from Arweave on 5 December 2026 had the same SHA-256 as the release ZIP.

### Deposited Version: v1.9.2 (previous)   
**Upload / Confirmation Date:** 27 March 2026, 9:55 AM AEDT   
**Transaction ID:** `TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps`   
**File:** TGA-COVID19-Vaccine-Safety-Monitoring-Audit-v1.9.2.zip   
**Size:** 64.44 MB   
**Status:** CONFIRMED — publicly retrievable   

Retrieve via [turbo-gateway](https://turbo-gateway.com/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps) or [arweave.net](https://arweave.net/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps). 

Verify on-chain: [ViewBlock](https://viewblock.io/arweave/tx/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps)

Transaction independently verified via ViewBlock explorer ([screenshot](arweave-transaction-verification-2026-03-29.png)) on 29 March 2026 (block 1,884,750; 1,468 confirmations as at that date).

### Significance   
Arweave provides decentralised storage, designed for long-term retention¹⁴, of the complete audit archive. Any altered copy of the archived file would no longer match the recorded transaction. Transactions are verified on the Arweave blockchain and stored across the distributed network. Arweave's verification documentation draws the same distinction between storage integrity (the data is held on the network) and delivery integrity (a gateway served the correct bytes) ([ar.io](https://docs.ar.io/learn/verification/)). The release ZIP is downloaded back and its SHA-256 compared with the original, so retrieval is verified, not assumed.

### Access   
**Current Version (v1.9.7)**      
**Direct Link:** https://turbo-gateway.com/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc  
**Status Verification:** https://viewblock.io/arweave/tx/0Z_o90rpkDl3pGeIOERfsBtg6v5YLPZ4cmbmhognPvc  

**Previous Version (v1.9.2)**      
**Direct Link:** https://turbo-gateway.com/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps  
**Status Verification:** https://viewblock.io/arweave/tx/TNVdy5y__FCWRvXA1pBTQQ-kEBJfG-SOdb7JEmnbeps  

---

## Internet Archive (Wayback Machine)

**Latest Snapshot:** 7 December 2026  
**Archive URL (repository):** https://web.archive.org/web/20261207011332/https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit  
**Archive URL (overview page):** https://web.archive.org/web/20261207011550/https://paulrekaris.github.io/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/

### Significance

Internet Archive preserves dated snapshots of this repository's public web presence, which can serve as evidence that content was publicly accessible at specific points in time. This complements blockchain verification by showing not just that files existed (Bitcoin/Arweave) but that they were publicly visible on the web.

### Access

**View All Snapshots:** https://web.archive.org/web/*/github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit*

### Verification

To view historical snapshots:
1. Visit the archive URL above
2. Select any dated snapshot to view repository as it appeared
3. Confirms content was publicly accessible on specific dates
4. Provides independent third-party evidence of temporal evolution

---

## Internet Archive – Direct Upload

Dates are as recorded by the Internet Archive and can differ by a day depending on the time zone used. Times marked UTC are in UTC, and AEDT equivalents are given where shown.

### Current Version (v1.9.7) — Full Repository
**Original Upload Date:** 2026-12-01 05:29 UTC  
**Updated:** File replaced with updated copies on 6, 13, 14 and 17 December 2026 (17 December at 00:04 UTC, 11:04 am AEDT), and most recently on 30 December 2026, 03:13 UTC (2:13 pm AEDT)  
**Identifier:** tga-covid-19-vaccine-safety-monitoring-audit-v-1.9.7  
**Archive ARK:** ark:/13960/s24cvzg11md  
**Licence:** CC BY 4.0  
**Status:** UPLOADED - Publicly Accessible  
**Note:** Preservation copy. The file was updated after the original upload and is not the hash-verified file. The verified 1.9.7 file is the ZIP recorded in the Bitcoin and Arweave sections.

**Direct Link:** https://archive.org/details/tga-covid-19-vaccine-safety-monitoring-audit-v-1.9.7

### Current Audit Report PDF
**Original Upload Date:** 2026-10-16 05:15 UTC  
**Updated:** 2026-12-05 (file replaced with an updated copy)  
**Identifier:** documentation-gap-analysis-audit-report_202610  
**Archive ARK:** ark:/13960/s2m5t6q9m91  
**Licence:** CC BY 4.0  
**Status:** UPLOADED - Publicly Accessible

**Direct Link:** https://archive.org/details/documentation-gap-analysis-audit-report_202610

### Previous Version (v1.9.5) — Full Repository     
**Upload Date:** 2026-09-07 01:50 UTC   
**Identifier:** tga-covid-19-vaccine-safety-monitoring-audit-v-1.9.5     
**File:** TGA-COVID19-Vaccine-Safety-Monitoring-Audit-v1.9.5.zip       
**Licence:** CC BY 4.0       
**Status:** UPLOADED - Publicly Accessible  

**Direct Link:** https://archive.org/details/tga-covid-19-vaccine-safety-monitoring-audit-v-1.9.5  

### Previous Version (v1.9.4) — Audit Report PDF    
**Upload Date:** 2026-08-19 02:36 UTC    
**Identifier:** documentation-gap-analysis-audit-report_20260819      
**File:** tga-covid19-vaccine-safety-monitoring-audit-report.pdf       
**Licence:** CC BY 4.0         
**Status:** UPLOADED - Publicly Accessible   

**Direct Link:** https://archive.org/details/documentation-gap-analysis-audit-report_20260819

---

## Software Heritage Archive

**Archived:** 7 December 2026, 01:10:56 UTC (12:10:56 AEDT)   
**Origin:** https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit      
**Visit status:** full   
**Snapshot:** swh:1:snp:4de19fddac18246e2be363ca30fc29757ed41e31     
**Revision:** swh:1:rev:aeeb66fa42345954dbc639d49fdcdd0d8ccd5aef    
**Previous capture:** 25 October 2026, revision 71f88b9 (snapshot swh:1:snp:bb10a2a8bc810e93d84a82bf73c254de61c249f2)   

### Significance

Software Heritage is a non-profit archive of public source code, launched by Inria in 2016¹², with a UNESCO partnership since 2017¹³. This is the second capture of the repository's contents and commit history⁴. It was made at the audit author's request through the "Save code now" service. Later commits are not included until a further visit.

A SWHID is an intrinsic identifier: it is derived from the content it identifies, so it needs no register⁴. This complements the DOIs, which are extrinsic identifiers that depend on a register. See [Saving Research Software: Supporting Open Science](https://www.softwareheritage.org/save-reference-research-software/).

### Access

[Software Heritage capture of 7 December 2026](https://archive.softwareheritage.org/swh:1:dir:82c15e3922f79a70249ea4a74eb1d9aae64c8f7b;origin=https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit;visit=swh:1:snp:4de19fddac18246e2be363ca30fc29757ed41e31;anchor=swh:1:rev:aeeb66fa42345954dbc639d49fdcdd0d8ccd5aef)

### Verification

The revision identifier is the git commit hash. Compare it with commit aeeb66f on GitHub to confirm the capture matches the repository at that point. This confirms that the content matches. The capture date comes from Software Heritage's visit record, and the Bitcoin timestamps cover the release files, not this capture⁴.

---

## Combined Verification

This audit is protected by multiple independent verification methods:

- **National Library of Australia:** Official Australian Government archive with legal deposit registration and selective historical web archiving (AWA)
- **Zenodo:** DOI-backed academic archive: 10.5281/zenodo.17731054
- **Harvard Dataverse:** Harvard University research data repository supporting long-term preservation, citation, and reproducibility: https://doi.org/10.7910/DVN/BDKZQJ  
- **SSRN:** Academic preprint repository; registered by ORCID: https://ssrn.com/abstract=6333058  
- **Mendeley Data:** Companion dataset repository; Elsevier ecosystem; long-term archiving by DANS: https://data.mendeley.com/datasets/y5wmt6f8j9  
- **SocArXiv – OSF Preprints (Social Sciences):** Social science preprint repository; registered by ORCID: https://doi.org/10.31235/osf.io/sb4gz (all versions); version 7: https://doi.org/10.31235/osf.io/sb4gz_v13  
- **NIH National Library of Medicine Dataset Catalog:** lists the Zenodo, Mendeley Data and Harvard Dataverse records of the audit (metadata only)
- **Bitcoin:** Cryptographic timestamp proving existence on 3 December 2026 (block 978564)
- **Arweave:** Decentralised storage of the release file, retrievable by anyone to check the timestamp
- **Internet Archive:** Web presence verification with dated snapshots, and preservation copies of the repository and audit report
- **Software Heritage:** holds a capture of the repository and its history at revision aeeb66f, taken 7 December 2026
- **GitHub:** Public version control with complete history

**Dataset Paper:** The companion dataset paper and evidence matrix are separately archived at Zenodo (10.5281/zenodo.20175557) and SSRN (10.2139/ssrn.6610438).  

**Method:** how to check that a cited file is the version cited, is unchanged and existed by a stated time is described separately in [Document Archival and Timestamp Verification](https://github.com/paulrekaris/document-archival-verification) (Zenodo DOI [10.5281/zenodo.25738430](https://doi.org/10.5281/zenodo.25738430)).  

Full deposit records are maintained in [permanent-archive-records](permanent-archive-records-2026-12-22.pdf).

### Preservation Standard

[![ISO 14721:2025](https://img.shields.io/badge/ISO-14721%3A2025-CC0000?labelColor=CC0000&style=flat-square)](https://www.iso.org/standard/87471.html)

The multi-layer archival architecture aligns with ISO 14721:2025²³ (Open Archival Information System, OAIS) reference model, the international standard for long-term digital preservation. OAIS defines the framework for ingest, archival storage, data management, access, and preservation planning. The independent preservation layers documented above draw on the same ideas: several copies, access for the intended readers, and long-term availability independent of any single platform.

https://www.iso.org/standard/87471.html

The release procedure, a single hashed release file, a timestamp proof, an independently stored copy checked against the hash and published verification steps, is consistent with the preservation and chain-of-custody principles of the [Berkeley Protocol on Digital Open Source Investigations](https://digitallibrary.un.org/record/3973652?ln=en) (UN Office of the High Commissioner for Human Rights and UC Berkeley Human Rights Center, 2022) and with the store and verify stages of the [Starling Framework](https://starling.stanford.edu/starling-framework/) (Stanford University and USC Shoah Foundation).

Two Starling Lab case studies apply the same framework: [Beyond the Blackout](https://starling.stanford.edu/case-studies/beyond-the-blackout-documenting-atrocities-in-tigrays-forgotten-war/) (Tigray), which publishes a SHA-256 manifest with a PGP signature and an OpenTimestamps proof anchored to Bitcoin, and states that its cryptographic chain of custody begins at ingestion; and [Battling Link Rot](https://starling.stanford.edu/case-studies/battling-link-rot/), which preserves an independent journalist's websites using signed integrity records, blockchain registration and decentralised storage. The release procedure here is consistent with these practices, including the stated limit on what the chain of custody covers.

The repository supports long-term preservation and reproducibility consistent with the Australian Code for the Responsible Conduct of Research (2018). The evidence base draws together FOI materials, OAIC proceedings, parliamentary records, and related documentation accumulated over several years that would be difficult to reconstruct in equivalent form.

https://www.nhmrc.gov.au/about-us/publications/australian-code-responsible-conduct-research-2018

Together, the layers make it difficult to remove, alter or backdate the audit without detection.

## Update Policy

The archival records in this folder and the [Permanent Archive Records PDF](permanent-archive-records-2026-12-22.pdf) are snapshots. The project strives to refresh them at major releases, or sooner if a record is materially inaccurate. A change to any rating is treated as a major release. All records are updated as soon as practicable after the release, and the repository and version history show the current ratings in the meantime. Between refreshes, the repository and its version history are the current record. This is consistent with ISO 14721:2025 (OAIS), which treats archived content as fixed, identified versions. A blockchain timestamp covers one release only. The records document where the audit is preserved and do not guarantee future availability.

## References

1. ISO 15489-1:2016 - Information and documentation: Records management, Part 1: Concepts and principles. [International Organization for Standardization](https://www.iso.org/standard/62542.html).

2. Reich, V., & Rosenthal, D. S. H. (2001). LOCKSS: A permanent web publishing and access system. *D-Lib Magazine*, 7(6). <https://dlib.org/dlib/june01/reich/06reich.html>

3. Klein, M., Van de Sompel, H., Sanderson, R., Shankar, H., Balakireva, L., Zhou, K., & Tobin, R. (2014). Scholarly context not found: One in five articles suffers from reference rot. *PLoS ONE*, 9(12), e115253. <https://doi.org/10.1371/journal.pone.0115253>

4. Di Cosmo, R., & Zacchiroli, S. (2017). Software Heritage: Why and how to preserve software source code. *Proceedings of the 14th International Conference on Digital Preservation (iPRES 2017)*, Kyoto, Japan, pp. 1-10. <https://hal.science/hal-01590958>

5. Haber, S., & Stornetta, W. S. (1991). How to time-stamp a digital document. *Journal of Cryptology*, 3, 99-111. <https://doi.org/10.1007/BF00196791>

6. OpenTimestamps. (2024). OpenTimestamps: Scalable, trustless, distributed timestamping with Bitcoin. <https://opentimestamps.org>

7. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. <https://bitcoin.org/bitcoin.pdf>

8. Harvard Dataverse. (n.d.). General terms of use. <https://support.dataverse.harvard.edu/harvard-dataverse-general-terms-use>

9. Elsevier. (n.d.). SSRN. <https://www.elsevier.com/solutions/ssrn>

10. Mendeley Data. (n.d.). Archive process. <https://data.mendeley.com/archive-process>

11. Wilkinson, M. D., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018. <https://doi.org/10.1038/sdata.2016.18>

12. Inria. (2016). Software Heritage press release, 30 June 2016. <https://www.softwareheritage.org/wp-content/uploads/2016/06/PressReleasePressKit-2016-06-30.en_.pdf>

13. Inria. (2017). UNESCO-Inria partnership: Preservation and sharing of Software Heritage (agreement signed 3 April 2017). <https://project.inria.fr/siliconvalley/?p=3959>

14. Williams, S., Diordiiev, V., Berman, L., Raybould, I., & Uemlianin, I. (n.d.). *Arweave: A protocol for economically sustainable information permanence* (Yellow Paper, draft 1). <https://arweave.org/yellow-paper.pdf>

15. ISO 19011:2018 - Guidelines for auditing management systems. [International Organization for Standardization](https://www.iso.org/standard/70017.html). The edition in force while the audit was conducted; see the [conformity assessment checklist](../analysis/ISO-19011-conformity-assessment-checklist.md).

16. National Library of Australia. (n.d.). Legal deposit. <https://www.library.gov.au/services/legal-deposit>

17. Zenodo. (n.d.). General policies. <https://about.zenodo.org/policies>

18. Harvard Dataverse. (2020, last modified January). Preservation policy. <https://support.dataverse.harvard.edu/harvard-dataverse-preservation-policy>

19. SocArXiv. (2021). University of Maryland Libraries becomes the institutional home of SocArXiv. <https://socopen.org/tag/umd/>

20. SocArXiv. (n.d.). Moderation policy. <https://socopen.org/moderation-policy/>

21. National Library of Medicine. (n.d.). NLM Dataset Catalog: About. <https://datasetcatalog.nlm.nih.gov/about.html>

22. Weilbach, W. T., & Motara, Y. M. (2019). Applying distributed ledger technology to digital evidence integrity. *SAIEE Africa Research Journal*, 110(2), 77-93. <https://www.scielo.org.za/j/arj/a/kbrtq3J7PNnBkmYwNzQQYNs/?lang=en>

23. ISO 14721:2025 - Space data system practices: Reference model for an open archival information system (OAIS). [International Organization for Standardization](https://www.iso.org/standard/87471.html).

[↑ Back to top](#table-of-contents)

**Last updated:** 30 December 2026
