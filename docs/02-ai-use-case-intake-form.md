# AI Use Case Intake Form — Meridian Health Analytics

This form must be completed before any AI system is developed, procured, or deployed at Meridian Health Analytics. It initiates the governance process, documents the basis for risk tier assignment, and establishes the approval record. A submitted form is not approval — it is the first step toward approval.

The completed form is retained in the AI system inventory and reviewed at least annually for active deployments.

---

## BLANK TEMPLATE

---

### 1. Basic Information

- **Use Case Name:**
- **Business Owner (name and title):**
- **Department:**
- **Date Submitted:**
- **Point of Contact:**

---

### 2. Business Purpose

- **Problem this AI system is solving:**
- **Expected business value** (efficiency, cost reduction, safety, quality improvement, etc.):
- **Why AI instead of a traditional solution:**

---

### 3. System Description

- **What does the system do?**
- **Type of AI** (predictive model, generative AI, NLP, computer vision, other):
- **Internally developed or third-party?**
- **If third-party — vendor name and product:**

---

### 4. Data Inputs

- **What data does the system process?**
- **Does the system use:**
  - Personal data (names, contact info, identifiers)? Yes / No
  - Sensitive data (PHI, biometric, financial, demographic)? Yes / No — if yes, specify type:
- **Data source** (internal systems, customer-provided, public, third-party feed):
- **Is the data used for training, inference, or both?**
- **Any third-party data or models involved?**

---

### 5. Impact on Individuals

- **Does this system affect decisions about individuals?** Yes / No
- **If yes — describe how the output influences decisions:**
- **Could this system impact:**
  - Employment decisions? Yes / No
  - Healthcare outcomes? Yes / No
  - Financial status? Yes / No
  - Access to services? Yes / No
- **Level of potential harm if the system produces an incorrect output:**
  - Low (inconvenience only, easily corrected)
  - Medium (material but reversible harm)
  - High (serious, potentially irreversible harm to rights, safety, or health)

---

### 6. Human Oversight

- **Is there human review before the system output drives action?** Yes / No
- **At what stage does human review occur?**
- **Can the human override or reject the system output?** Yes / No
- **Is there a documented process for individuals to contest AI-influenced decisions?** Yes / No / Not applicable

---

### 7. Risk Identification

Check all that apply and describe the specific concern:

- [ ] Bias / discrimination — describe:
- [ ] Privacy violation — describe:
- [ ] Security vulnerability — describe:
- [ ] Safety risk — describe:
- [ ] Reputational risk — describe:
- **Known technical limitations:**
- **Known data quality concerns:**

---

### 8. Transparency and Explainability

- **Can the system's outputs be explained to affected individuals?** Yes / Partially / No
- **Will individuals be informed that AI is being used?** Yes / No — if yes, how:
- **Is documentation available?** (Model Card, System Card, vendor documentation): Yes / No — describe:

---

### 9. Regulatory and Compliance Considerations

- **HIPAA** — does this system process PHI? Yes / No
- **Employment law (EEOC, Title VII)** — does this system affect employment decisions? Yes / No
- **EU AI Act** — does this system process data of EU residents or fall under Annex III? Yes / No / Unknown
- **NYC Local Law 144** — is this an automated employment decision tool used for NYC positions? Yes / No / Unknown
- **Consumer protection laws** — does this system interact with customers in a regulated context? Yes / No
- **Other applicable obligations:**

---

### 10. Initial Risk Tier Assessment

Using the AI Risk Tiering Matrix:

- **Impact severity:** Low / Medium / High
- **Decision influence:** Informational / Assistive / Autonomous
- **Proposed risk tier:** Tier 1 / Tier 2 / Tier 3 / Tier 4
- **Basis for proposed tier:**

---

### 11. Approval and Governance

Per the AI Governance RACI:

- **Required reviewers** (check all that apply):
  - [ ] Legal / General Counsel
  - [ ] Compliance Officer
  - [ ] CISO / Security
  - [ ] Clinical Oversight (CMO) — required for clinical systems
  - [ ] HR Leadership (CHRO) — required for employment systems
  - [ ] AI Governance Committee — required for Tier 3
- **Final approval authority:**
- **Target deployment date:**

---

### 12. Additional Notes

---

### Signatures

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | | | |
| Compliance Officer | | | |
| Legal Review (Tier 3+) | | | |
| AI Governance Committee Chair (Tier 3+) | | | |

---
---

## COMPLETED EXAMPLES

The following three examples show this form completed for each of Meridian's current AI deployments. They illustrate how governance obligations scale across risk tiers.

---

## Example 1: Clinical Decision Support Tool
### Risk Tier: 3 — Significant

---

### 1. Basic Information

- **Use Case Name:** Patient Risk Prediction — Sepsis and Readmission
- **Business Owner:** Dr. Sarah Okonkwo, Chief Medical Officer
- **Department:** Clinical Analytics
- **Date Submitted:** April 7, 2026
- **Point of Contact:** Director of Data Science

---

### 2. Business Purpose

- **Problem:** Hospital partners need earlier identification of high-risk patients to reduce adverse events and prevent avoidable readmissions. Current manual review processes cannot scale to EHR data volume.
- **Expected business value:** Improved patient outcomes, reduced 30-day readmission rates, increased operational efficiency for clinical staff.
- **Why AI:** The volume and complexity of patient data — across vitals, lab results, medication records, and patient history — exceeds what manual review can process in clinical timeframes. Pattern detection across large datasets requires machine learning.

---

### 3. System Description

- **What it does:** Analyzes incoming EHR data to generate a risk score for each patient, flagging those at elevated risk of sepsis onset or 30-day readmission for clinical review.
- **AI type:** Supervised predictive machine learning model (gradient boosted classifier)
- **Build or buy:** Hybrid — model developed internally by Meridian's data science team, deployed on third-party cloud infrastructure (AWS)
- **Vendor:** Amazon Web Services (infrastructure only; model is Meridian-owned)

---

### 4. Data Inputs

- **Data processed:** Electronic Health Records including vitals, lab results, medication history, diagnosis codes, length of stay data
- **Personal data:** Yes — patient identifiers linked to clinical records
- **Sensitive data:** Yes — Protected Health Information (PHI) under HIPAA
- **Data source:** Customer hospital systems (data provided under business associate agreements)
- **Training vs. inference:** Both — model trained on historical de-identified patient data; runs inference on live patient data
- **Third-party data:** No third-party training datasets; AWS infrastructure only

---

### 5. Impact on Individuals

- **Affects decisions about individuals:** Yes — risk scores influence clinical prioritization and care escalation decisions
- **How:** Clinicians use flags to determine which patients receive expedited assessment. A false negative (missed high-risk patient) could delay care; a false positive creates alert fatigue.
- **Employment impact:** No
- **Healthcare outcome impact:** Yes — directly
- **Financial impact:** Indirectly (treatment decisions affect billing and length of stay)
- **Access to services:** Yes — patients flagged as lower risk may receive less proactive outreach
- **Harm if incorrect:** High — a missed sepsis flag can result in patient death or permanent harm

---

### 6. Human Oversight

- **Human review before action:** Yes — mandatory. Clinicians review all flagged patients; the system output is advisory only.
- **Stage of review:** Clinician review occurs before any care escalation decision is made based on a flag
- **Can humans override:** Yes — clinicians may dismiss flags or escalate patients not flagged by the system
- **Contestation process:** Patients do not directly interact with or receive outputs from this system; clinical judgment governs all care decisions

---

### 7. Risk Identification

- [x] **Bias / discrimination** — Model may underperform on underrepresented patient demographics (race, age, sex) due to training data imbalances. Subgroup performance testing required.
- [x] **Privacy violation** — PHI is processed continuously; unauthorized access or breach would trigger HIPAA notification obligations.
- [x] **Security vulnerability** — Cloud infrastructure must be secured against unauthorized access; model weights and patient data must be isolated.
- [x] **Safety risk** — False negatives (missed high-risk patients) represent a direct patient safety risk. This is the primary risk this governance program is designed to manage.
- [x] **Reputational risk** — A publicized failure resulting in patient harm would damage Meridian's relationships with hospital partners.
- **Known limitations:** Model performance degrades when input data is incomplete or when patient population characteristics differ significantly from training data. Model is not validated for pediatric populations.
- **Data quality concerns:** EHR data quality varies by hospital system; incomplete records generate unreliable scores.

---

### 8. Transparency and Explainability

- **Explainable:** Partially — feature importance scores are available and surfaced to clinicians. Full causal explanation of individual predictions is not currently supported.
- **Individuals informed of AI use:** Yes — disclosed in clinical system documentation and staff training; hospital partners informed under BAA
- **Documentation:** Yes — internal model documentation, validation reports, and performance benchmarks maintained by Data Science team

---

### 9. Regulatory and Compliance Considerations

- **HIPAA:** Yes — PHI processing under BAA with hospital partners; minimum necessary standard applies; breach notification obligations in place
- **Employment law:** Not applicable
- **EU AI Act:** Likely high-risk classification under Annex III (medical device / safety-critical system) for any hospital partner with EU operations; assessment pending
- **NYC Local Law 144:** Not applicable
- **Consumer protection:** Not directly applicable
- **Other:** FDA software-as-a-medical-device (SaMD) classification under consideration pending regulatory counsel review

---

### 10. Initial Risk Tier Assessment

- **Impact severity:** High
- **Decision influence:** Assistive
- **Proposed risk tier:** Tier 3 — Significant
- **Basis:** High-severity health outcomes with assistive (not autonomous) decision influence. Maps to EU AI Act high-risk (Annex III). HIPAA obligations attach. Human-in-the-loop present but AI output materially shapes care prioritization decisions.

---

### 11. Approval and Governance

- [x] Legal / General Counsel
- [x] Compliance Officer
- [x] CISO / Security
- [x] Clinical Oversight (CMO) — Dr. Okonkwo (also Business Owner; CMO sign-off documented separately)
- [x] AI Governance Committee — required for Tier 3
- **Final approval authority:** AI Governance Committee
- **Target deployment date:** Q3 2026 (pending completion of bias audit and impact assessment)

---

### 12. Additional Notes

Ongoing monitoring required for model drift (quarterly), subgroup bias (annual independent audit), and clinical performance (recall metrics tracked continuously). Incident response plan specific to this system must be completed before deployment approval is granted.

---

### Signatures

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | Dr. Sarah Okonkwo, CMO | April 7, 2026 | |
| Compliance Officer | [Name] | | |
| Legal Review | [Name], General Counsel | | |
| AI Governance Committee Chair | [Name] | | |

---
---

## Example 2: HR Candidate Screening Tool
### Risk Tier: 3 — Significant

---

### 1. Basic Information

- **Use Case Name:** Candidate Screening and Ranking Tool
- **Business Owner:** Marcus Webb, Chief Human Resources Officer
- **Department:** Human Resources — Talent Acquisition
- **Date Submitted:** April 7, 2026
- **Point of Contact:** HR Operations Manager

---

### 2. Business Purpose

- **Problem:** Meridian receives high volumes of job applications for technical and clinical roles. Manual screening creates delays and introduces inconsistency across reviewers.
- **Expected business value:** Faster hiring cycles, improved recruiter efficiency, standardized first-pass candidate evaluation.
- **Why AI:** Manual screening at current application volume is time-intensive and inconsistent. NLP-based ranking enables faster throughput while maintaining a documented evaluation basis.

---

### 3. System Description

- **What it does:** Parses resumes and application materials, scores candidates against job requirements, and returns a ranked list for recruiter review.
- **AI type:** Natural Language Processing (NLP) with predictive scoring
- **Build or buy:** Third-party vendor solution
- **Vendor:** [Vendor name — to be confirmed during procurement; Model Card and audit access required as contract conditions]

---

### 4. Data Inputs

- **Data processed:** Resumes, application forms, employment history, education records
- **Personal data:** Yes
- **Sensitive data:** Potentially — model may infer or be correlated with demographic attributes (race, sex, age) through proxy variables such as institution attended, graduation year, employment gaps, or geographic indicators
- **Data source:** Job applicants (directly submitted through application portal)
- **Training vs. inference:** Inference only on Meridian applicant data; vendor training dataset composition must be disclosed as a procurement condition
- **Third-party data:** Yes — vendor model trained on external datasets; vendor must disclose composition and bias testing results

---

### 5. Impact on Individuals

- **Affects decisions about individuals:** Yes — directly determines which candidates are reviewed by a human recruiter
- **How:** Candidates ranked below the threshold will not receive human review unless a recruiter actively retrieves them. This is a material employment decision.
- **Employment impact:** Yes — primary impact
- **Healthcare impact:** No
- **Financial impact:** Yes — indirectly through employment access
- **Access to services:** Yes — access to employment opportunity
- **Harm if incorrect:** High — qualified candidates screened out; potential disparate impact on protected classes creates EEOC liability

---

### 6. Human Oversight

- **Human review before action:** Yes — recruiters review ranked output before candidates are advanced or rejected
- **Stage of review:** Recruiter review of ranked list; final decision is human
- **Can humans override:** Yes
- **Contestation process:** Formal appeal process for applicants who receive automated rejection notifications must be established and disclosed in the application process before go-live. This is a deployment requirement, not optional.

---

### 7. Risk Identification

- [x] **Bias / discrimination** — Risk of disparate impact on protected classes under EEOC (Title VII, ADEA, ADA). Proxy variables in resume data can encode race, sex, age, and national origin.
- [x] **Proxy discrimination** — Use of ZIP code, institution attended, graduation year, or employment gap patterns as ranking inputs can function as proxies for protected characteristics even without explicit demographic data. This is the highest-priority risk in this use case.
- [x] **Privacy violation** — Collection and processing of personal applicant data; vendor data handling and retention practices must be contractually governed.
- [x] **Security vulnerability** — Applicant data breach through vendor system.
- [x] **Reputational risk** — High. Publicized hiring discrimination findings carry significant legal exposure and reputational harm.
- **Known limitations:** Any model trained on historical hiring data risks encoding past bias. Vendor must confirm model was not trained on Meridian's historical hiring outcomes without explicit bias testing.
- **Data quality concerns:** Resume content varies widely in format and completeness. Parsing quality affects ranking accuracy.

---

### 8. Transparency and Explainability

- **Explainable:** Limited — vendor-dependent. Explainability documentation (Model Card or equivalent) required as a contract condition before deployment.
- **Applicants informed of AI use:** Required — disclosure must appear in job postings and application portal before go-live. Adverse action notice obligations apply under applicable law.
- **Documentation:** Vendor Model Card required; internal intake documentation and bias audit results maintained by Compliance.

---

### 9. Regulatory and Compliance Considerations

- **HIPAA:** Not applicable
- **Employment law (EEOC):** Yes — disparate impact analysis required pre-deployment and annually; adverse action notice obligations apply
- **EU AI Act:** High-risk classification under Annex III (employment and workers management) for any roles where EU residents apply
- **NYC Local Law 144:** Applies if tool is used for any NYC-based position — annual independent bias audit required; results must be posted publicly
- **Consumer protection:** Possible indirect applicability in jurisdictions with AI disclosure requirements
- **Other:** Colorado AI Act and similar state laws may impose additional disclosure obligations; Legal to confirm applicable jurisdictions

---

### 10. Initial Risk Tier Assessment

- **Impact severity:** High
- **Decision influence:** Assistive
- **Proposed risk tier:** Tier 3 — Significant
- **Basis:** High-severity employment impact with assistive decision influence. EU AI Act high-risk (Annex III). EEOC obligations attach. NYC Local Law 144 applies. Proxy discrimination risk rated Critical in harm matrix.

---

### 11. Approval and Governance

- [x] Legal / General Counsel
- [x] Compliance Officer
- [x] CISO / Security
- [x] HR Leadership (CHRO) — Marcus Webb (also Business Owner; CHRO sign-off documented separately)
- [x] AI Governance Committee — required for Tier 3
- **Final approval authority:** AI Governance Committee
- **Target deployment date:** Pending completion of vendor bias audit and contractual Model Card delivery

---

### 12. Additional Notes

Deployment is contingent on: (1) vendor delivery of Model Card with bias testing results, (2) contractual audit access rights, (3) established applicant appeal process, (4) legal review of disclosure language, and (5) completion of pre-deployment independent bias audit. No go-live authorization will be issued until all five conditions are met.

---

### Signatures

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | Marcus Webb, CHRO | April 7, 2026 | |
| Compliance Officer | [Name] | | |
| Legal Review | [Name], General Counsel | | |
| AI Governance Committee Chair | [Name] | | |

---
---

## Example 3: Customer Support Chatbot
### Risk Tier: 1 — Minimal

---

### 1. Basic Information

- **Use Case Name:** Customer Support Chatbot
- **Business Owner:** Priya Nair, VP of Customer Experience
- **Department:** Customer Support
- **Date Submitted:** April 7, 2026
- **Point of Contact:** Support Operations Manager

---

### 2. Business Purpose

- **Problem:** High volume of repetitive customer inquiries creates response delays and increases support staffing costs.
- **Expected business value:** Reduced response times, lower operational costs, improved customer experience for routine inquiries.
- **Why AI:** Automation enables scalable, 24/7 handling of common inquiries without proportional headcount growth.

---

### 3. System Description

- **What it does:** Responds to common customer questions using Meridian's product knowledge base and a generative AI layer. Escalates unresolved or complex queries to human agents.
- **AI type:** Generative AI / Large Language Model (LLM) — third-party API
- **Build or buy:** Third-party platform with API integration
- **Vendor:** [Vendor name — to be confirmed; vendor AI use disclosure and data handling terms required]

---

### 4. Data Inputs

- **Data processed:** Customer-submitted inquiry text; Meridian product knowledge base content
- **Personal data:** Limited — customer names and account references may appear in conversation text
- **Sensitive data:** No — PHI and financial account data are prohibited from this channel by policy. Customers must be directed to secure authenticated channels for sensitive inquiries.
- **Data source:** Customer interactions (real-time)
- **Training vs. inference:** Inference only on Meridian deployment; base model training is vendor-managed
- **Third-party data:** Vendor base model training data; vendor must confirm no customer conversation data is used for model training without consent

---

### 5. Impact on Individuals

- **Affects binding decisions about individuals:** No — all outputs are informational; no consequential decisions are driven by chatbot outputs
- **Employment impact:** No
- **Healthcare impact:** No
- **Financial impact:** No
- **Access to services:** Minimal — incorrect information may cause inconvenience but not denial of service
- **Harm if incorrect:** Low — errors cause customer frustration; no safety-critical pathway exists

---

### 6. Human Oversight

- **Human review before action:** Not required for routine responses — outputs are non-binding and informational
- **Escalation path:** Complex, sensitive, or unresolved queries are automatically routed to human agents
- **Can humans override:** Yes — human agents can correct chatbot information at any time
- **Contestation process:** Not applicable — no consequential decisions are made

---

### 7. Risk Identification

- [ ] Bias / discrimination — Low; system does not make decisions about individuals
- [x] **Privacy violation** — Customers may inadvertently enter PHI or sensitive account information in free-text prompts. Policy must prohibit this and system must include a warning.
- [x] **Security vulnerability** — Prompt injection attacks; potential for adversarial inputs to extract knowledge base content or generate harmful outputs.
- [ ] Safety risk — None
- [x] **Reputational risk** — Moderate. Incorrect or inappropriate responses are visible to customers and could be screenshotted and shared publicly.
- **Known limitations:** LLM may hallucinate product information not in the knowledge base. Responses must be grounded to the knowledge base; freeform generation outside that scope must be restricted.
- **Data quality concerns:** Knowledge base must be kept current; stale information will generate inaccurate responses.

---

### 8. Transparency and Explainability

- **Explainable:** Limited — LLM outputs are not causally explainable; grounding to knowledge base provides traceability for factual responses
- **Users informed of AI use:** Yes — chatbot disclosure required at session start; system must identify itself as AI-powered
- **Documentation:** Vendor documentation maintained; internal usage policy and escalation procedures documented

---

### 9. Regulatory and Compliance Considerations

- **HIPAA:** Not applicable to chatbot channel — PHI use prohibited by policy; if PHI is inadvertently submitted, incident response procedures apply
- **Employment law:** Not applicable
- **EU AI Act:** Transparency obligation only — system must disclose it is AI-generated to users (Article 52); does not reach Annex III high-risk threshold
- **Consumer protection:** AI disclosure requirements apply in some jurisdictions; Legal to confirm applicable states
- **Other:** Vendor data processing terms must confirm customer conversation data is not used for model training without Meridian consent

---

### 10. Initial Risk Tier Assessment

- **Impact severity:** Low
- **Decision influence:** Informational
- **Proposed risk tier:** Tier 1 — Minimal
- **Basis:** Low-severity informational outputs with no binding decisions affecting individual rights, safety, or regulated outcomes. EU AI Act transparency obligation applies but Annex III high-risk threshold is not met.

---

### 11. Approval and Governance

- [x] CISO / Security — prompt injection and data leakage review required
- [x] Compliance Officer — disclosure language review required
- [ ] Legal — notification only; full legal review not required at Tier 1
- [ ] AI Governance Committee — not required at Tier 1
- **Final approval authority:** VP Customer Experience (Priya Nair) with Compliance sign-off
- **Target deployment date:** Q2 2026

---

### 12. Additional Notes

Deployment conditions: (1) AI disclosure language reviewed by Legal and present at session start, (2) Security review of prompt injection mitigations completed, (3) policy prohibiting PHI entry in chatbot channel communicated to customer support staff, (4) knowledge base grounding confirmed and tested, (5) escalation path to human agents tested and functional.

---

### Signatures

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | Priya Nair, VP Customer Experience | April 7, 2026 | |
| Compliance Officer | [Name] | | |
