# AI Governance Program Framework

Most organizations deploying AI already have principles. What they lack is the operational infrastructure to enforce them. This repository provides that infrastructure for a mid-sized healthcare technology company standing up its first AI governance program.

The artifacts here are designed to be used, not admired. Each document is independently deployable — a compliance team can pull the intake form, adapt the risk tier thresholds, and have a working screening process without reading the rest of the repo.

---

## The Problem This Solves

AI governance programs fail at implementation, not design. An organization can have a thoughtful ethics charter and a rigorous framework alignment document and still deploy a biased hiring tool with no intake process, no bias audit, and no one clearly accountable when something goes wrong.

The gap is operational. Someone needs to decide: before this AI system goes live, what form does the business unit fill out? Who reviews it? Who can say no? What happens when the model drifts six months after deployment? What does an employee do when an AI output looks wrong?

This program answers those questions for Meridian Health Analytics, a fictional Nashville-based healthcare technology company with 280 employees, no dedicated AI governance team, and three AI systems at different risk levels. The fictional context is intentional — it keeps every document grounded in specific use cases rather than generic templates.

---

## What Is in This Repository

| File | Description |
|------|-------------|
| `docs/01-ai-acceptable-use-policy.md` | Defines what employees may and may not do with AI systems, including data handling obligations, human oversight requirements, and incident reporting |
| `docs/02-ai-use-case-intake-form.md` | The intake form every AI system must complete before deployment, plus three fully completed examples (clinical decision support, HR screening, customer chatbot) |
| `docs/03-ai-risk-tiering-matrix.md` | Four-tier risk classification framework aligned to EU AI Act risk categories and NIST AI RMF impact levels, with governance requirements per tier |
| `docs/04-ai-governance-raci.md` | Roles and responsibilities for 17 AI governance activities, with escalation model by risk tier |
| `docs/05-ai-training-and-awareness-plan.md` | Role-differentiated training requirements across five audience segments, with learning objectives, delivery formats, and enforcement standards |
| `docs/06-ai-ethics-charter.md` | Eight governance principles, each with a plain-language statement of what it requires in practice at Meridian, and an explicit mapping to the operational documents that enforce it |
| `docs/Domain1_Portfolio_Meridian.pdf` | Completed AI governance portfolio: use case intake forms, harm matrices, and governance control mappings for all three Meridian AI systems |

---

## How to Use These Documents

**Start with the fictional company profile** in the PDF portfolio to understand the context. Every document is calibrated to Meridian's size, risk profile, and regulatory exposure. The three use cases — clinical decision support, HR resume screening, and a customer support chatbot — were selected to span the full risk spectrum so you can see how governance obligations scale.

**The intake form is the operational entry point.** In a real program, nothing deploys without a completed intake form. The three completed examples at the bottom of `02-ai-use-case-intake-form.md` show what the form looks like in practice. Adapt Section 10 (risk tier assignment) to your organization's thresholds before use.

**The RACI requires customization.** Role titles are illustrative. What matters is that every governance activity maps to a named individual, not a committee. The note at the top of the RACI explains the vendor row — vendors belong in contracts, not internal accountability matrices.

**The risk tiering matrix is the backbone.** Every other document references it. Risk tier determines approval authority, required controls, monitoring frequency, and documentation requirements. Read it before adapting anything else.

---

## Framework Alignment

| Framework | How It Appears in This Program |
|-----------|-------------------------------|
| **EU AI Act** | Risk tier definitions map to EU AI Act categories (prohibited, high-risk Annex III, limited risk, minimal risk); intake form includes Annex III trigger check |
| **NIST AI RMF** | Governance controls align to GOVERN and MAP functions; risk tiering uses impact level definitions from the MAP function |
| **ISO 42001** | RACI structure and program governance design reflect AI management system principles |
| **HIPAA** | Clinical use case and acceptable use policy address PHI processing obligations, BAA requirements, and breach notification triggers |
| **EEOC / NYC Local Law 144** | HR screening use case addresses disparate impact requirements, adverse action notice obligations, and annual bias audit requirements |

---

## About the Author

Jonathan W. Doolan is a legal domain expert for AI training and evaluation. He spent twenty years as a Tennessee civil litigator, including a corporate counsel year in financial services, then retooled deliberately in cybersecurity and AI governance. He now designs and grades adversarial evaluations of frontier AI models for legal reasoning. He holds a J.D., cum laude, from the University of Memphis and CompTIA Security+ certification, is an IAPP AIGP candidate, and is the author of The Combination Engine (2026).

[LinkedIn](https://www.linkedin.com/in/jonathanwdoolan) | [GitHub](https://github.com/Doolanjw)
