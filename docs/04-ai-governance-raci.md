# AI Governance RACI — Meridian Health Analytics

This document defines roles and responsibilities for AI governance activities at Meridian Health Analytics using a RACI model. Every governance activity must have exactly one Accountable party. Responsibility may be shared; accountability may not.

**R** = Responsible — executes the work  
**A** = Accountable — ultimate decision authority; answerable if it does not happen  
**C** = Consulted — provides input before the activity is complete  
**I** = Informed — notified of outcomes or status  

> **Note on vendors:** Vendors are external parties governed through contracts, not internal RACI assignments. Vendor obligations — including bias audit access, Model Card documentation, and data processing agreements — are established in procurement contracts and monitored by Legal/Compliance and Product/Engineering. Where vendor performance affects a governance activity, the internal role accountable for that activity owns the obligation to enforce it.

---

## Roles

| Role | Description |
|------|-------------|
| **AI Governance Committee** | Cross-functional body with final accountability for high-risk AI systems. Includes General Counsel, CISO, Compliance Officer, CMO, CHRO, and CEO. |
| **CEO** | Ultimate organizational accountability. Authorizes Tier 4 restricted use cases alongside board. |
| **Legal / General Counsel** | Regulatory interpretation, contract review, liability assessment. |
| **Compliance Officer** | Policy enforcement, regulatory reporting, Tier 2 and Tier 3 approval. |
| **CISO / Security Team** | Data protection, security controls, access management, incident response (security dimension). |
| **Clinical Oversight (CMO)** | Subject-matter authority for clinical AI systems. Patient safety accountability. |
| **HR Leadership (CHRO)** | Subject-matter authority for employment AI systems. Bias and discrimination accountability. |
| **Data Science / Engineering** | Model development, validation, bias testing, monitoring, retraining. |
| **Product / Business Unit Leads** | Operational deployment, user-facing implementation, Tier 1 approval authority. |
| **All Employees** | Compliant use of AI systems per the Acceptable Use Policy. Incident reporting. |

---

## RACI Matrix

| Activity | AI Gov. Committee | CEO | Legal / GC | Compliance | CISO / Security | Clinical (CMO) | HR (CHRO) | Data Science | Product / BU | Employees |
|----------|:-----------------:|:---:|:----------:|:----------:|:---------------:|:--------------:|:---------:|:------------:|:------------:|:---------:|
| **Approve AI governance policy** | A | C | R | R | C | I | I | I | I | I |
| **Complete AI use case intake form** | I | I | I | C | C | C | C | R | R | I |
| **Assign risk tier to use case** | C | I | C | A | C | C | C | R | R | I |
| **Approve Tier 1 use cases** | I | I | I | A | C | — | — | C | R | I |
| **Approve Tier 2 use cases** | I | I | C | A | C | C | C | C | R | I |
| **Approve Tier 3 use cases** | A | I | C | R | C | C | C | C | C | I |
| **Approve Tier 4 restricted use cases** | R | A | R | R | C | C | C | I | I | I |
| **Conduct bias and fairness review** | A | I | C | C | I | C | C | R | C | I |
| **Conduct AI impact assessment (Tier 3+)** | A | I | C | R | C | C | C | R | C | I |
| **Maintain AI system inventory** | I | I | I | A | C | I | I | C | R | I |
| **Implement security controls** | I | I | I | C | A | I | I | C | R | I |
| **Conduct regulatory compliance review** | A | I | R | R | C | C | C | I | I | I |
| **Monitor deployed AI systems** | I | I | I | C | R | C | C | R | R | I |
| **Investigate AI-related incidents** | A | I | C | R | R | C | C | R | R | R |
| **Enforce vendor contract obligations** | I | I | A | R | C | C | C | C | R | I |
| **Deliver employee AI training** | I | I | C | R | C | C | C | C | A | I |
| **Report to board on AI governance (annual)** | R | A | C | R | C | C | C | I | I | I |

---

## Escalation Model

Risk tier drives approval authority. No use case advances to deployment without the appropriate sign-off level.

| Risk Tier | Approval Authority | Required Reviews |
|-----------|-------------------|-----------------|
| Tier 1 — Minimal | Product / Business Unit Lead | Compliance notification |
| Tier 2 — Limited | Compliance Officer | Legal notification |
| Tier 3 — Significant | AI Governance Committee | Legal + Security + domain owner (CMO or CHRO as applicable) |
| Tier 4 — Restricted | Board of Directors | CEO + General Counsel + external legal review |

---

## Key Accountability Principles

- Every governance activity has exactly one Accountable party. Shared accountability is not permitted — it means no one is accountable.
- The AI Governance Committee holds final accountability for Tier 3 deployments and program-level governance.
- Domain owners (CMO for clinical systems, CHRO for employment systems) are Consulted on all decisions affecting their domain. They do not hold final accountability for governance decisions, but their objection must be documented and addressed before approval proceeds.
- Data Science is responsible for model performance, bias testing, and retraining. They do not hold accountability for governance decisions — that distinction matters when incidents occur.
- Legal and Compliance hold accountability for regulatory interpretation and adherence respectively. These are not the same role: Legal interprets what the law requires; Compliance ensures the organization does it.
- This RACI requires organizational customization before use. Role titles are illustrative. What matters is that every activity maps to a named individual, not a team or committee that diffuses accountability.
