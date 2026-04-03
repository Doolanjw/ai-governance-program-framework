# AI Risk Tiering Matrix — Meridian Health Analytics

This matrix defines how AI systems at Meridian Health Analytics are classified by risk level. Risk tier determines required governance controls, approval authority, documentation requirements, and monitoring frequency. All AI systems must be classified before deployment.

The framework aligns with the EU AI Act risk classification structure (prohibited, high-risk, limited risk, minimal risk) and the NIST AI Risk Management Framework impact levels (MAP function). Tiers are operationalized for a mid-sized U.S. healthcare technology company with no dedicated AI governance team.

---

## Classification Dimensions

Every AI system is evaluated on two dimensions before a tier is assigned.

### Dimension 1: Impact Severity

How significant is the potential harm if the system produces an incorrect, biased, or manipulated output?

| Level | Definition |
|-------|------------|
| **Low** | No meaningful effect on individual rights, safety, health, or financial status. Errors cause inconvenience at most. |
| **Medium** | Noticeable effect on user experience or business outcomes. Errors may cause financial or reputational harm but are correctable. |
| **High** | Significant effect on health, safety, legal rights, or financial status. Errors may cause harm that is difficult or impossible to reverse. |

### Dimension 2: Decision Influence

To what extent does the AI system drive consequential decisions?

| Level | Definition |
|-------|------------|
| **Informational** | Outputs are non-binding and informational only. A human decides whether and how to act. |
| **Assistive** | Outputs directly inform a human decision. Human review is present but the AI output meaningfully shapes the outcome. |
| **Autonomous** | Outputs drive decisions with limited or no human review before action is taken. |

---

## Risk Tiering Matrix

|  | **Informational** | **Assistive** | **Autonomous** |
|--|-------------------|---------------|----------------|
| **Low Severity** | Tier 1 — Minimal | Tier 1 — Minimal | Tier 2 — Limited |
| **Medium Severity** | Tier 1 — Minimal | Tier 2 — Limited | Tier 3 — Significant |
| **High Severity** | Tier 2 — Limited | Tier 3 — Significant | Tier 4 — Restricted |

---

## Tier Definitions and Governance Requirements

### Tier 1 — Minimal Risk

*EU AI Act analog: Minimal risk / no specific obligation*

**Description:** The system produces non-binding outputs with low potential for individual harm. Errors are correctable and do not affect rights, safety, or regulated decisions.

**Examples:** Customer-facing informational chatbots, internal productivity tools, spam filters, content summarization tools.

**Required controls:**
- Registration in the AI system inventory
- Standard security review prior to deployment
- Basic accuracy testing
- Disclosure to users where legally required (e.g., AI chatbot identification)
- Annual review to confirm tier assignment remains valid

**Approval authority:** Product or department lead with Compliance notification.

---

### Tier 2 — Limited Risk

*EU AI Act analog: Limited risk / transparency obligations*

**Description:** The system may affect individual experience or business outcomes but does not drive consequential decisions in regulated domains. Errors are material but manageable.

**Examples:** Internal analytics dashboards, recommendation engines without binding outputs, internal AI productivity tools processing non-sensitive business data.

**Required controls:**
- All Tier 1 controls
- Transparency notice to affected users
- Bias screening for outputs that affect individuals
- Vendor documentation required if third-party
- Semi-annual monitoring review

**Approval authority:** Compliance Officer with Legal notification.

---

### Tier 3 — Significant Risk

*EU AI Act analog: High-risk (Annex III)*

**Description:** The system materially influences decisions affecting individual rights, health, employment, or financial status in a regulated context. Errors may cause harm that is difficult to reverse. Human review is present but the AI output meaningfully drives outcomes.

**Examples:** Clinical decision support tools, HR candidate screening systems, credit decisioning support, insurance underwriting support.

**Required controls:**
- All Tier 2 controls
- Formal AI Impact Assessment prior to deployment
- Independent bias audit prior to deployment and annually thereafter
- Mandatory human-in-the-loop: AI output may not drive action without documented human review
- Explainability documentation (Model Card or equivalent)
- Incident response plan specific to the system
- Legal review and sign-off
- Compliance Officer approval
- Quarterly performance and drift monitoring
- Data Processing Agreement (DPA) if third-party vendor processes personal data

**Approval authority:** AI Governance Committee.

---

### Tier 4 — Restricted

*EU AI Act analog: Prohibited or requires special authorization*

**Description:** The system poses severe risk of harm or involves techniques that are prohibited under applicable law or Meridian policy. No deployment without explicit executive and board-level authorization, or the use case is categorically prohibited.

**Prohibited uses (no authorization available):**
- Social scoring systems that evaluate individuals based on behavior or personal characteristics to determine access to services
- Real-time biometric surveillance of individuals in publicly accessible spaces
- AI systems that exploit psychological vulnerabilities or use subliminal techniques to manipulate behavior
- Any use case prohibited under EU AI Act Article 5 where EU data subjects are involved

**Restricted uses (executive and board authorization required):**
- Any system operating in Tier 3 domains without human-in-the-loop controls
- Any system combining multiple high-risk outputs to drive fully automated consequential decisions

**Required controls (restricted uses only):**
- All Tier 3 controls
- Written board resolution authorizing the specific use case
- CEO and General Counsel sign-off
- External legal review of regulatory exposure
- Continuous real-time monitoring
- Documented deactivation plan and triggers

**Approval authority:** Board of Directors.

---

## Application to Meridian Use Cases

| Use Case | Severity | Decision Influence | Risk Tier | EU AI Act Classification |
|----------|----------|-------------------|-----------|--------------------------|
| Clinical Decision Support (Patient Risk Prediction) | High | Assistive | Tier 3 — Significant | High-risk (Annex III, medical/safety) |
| HR Candidate Screening Tool | High | Assistive | Tier 3 — Significant | High-risk (Annex III, employment) |
| Customer Support Chatbot | Low | Informational | Tier 1 — Minimal | Minimal risk / transparency obligation only |

---

## Governance Implications Summary

| Requirement | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|-------------|--------|--------|--------|--------|
| System inventory registration | Required | Required | Required | Required |
| Security review | Required | Required | Required | Required |
| Bias screening | Not required | Required | Required (independent audit) | Required |
| Impact assessment | Not required | Not required | Required | Required |
| Human-in-the-loop | Not required | Recommended | Mandatory | Mandatory |
| Legal review | Not required | Not required | Required | Required |
| Monitoring frequency | Annual | Semi-annual | Quarterly | Continuous |
| Approval authority | Dept. lead | Compliance Officer | AI Governance Committee | Board of Directors |

---

## Key Principle

AI governance must be proportional to risk. A customer support chatbot and a clinical decision support tool are not governed the same way. This matrix ensures that governance effort tracks actual harm potential — not organizational preference or deployment convenience.
