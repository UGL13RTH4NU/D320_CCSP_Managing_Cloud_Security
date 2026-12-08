# CCSP Authoritative Sources Cheat Sheet

**CBK** = *The Official (ISC)² CCSP CBK Reference*, 4th ed.  
**OSG** = *CCSP Official Study Guide*, 4th ed.

Page references use the supplied PDFs’ viewer numbers. Linked reference names open issuer resources.

- [ISO/IEC standards](#isoiec-standards)
- [NIST publications](#nist-publications)
- [United States](#united-states)
- [Other jurisdictions](#other-jurisdictions)
- [Contracts and assurance](#contracts-and-assurance)

## ISO/IEC standards

### Security, privacy, and management systems

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [ISO/IEC 27000](https://www.iso.org/standard/27000) | ISMS overview and vocabulary. The CBK’s “27000:2022” citation describes requirements found in ISO/IEC 27001. | CBK 241–242, 326 |
| [ISO/IEC 27001](https://www.iso.org/standard/27001) | Certifiable requirements for establishing, operating, and improving an information security management system (ISMS). | CBK 242, 318 · OSG 419, 422 |
| [ISO/IEC 27002](https://www.iso.org/standard/75652.html) | Implementation guidance for information security controls, including the controls referenced by 27001 Annex A. | CBK 241–242 · OSG 422 |
| [ISO/IEC 27017](https://www.iso.org/standard/27017) | Cloud-specific security controls and implementation guidance for providers and customers, built on 27002. | CBK 78, 242–243 · OSG 422, 496 |
| [ISO/IEC 27018](https://www.iso.org/standard/27018) | Privacy safeguards for public cloud providers acting as processors of personally identifiable information (PII). | CBK 78, 243 · OSG 505–507 |
| [ISO/IEC 27701](https://www.iso.org/standard/27701) | Requirements and guidance for a privacy information management system (PIMS). The 2025 edition supports standalone use. | CBK 243 · OSG 507–508 |
| [ISO/IEC 42001](https://www.iso.org/standard/42001) | Requirements for an AI management system (AIMS) covering governance and risks across the AI lifecycle. | OSG 153, 422, 575 |
| [ISO/IEC 20000-1](https://www.iso.org/standard/70636.html) | Requirements for an IT service management system (SMS), from service planning and delivery through improvement. | CBK 239 · OSG 422, 424 |
| [ISO 22301](https://www.iso.org/standard/75106.html) | Requirements for a business continuity management system (BCMS) that prepares for, responds to, and recovers from disruption. | CBK 242 |
| [ISO 31000](https://www.iso.org/iso-31000-risk-management.html) | Guidelines on risk principles, framework, and process for enterprise risk management. | CBK 331–332 · OSG 576–577 |
| [ISO 18788](https://www.iso.org/standard/63380.html) | Management system requirements for organizations conducting or contracting private security operations. | CBK 266 |

### Cloud architecture and assurance

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [ISO/IEC 22123-2 and -3](https://www.iso.org/committee/601355/x/catalogue/) | -2 covers cloud concepts and adds multi-tenancy as a sixth characteristic. -3 defines architecture, roles, and activities. | OSG 45, 68, 89 |
| [ISO/IEC 11889](https://www.iso.org/standard/66510.html) | Trusted Platform Module (TPM) library and architecture for hardware-backed trust, keys, and platform measurements. | CBK 209 |
| [ISO/IEC 15408](https://www.iso.org/standard/15408-1) | Common Criteria for evaluating an IT product against defined security requirements. The result applies to the stated Target of Evaluation (TOE). | CBK 334–335 · OSG 589 |
| [ISO/IEC 27036, Parts 1–4](https://www.iso.org/committee/45306/x/catalogue/) | Security in supplier relationships. Part 1 covers concepts, Part 2 requirements, Part 3 the ICT supply chain, and Part 4 cloud services. | CBK 341–342 · OSG 583, 593 |

### Incident management, evidence, and discovery

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [ISO/IEC 27035](https://www.iso.org/standard/78973.html) | Incident management series for preparing, detecting, assessing, responding, and learning from incidents. | CBK 245, 279 |
| [ISO/IEC 27037](https://www.iso.org/standard/44381.html) | Identify, collect, acquire, and preserve potential digital evidence. | CBK 293 · OSG 510 |
| [ISO/IEC 27041](https://www.iso.org/standard/44405.html) | Check that incident investigation methods suit their purpose and are adequate for use. | CBK 293 · OSG 510 |
| [ISO/IEC 27042](https://www.iso.org/standard/44406.html) | Analyze and interpret digital evidence using sound, traceable methods. | CBK 293 · OSG 510 |
| [ISO/IEC 27043](https://www.iso.org/standard/44407.html) | Principles and processes for conducting incident investigations from preparation through closure. | CBK 293 · OSG 510 |
| [ISO/IEC 27050, Parts 1–4](https://www.iso.org/standard/78647.html) | Electronic discovery. Part 1 covers concepts, Part 2 governance, Part 3 practice, and Part 4 technical readiness, published in 2021. | CBK 254–255, 292 · OSG 510, 513 |


## NIST publications

Special Publications provide guidance. FIPS set federal information processing standards.

### Special Publications (SP)

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [SP 500-292](https://www.nist.gov/publications/nist-cloud-computing-reference-architecture) | Cloud computing reference architecture for the consumer, provider, broker, auditor, and carrier. | CBK 40, 76 |
| [SP 500-299 (draft)](https://csrc.nist.gov/pubs/sp/500/299/ipd) | Proposed security reference architecture extending 500-292 with security components and actor responsibilities. NIST ceased work on the draft. | CBK 76 |
| [SP 800-37](https://csrc.nist.gov/pubs/sp/800/37/r2/final) | Risk Management Framework (RMF). Prepare, Categorize, Select, Implement, Assess, Authorize, and Monitor. | CBK 243, 332 · OSG 421, 577 |
| [SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | Catalog of security and privacy controls for information systems and organizations. The RMF uses it when selecting controls. | CBK 151, 243, 290 · OSG 421, 423 |
| [SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r3/final) | Incident response. CBK teaches Rev. 2’s four-phase lifecycle. Rev. 3 integrates incident response with the CSF 2.0 functions. | CBK 245–246, 279 |
| [SP 800-63](https://csrc.nist.gov/pubs/sp/800/63/4/final) | Digital identity guidelines covering identity proofing, authentication, and federation. NIST now publishes the 800-63-4 suite. | CBK 137 |
| [SP 800-88](https://csrc.nist.gov/pubs/sp/800/88/r2/final) | Media sanitization guidance for choosing clear, purge, or destroy. CBK points to Rev. 1. Rev. 2 supersedes it. | CBK 87, 119–120 |
| [SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) | Security log management for collection, retention, and analysis. | CBK 271–273 |
| [SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) | Protect PII confidentiality based on context and impact of disclosure. | CBK 294 |
| [SP 800-125A Rev. 1](https://csrc.nist.gov/pubs/sp/800/125/a/r1/final) | Security recommendations for server-based hypervisor platforms. | CBK 65 |
| [SP 800-145](https://csrc.nist.gov/pubs/sp/800/145/final) | Cloud definition. Five traits include on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service. Also defines three service and four deployment models. | CBK 28, 33, 43–44 · OSG 45–46 |
| [SP 800-146](https://csrc.nist.gov/pubs/sp/800/146/final) | Cloud computing synopsis and recommendations for evaluating deployment choices, benefits, risks, and open issues. | CBK 331–332 |
| [SP 800-161](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Cybersecurity supply chain risk management (C-SCRM). | CBK 342 |
| [SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) | Zero trust architecture. Grants access to resources based on explicit policy and verification, without implicit trust from network location. | CBK 64 |
| [SP 800-209](https://csrc.nist.gov/pubs/sp/800/209/final) | Storage infrastructure security, including protection, isolation, encryption, and recovery of storage services. | OSG 159 |
| [SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) | Secure Software Development Framework (SSDF). Integrates secure practices into development and supplier discussions. | CBK 170–171 |

### Federal Information Processing Standards (FIPS)

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [FIPS 140-2 and 140-3](https://csrc.nist.gov/projects/cryptographic-module-validation-program) | Security requirements for cryptographic modules. 140-2 is the legacy standard. 140-3 is its successor and the basis for new validations. | CBK 81–82, 94 · OSG 589–590 |
| [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) | Secure Hash Standard covering SHA-1 and SHA-2 algorithms. The CBK associates it with SHA-3. SHA-3 is specified by [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final). | CBK 97 |

### Other NIST references

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [Cybersecurity Framework](https://www.nist.gov/cyberframework) | CSF 2.0 organizes cybersecurity outcomes under Govern, Identify, Protect, Detect, Respond, and Recover. | CBK 243, 319–320 · OSG 421, 423 |
| [AI RMF (NIST AI 100-1)](https://doi.org/10.6028/NIST.AI.100-1) | Voluntary AI risk framework organized around Govern, Map, Measure, and Manage. | OSG 153, 575 |
| [NISTIR 8006](https://csrc.nist.gov/pubs/ir/8006/final) | Cloud forensic science challenges, including evidence access, provenance, multi-tenancy, and distributed data. | CBK 292 |

SP 800-61 Rev. 2 moves from preparation to detection and analysis, then containment, eradication and recovery, and finally post-incident activity.


## United States

### Federal laws, rules, and programs

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [HIPAA](https://www.hhs.gov/hipaa/for-professionals/index.html) | Health Insurance Portability and Accountability Act. The Privacy Rule covers protected health information (PHI). The Security Rule safeguards electronic PHI. | CBK 302 · OSG 468–473 |
| [HITECH Act](https://www.hhs.gov/hipaa/for-professionals/breach-notification/laws-regulations/final-rule-update/hitech/index.html) | Health Information Technology for Economic and Clinical Health Act. Strengthens HIPAA enforcement, extends direct duties to business associates, and adds breach notification. | CBK 328 · OSG 195, 473–474 |
| [GLBA](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act) | Gramm-Leach-Bliley Act. Protects customer financial information through the Privacy Rule, Safeguards Rule, and anti-pretexting provisions. | CBK 302 · OSG 474–476 |
| [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/rules-regulations/staff-guidance/compliance-disclosure-interpretations/division-corporation-finance-sarbanes-oxley-act-2002-frequently-asked-questions) | Financial reporting and internal controls for public issuers. Section 302 concerns officer certifications. Section 404 concerns internal control over financial reporting. | CBK 289, 328–329 · OSG 477 |
| [FERPA](https://studentprivacy.ed.gov/ferpa) | Family Educational Rights and Privacy Act. Protects education records, including rights of access and limits on disclosure. | CBK 289 · OSG 477–478 |
| [ECPA and SCA](https://www.justice.gov/archives/usam/criminal-resource-manual-1061-unlawful-access-stored-communications-18-usc-2701) | Electronic Communications Privacy Act and its Title II, the Stored Communications Act. SCA protects stored communications and sets rules for access and disclosure. | CBK 300, 302 |
| [CLOUD Act](https://www.justice.gov/criminal-oia/cloud-act-resources) | Clarifying Lawful Overseas Use of Data Act. Addresses lawful demands for data under a provider’s control, wherever stored, and enables bilateral access agreements. | CBK 259, 284, 300 |
| [FISMA](https://www.congress.gov/113/plaws/publ283/PLAW-113publ283.pdf) | Federal Information Security Modernization Act. Requires federal agencies to establish information security programs. | CBK 290 |
| [FedRAMP](https://www.fedramp.gov/docs/authority/scope/) | Federal Risk and Authorization Management Program. Standardizes security assessment, reuse of evidence, and continuous monitoring for in-scope federal cloud services. | CBK 290 · OSG 421, 589 |
| [ITAR](https://www.ecfr.gov/current/title-22/chapter-I/subchapter-M) | International Traffic in Arms Regulations. State Department export controls on defense articles, technical data, and defense services. | CBK 53 · OSG 147, 202 |
| [EAR](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C) | Export Administration Regulations. Commerce Department rules for exports, reexports, and transfers, including dual-use items. | OSG 147 |
| [FRCP and FRE](https://www.uscourts.gov/forms-rules/current-rules-practice-procedure) | Federal Rules of Civil Procedure govern federal civil discovery, including electronically stored information. Federal Rules of Evidence govern admissibility and authentication. | OSG 124–125, 621 |

### State laws and regulations

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [California CCPA](https://cppa.ca.gov/faq) | California Consumer Privacy Act, amended by the California Privacy Rights Act. Rights include access, deletion, correction, and opting out of sale or sharing. | CBK 300, 303 · OSG 106 |
| [New York SHIELD Act](https://ag.ny.gov/resources/organizations/data-breach-reporting/shield-act) | Stop Hacks and Improve Electronic Data Security Act. Requires reasonable safeguards and broadens breach notification for New York residents’ private information. | CBK 289, 303 |
| [New York 23 NYCRR 500](https://www.dfs.ny.gov/industry_guidance/cybersecurity) | NYDFS rule for covered financial entities’ cybersecurity programs, third-party risk management, and event reporting. | CBK 290–291 |
| [Washington UETA](https://app.leg.wa.gov/RCW/default.aspx?cite=1.80&full=true) | Uniform Electronic Transactions Act. Recognizes electronic records and signatures and permits agencies to decide whether to accept them. | OSG 551–552 |


## Other jurisdictions

### Australia

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [Privacy Act 1988 and APPs](https://www.oaic.gov.au/privacy/australian-privacy-principles/australian-privacy-principles-guidelines/chapter-8-app-8-cross-border-disclosure-of-personal-information) | Australian Privacy Principles govern personal information. APP 8 addresses overseas disclosure and accountability. | CBK 299 |

### Canada

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/) | Personal Information Protection and Electronic Documents Act. Federal privacy law for commercial handling of personal data. | CBK 289, 328 · OSG 491–492 |
| [British Columbia PIPA](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/00_03063_01) | Personal Information Protection Act. Governs private-sector handling of personal information within British Columbia. | CBK 289 |

### Council of Europe

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [ECHR, Article 8](https://www.echr.coe.int/documents/d/echr/convention_eng) | European Convention on Human Rights. Protects respect for private and family life, home, and correspondence, subject to specified limits. | CBK 298 |

### European Union and EEA

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | General Data Protection Regulation. Sets controller and processor duties, data subject rights, and international transfer rules. | CBK 287–288 · OSG 482–487 |
| [Data Protection Directive](https://eur-lex.europa.eu/eli/dir/1995/46/oj) | Directive 95/46/EC, the EU privacy framework that GDPR replaced in 2018. | CBK 287 |
| [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | Regulation (EU) 2024/1689. Prohibits certain AI uses and regulates high-risk systems and general-purpose AI. | OSG 153, 509, 575 |
| [GDPR adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/rules-international-data-transfers_en) | European Commission decisions that allow transfers to eligible destinations, sectors, or recipients. | OSG 485, 487 |
| [SCCs](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en) | Standard Contractual Clauses. Commission-approved contract terms that can safeguard qualifying international transfers. | OSG 488–490 |
| [BCRs](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/binding-corporate-rules-bcr_en) | Binding Corporate Rules. Approved privacy rules that safeguard transfers within a multinational corporate group. | OSG 488–490 |
| [EU-U.S. Data Privacy Framework](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/eu-us-data-transfers_en) | The 2023 EU adequacy decision covers transfers to participating U.S. organizations. Safe Harbor and Privacy Shield were invalidated in Schrems I and II, respectively. | CBK 300–301\* · OSG 487–490 |
| [ENISA Cloud Computing Risk Assessment](https://www.enisa.europa.eu/publications/cloud-computing-risk-assessment) | EU Agency for Cybersecurity guidance on cloud security benefits, risks, and mitigations. | CBK 331–332 · OSG 578 |
| [EUCS](https://www.enisa.europa.eu/working-with-us/ad-hoc-working-groups-calls/ad-hoc-working-group-on-cloud-services) | Candidate European cybersecurity certification scheme for cloud services. | CBK 335 |

### Germany

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [BDSG](https://www.gesetze-im-internet.de/bdsg_2018/) | Bundesdatenschutzgesetz (Federal Data Protection Act). Supplements GDPR with German rules, including provisions for employment data. | CBK 289 |

### India

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [DPDP Act and Rules](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa) | Digital Personal Data Protection Act 2023. Sets duties for data fiduciaries and rights for data principals. The 2025 Rules implement it in phases. | OSG 491–492 |

### Cross-border frameworks

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [APEC Privacy Framework](https://www.apec.org/Publications/2017/08/APEC-Privacy-Framework-%282015%29) | Asia-Pacific principles for protecting personal information while enabling cross-border information flows. | CBK 286, 290 |
| [OECD Privacy Guidelines](https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0188) | Principles for personal data handling and transborder flows, including purpose limitation, safeguards, and accountability. | CBK 284–286 |
| [Wassenaar Arrangement](https://www.wassenaar.org/about-us/) | Coordinates export controls on arms and dual-use technology through national implementation. | OSG 147 |

\* CBK 300–301 describes the earlier Privacy Shield framework. OSG 487–490 covers its invalidation and the later Data Privacy Framework.


## Contracts and assurance

### Payment data and independent assurance

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| [PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) | Payment Card Industry Data Security Standard. Payment industry requirements for cardholder data and systems that can affect its security, enforced through payment brand and acquiring relationships. | CBK 78–79, 290 · OSG 493–494 |
| [SOC 1 (AICPA)](https://www.aicpa-cima.com/cpe-learning/publication/reporting-on-an-examination-of-controls-at-a-service-organization-relevant-to-user-entities-internal-control-over-financial-reporting-soc-1-guide) | Examines service organization controls relevant to customers’ internal control over financial reporting. Common evidence in a SOX audit. | CBK 311–312 · OSG 522–523 |
| [SOC 2 (AICPA)](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2) | Detailed assurance against applicable Trust Services Criteria for security, availability, processing integrity, confidentiality, and privacy. | CBK 311–312 · OSG 522–523 |
| [SOC 3 (AICPA)](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-3) | General-use report on applicable Trust Services Criteria, with less detail than a SOC 2 report. | CBK 311–313 · OSG 523 |
| [SOC Type 1 and Type 2](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) | Type 1 assesses control design at a specified date. Type 2 also tests operating effectiveness over a stated period. | CBK 312 · OSG 523 |
| [SSAE 18 (AICPA)](https://www.aicpa-cima.com/resources/download/aicpa-ssaes-currently-effective) | U.S. attestation standards underlying SOC engagements. SSAE 18 superseded SSAE 16, the earlier SOC 1 standard. | CBK 313 · OSG 523, 534 |
| [ISAE 3402 (IAASB)](https://www.iaasb.org/publications/staff-overview-international-standard-assurance-engagements-isae-3402-assurance-reports-controls) | International assurance on service controls relevant to user entities’ financial reporting. It aligns in scope with SOC 1. | CBK 313† · OSG 523 |
| [CSA STAR and CCM](https://cloudsecurityalliance.org/star/about-star) | STAR publishes cloud assurance assessments. Level 1 uses self-assessment. Level 2 uses third-party assessment. CCM is the underlying cloud control matrix. | CBK 313–314, 334 · OSG 274, 276 |
| [HITRUST CSF](https://hitrustalliance.net/hitrust-csf) | Industry framework mapping security and privacy requirements into controls, with assessment and certification options. | OSG 274, 276 |

### Cloud agreements and contractual controls

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| MSA, SOW, and SLA | The master service agreement sets overarching terms. A statement of work defines scope and deliverables. A service-level agreement sets measurable commitments and remedies. | CBK 335–337 · OSG 540, 587–588 |
| [BAA and processor terms](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html) | A HIPAA business associate agreement assigns PHI safeguards and reporting. GDPR Article 28 processor terms cover instructions, safeguards, and subprocessor obligations. | CBK 288, 295–296 · OSG 469–470, 484 |
| Audit, retention, and exit clauses | Define evidence access, audit rights, incident notice, legal holds, data return, and verified deletion after termination. | CBK 255, 336–340 · OSG 540, 584–588 |
| [CSA legal and eDiscovery guidance](https://cloudsecurityalliance.org/artifacts/csa-security-guidance-domain-3-legal-issues-contracts-and-electronic-discovery) | Addresses cloud contracts, privacy and data location, due diligence, and discovery challenges such as possession, custody, and control. | CBK 254–255, 292 · OSG 513, 525 |

### Related frameworks

| Reference | What it covers | Book PDF pages |
| --- | --- | --- |
| GAPP | Generally Accepted Privacy Principles. Structures a privacy program from notice and choice through security and monitoring. | CBK 290 · OSG 497–505 |
| [EDRM](https://edrm.net/edrm-model/) | Electronic Discovery Reference Model. Maps discovery stages from information governance through presentation. | OSG 514–515 |
| [COBIT and COSO](https://www.isaca.org/resources/white-papers/relating-the-coso-internal-control-integrated-framework-and-cobit) | COBIT governs and manages enterprise IT. COSO’s Internal Control framework supports operations, reporting, and compliance objectives. | OSG 422–424 |
| [CIS Controls and SCF](https://www.cisecurity.org/controls/cis-controls-list) | CIS prioritizes practical cybersecurity safeguards. The Secure Controls Framework maps security and privacy controls to multiple compliance regimes. | CBK 307, 319 · OSG 423 |

† CBK 313 compares ISAE 3402 to SOC 2. IAASB describes the engagement as covering controls relevant to user entities’ financial reporting, the scope associated with SOC 1.
