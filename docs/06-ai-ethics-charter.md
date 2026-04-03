# AI Ethics Charter — Meridian Health Analytics

**Owner:** AI Governance Committee  
**Effective Date:** April 2026  
**Review Cycle:** Annual, or upon material regulatory or organizational change

---

## Purpose

This charter states the values and commitments that govern how Meridian Health Analytics designs, procures, deploys, and retires AI systems. It is a normative document — it establishes what Meridian is committed to, not what it has already achieved.

The principles here are aspirational in the sense that they set a standard Meridian holds itself to. They are not aspirational in the sense of being optional. Each principle generates specific obligations that the operational governance documents — the AI Acceptable Use Policy, the Risk Tiering Matrix, the RACI, the Use Case Intake Form — are designed to enforce.

Governance without values is compliance theater. Values without operational enforcement are public relations. This charter sits between them.

---

## Core Principles

### 1. Human Oversight

AI systems at Meridian support human judgment. They do not replace it in consequential decisions.

In practice: Every AI system that influences decisions about individuals — their health, employment, or access to services — requires a human review step that can override the system's output. The fact that an AI system produced a recommendation does not transfer accountability for the resulting decision from the responsible human to the system. Meridian will not deploy autonomous decision-making in high-risk domains.

---

### 2. Fairness and Non-Discrimination

AI systems must be designed and evaluated to avoid discriminatory outcomes, particularly in health and employment contexts.

In practice: Meridian requires bias testing before deployment for any Tier 3 system and annually thereafter. For employment AI systems, independent bias audits are a deployment condition, not an afterthought. A system that produces technically accurate outputs on aggregate but systematically disadvantages a protected class does not meet this standard. Fairness is not a feature to be added later — it is a design requirement.

---

### 3. Transparency

Individuals affected by AI-influenced decisions have a right to know that AI was used and, where technically feasible, how it reached its output.

In practice: Meridian requires AI disclosure wherever law mandates it and wherever affected individuals would reasonably expect to know. Chatbots identify themselves as AI-powered. Applicants are told AI is used in resume screening. Clinicians are told what data drives the risk scores they act on. Model Card documentation is a procurement requirement for Tier 3 vendor systems. Meridian will not deploy AI systems that are unexplainable by design in high-risk contexts.

---

### 4. Privacy

AI systems must protect personal data, and data collection must be limited to what is necessary for the approved purpose.

In practice: PHI is only processed by AI systems operating under Business Associate Agreements with appropriate safeguards. Data minimization applies to all AI systems — inputs are limited to what the approved use case requires. Meridian will not use AI systems to infer sensitive characteristics (race, health status, sexual orientation) from proxy data for purposes not disclosed to data subjects. Privacy obligations follow the data, not the system.

---

### 5. Safety

AI systems must be designed to prevent harm, and harm prevention takes precedence over operational convenience.

In practice: For clinical systems, a false negative (missed high-risk patient) is a patient safety failure. Meridian's governance program treats safety as the primary design constraint for clinical AI, not a secondary consideration. Human-in-the-loop requirements for Tier 3 systems exist because the cost of removing them — patient harm, wrongful employment decisions — is not acceptable. Convenience does not override safety.

---

### 6. Accountability

Every AI system at Meridian has a named human owner. Every governance obligation has a named accountable party. Diffused accountability is no accountability.

In practice: The AI Governance RACI assigns one Accountable party per governance activity. When an AI system causes harm, there is a person — not a committee, not a vendor, not a system — who is answerable for what happened and what Meridian does next. Accountability does not end at the boundary of what the AI system was designed to do. It extends to whether the system should have been deployed, and on what terms.

---

### 7. Data Stewardship

Data used to train or operate AI systems must be handled with the same care as the underlying data it represents.

In practice: Meridian does not use patient data to train AI systems without appropriate de-identification, consent, or legal authority. Applicant data is not shared with AI vendors without contractual data processing terms. Model training datasets must be documented, and their provenance must be available for audit. Using data to train a model is a form of data processing — it carries the same obligations as any other processing of that data.

---

### 8. Regulatory Compliance

Compliance with applicable law is a floor, not a ceiling.

In practice: Meridian's AI governance program is designed to meet the requirements of HIPAA, EEOC regulations, the EU AI Act (for applicable systems), and other applicable law. Where regulations are ambiguous or developing, Meridian applies the spirit of the obligation rather than seeking the narrowest interpretation. Compliance is not a substitute for ethical judgment, but non-compliance is not justified by ethical intent.

---

## Relationship to Operational Documents

This charter states what Meridian is committed to. The following documents define how those commitments are enforced:

- **AI Risk Tiering Matrix** — classifies systems by harm potential and assigns governance requirements
- **AI Use Case Intake Form** — triggers the governance process for every new AI deployment
- **AI Governance RACI** — assigns accountability for every governance activity
- **AI Acceptable Use Policy** — defines behavioral obligations for every employee who uses AI systems
- **AI Training and Awareness Plan** — ensures employees understand their obligations

A principle stated in this charter and not enforced by at least one of those operational documents is not a governance commitment — it is a statement of preference. Where gaps exist between this charter and the operational documents, the Compliance Officer is responsible for identifying and closing them.
