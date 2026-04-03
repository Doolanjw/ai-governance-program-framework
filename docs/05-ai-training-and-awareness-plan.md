# AI Training and Awareness Plan — Meridian Health Analytics

**Owner:** Compliance Officer (program design) and HR (delivery and tracking)  
**Support:** Security Team, Data Science, AI Governance Committee  
**Effective Date:** April 2026  
**Review Cycle:** Annual, or upon significant regulatory change, new high-risk deployment, or material AI incident

---

## 1. Purpose

A governance program that employees do not understand is not a governance program. This plan defines what each stakeholder group at Meridian Health Analytics needs to know about AI governance, when they need to know it, and how compliance is tracked.

Training is a required governance control under Meridian's AI governance framework, not an optional supplement to it. Certain system access is contingent on training completion.

---

## 2. Governing Principle

Training content and depth are calibrated to role. A clinical staff member who uses the patient risk prediction system has different obligations than a software engineer who builds it. A board member overseeing the program has different accountability than a customer support representative using the chatbot. This plan differentiates accordingly.

---

## 3. Audience Segments and Training Requirements

---

### Segment 1: All Employees

**Who:** Every Meridian employee and contractor with access to any AI system or AI-generated output.

**Frequency:** Required at onboarding; annual refresher thereafter.

**Format:** Online self-paced module. Estimated completion time: 30 minutes. Policy acknowledgment form required upon completion.

**Learning Objectives:**

1. Understand what AI systems Meridian uses and which ones you may encounter in your role.
2. Know the key requirements of the AI Acceptable Use Policy — what you may do, what you may not do, and what data you may not input into AI tools.
3. Understand your obligation to report AI-related concerns or unexpected system behavior within 24 hours.
4. Know where to find governance resources and who to contact with questions (Compliance Officer).
5. Understand that AI outputs are recommendations — you remain responsible for decisions you make using them.

**Completion tracking:** Learning Management System (LMS). Required for continued system access. Non-completion escalated to manager after 30 days.

---

### Segment 2: High-Risk System Users (Clinical and HR Staff)

**Who:** Clinical staff who use the patient risk prediction system; HR and Talent Acquisition staff who use the candidate screening tool.

**Frequency:** Required before initial system access; annual refresher; refresher required within 30 days of any material system update.

**Format:** Instructor-led session (90 minutes) with scenario exercises. Completion of Segment 1 training is a prerequisite.

**Learning Objectives:**

1. Understand how the specific AI system you use works — what data it processes, what its output means, and what its documented limitations are.
2. Understand mandatory human-in-the-loop requirements: when you must review before acting and what it means to exercise independent judgment rather than defer to the system.
3. Understand the bias and discrimination risks specific to your system and your obligation to surface concerns.
4. Know the incident reporting process: what triggers a required report, how quickly it must be made, and who receives it.
5. For HR staff: understand adverse action notice obligations and the applicant appeal process.
6. For clinical staff: understand the conditions under which a flag should be dismissed versus escalated, and the documentation requirements for both.

**Completion tracking:** LMS with instructor confirmation. System access is suspended pending completion. Completion records retained for audit.

---

### Segment 3: Data Science and Engineering

**Who:** Employees who develop, train, test, configure, or maintain AI models or the infrastructure they run on.

**Frequency:** Annual; refresher required upon assignment to any new AI system project.

**Format:** Half-day workshop (instructor-led, 4 hours) with technical case studies. New hires complete within 30 days.

**Learning Objectives:**

1. Understand Meridian's AI risk tiering framework and how tier assignment affects your development and documentation obligations.
2. Know the bias testing requirements for Tier 3 systems — what tests are required, what constitutes acceptable performance across demographic subgroups, and how results are documented and retained.
3. Understand model drift: what it is, how to detect it, what monitoring is required by tier, and what triggers a retraining decision.
4. Know the model documentation requirements — what a Model Card must contain for a Meridian system and for a vendor system you are evaluating.
5. Understand data governance obligations: what data can be used for training, what de-identification and consent requirements apply to PHI, and how training dataset provenance must be documented.
6. Understand the security requirements specific to AI systems: model weight protection, inference endpoint security, and prompt injection mitigation.

**Completion tracking:** LMS with workshop attendance confirmation. Required before assignment as technical lead on any AI system.

---

### Segment 4: Compliance, Legal, and Risk

**Who:** Compliance Officer, General Counsel, and any staff with governance, audit, or regulatory reporting responsibilities for AI systems.

**Frequency:** Annual deep-dive; supplemental updates as major regulations change.

**Format:** Half-day workshop (4 hours) with regulatory case studies. External counsel participation recommended for EU AI Act update sessions.

**Learning Objectives:**

1. Understand the current EU AI Act requirements applicable to Meridian's systems — prohibited uses, high-risk obligations (Annex III), transparency requirements (Article 52), and implementation timeline.
2. Understand the HIPAA obligations that attach when AI systems process PHI — BAA requirements, minimum necessary standard, breach notification triggers specific to AI-related incidents.
3. Understand EEOC disparate impact analysis requirements for employment AI systems and the adverse action notice framework.
4. Know the NYC Local Law 144 bias audit requirements and how to manage the annual audit cycle and public posting obligations.
5. Understand how to conduct and document an AI Impact Assessment for Tier 3 systems.
6. Know the incident classification framework: what constitutes a reportable AI incident, to whom it must be reported (internal and regulatory), and within what timeframe.

**Completion tracking:** LMS. Completion required for Compliance Officer and General Counsel roles; strongly recommended for all Legal and Risk staff.

---

### Segment 5: Leadership and Board

**Who:** CEO, C-suite members of the AI Governance Committee, and Board of Directors.

**Frequency:** Annual briefing. Board receives a dedicated AI governance update as part of the annual board agenda.

**Format:** 60-minute executive briefing (C-suite); 45-minute board presentation with Q&A. Not self-paced — requires attendance confirmation.

**Learning Objectives:**

1. Understand Meridian's current AI system inventory and the risk tier profile of the portfolio.
2. Understand the governance program structure — what controls exist, who is accountable for them, and what the program's current gaps are.
3. Understand the board's role as final approval authority for Tier 4 restricted use cases — what that obligation requires in practice.
4. Receive an update on material AI-related incidents in the prior year and the governance responses taken.
5. Understand the regulatory landscape — major developments in EU AI Act implementation, U.S. AI legislation, and state-level requirements affecting Meridian.

**Completion tracking:** Attendance confirmed by AI Governance Committee Chair. Board training completion documented in board meeting minutes.

---

## 4. Refresher Triggers

In addition to scheduled annual training, the following events require an out-of-cycle refresher for affected segments:

| Trigger Event | Affected Segments | Timeline |
|---------------|------------------|----------|
| New Tier 3 or Tier 4 system deployment | Segments 2, 3, 4 (as applicable to the system) | Before go-live |
| Material AI-related incident | Segments 1, 2, 3, 4 (scope depends on incident type) | Within 30 days of incident closure |
| Major regulatory change (EU AI Act implementation milestone, new state law, EEOC guidance update) | Segments 4, 5 | Within 60 days of effective date |
| Material change to an existing AI system | Users of that system (Segment 2 as applicable) | Before updated system goes live |
| Merger, acquisition, or new vendor AI system integration | Segments 3, 4 | Within 60 days of integration |

---

## 5. Completion Standards and Enforcement

- All training modules require completion of a post-module knowledge check. Passing score: 80%.
- Employees who fail the knowledge check on first attempt are required to retake the module before completion is credited.
- Non-completion of required training results in: (1) 30-day notice to manager, (2) access suspension for the relevant system at 45 days if completion remains outstanding.
- Training completion records are retained for a minimum of three years and are available for regulatory audit on request.
- Annual training completion rates are reported to the AI Governance Committee and included in the annual board governance update.

---

## 6. Program Review

The Compliance Officer reviews this plan annually and updates it when:

- A new audience segment requires training not covered by existing content
- A regulatory change creates new training obligations
- Completion rates or knowledge check scores indicate the content is not achieving its objectives
- A material AI incident reveals a gap in employee understanding that training should address
