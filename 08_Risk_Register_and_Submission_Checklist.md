# Track A Risk Register & Final Application Submission Checklist
**Proponent:** KeiJu Labs (Jufil Ende, Founder | Keith Poliran, Co-Founder)  
**Project:** AI-eBOSS Philippines | **Timeline:** 4 Months | **Grant Ask:** PHP 500,000

---

## PART A: Eligibility and Application Risk Register

**Preliminary view:** The founders' Filipino citizenship, early-stage startup status, and concept/UI-mockup stage align directionally with DICT Startup Grant Fund Track A (Proof of Concept to Prototype). This assessment is for internal planning and risk management; the official DICT circular, grant agreement, and evaluation guidelines control.

| Risk Area | Priority | Why It Matters | Mitigation & Verification Evidence | Current Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Official Track A Circular & Rule Changes** | **High** | Eligibility rules, allowable expenses, and tranche mechanics are governed strictly by the active DICT circular. | Cross-check all submission forms, LIB caps, and FAQs against the official 2026 DICT SGF circular prior to final upload. | **Active** (Final portal check before submission) |
| **2. Founder Eligibility & Citizenship Proof** | **Medium** | Proponent eligibility requires verified Filipino citizenship and clean government grant standing. | Attach valid government-issued IDs (PhilID/Passport), signed CVs, and sworn declaration of non-duplication for Jufil Ende and Keith Poliran. | **Mitigated** (Documents compiled) |
| **3. Unregistered Entity Status (KeiJu Labs)** | **Low / Conditional** | Track A permits unregistered founders at application, but requires formal business registration post-award to receive tranches. | Submit signed Letter of Commitment to register **KeiJu Labs** (DTI/SEC & BIR) in Month 1; allocate PHP 35,000 LIB line item for registration & compliance. | **Mitigated** (Included in Month 1 milestone) |
| **4. Concept / UI Mockup Stage Readiness** | **Low / Conditional** | Evaluators must be confident the team can move from mockups to a working prototype within budget and timeline. | Present completed UI mockups, MySQL multi-tenant schema, and technical specs demonstrating readiness for Month 1–4 sprints. | **Mitigated** (Mockups & architecture ready) |
| **5. LGU Validation & User Access** | **Medium** | Without formal LGU interest, pilot testing and workflow validation could stall. | Secure signed non-binding Letters of Interest (LOIs) from the **Municipalities of Manolo Fortich and Libona, Bukidnon**; document BPLO/Treasury interviews. | **In Progress** (LOIs & briefs prepared for signing) |
| **6. Overlap with Existing Gov Systems (e.g., DICT iBPLS)** | **High** | Proposal must clearly differentiate AI-eBOSS and avoid duplicating free national systems. | Document feature comparison showing AI-eBOSS's distinct **AI/OCR extraction** and **self-configurable multi-tenant SaaS**, plus data interoperability with national standards. | **Mitigated** (Addressed in Proposal Sec. 4 & Pitch Deck) |
| **7. Data Privacy & Multi-Tenant Security** | **High** | Processing business and personal records triggers strict RA 10173 (Data Privacy Act) obligations. | Use **100% synthetic/anonymized records** during Month 4 UAT; enforce API/DB-layer tenant isolation, encryption, RBAC, and audit trails. | **Mitigated** (Zero live citizen data in pilot) |
| **8. AI / OCR Extraction Errors or Bias** | **High** | Misread permit fields or tax details could cause administrative errors if left unchecked. | Enforce strict **Human-in-the-Loop** verification, side-by-side document review UI, and confidence thresholds; AI never makes autonomous approval decisions. | **Mitigated** (Core architectural rule) |
| **9. Scope Creep Within 4-Month Timeline** | **Medium** | Building a full national ERP or live payment gateway integration is unrealistic in 4 months at PHP 500,000. | Strictly lock Track A scope to **5 core workflows**, **3 AI/OCR functions**, **2 LGU tenant profiles**, and **30+ QA test scenarios**. | **Mitigated** (Locked in 4-Month Roadmap) |
| **10. Budget Eligibility & Tranche Cash Flow** | **High** | Disallowed MOOE items or delayed tranche releases (PHP 125k × 4) can disrupt sprint execution. | Align budget to DICT LIB buckets, back costs with vendor quotes, and pledge **PHP 100,000 (20%) in-kind founder counterpart** to bridge sprint transitions. | **Mitigated** (LIB & Counterpart tables finalized) |
| **11. Post-Grant Procurement & Revenue Timing** | **Medium** | Pilot UAT participation does not obligate an LGU to purchase under RA 9184 / RA 12009. | Keep prototype evaluation strictly non-binding; design Month 4 pricing around Small Value Procurement thresholds and Track B follow-on funding. | **Mitigated** (Addressed in Proposal Sec. 10) |

---

## PART B: Application Preparation Checklist

### 1. Official Requirements & Compliance
- [ ] Obtain the full current DICT Startup Grant Fund circular and amendments.
- [ ] Obtain the official Track A application form and submission instructions.
- [ ] Confirm the application opening date, deadline, submission channel, and regional focal person (DICT Region X).
- [ ] Confirm founder citizenship and co-founder documentation requirements.
- [ ] Confirm unregistered founder rules and attach signed **Letter of Commitment to Register KeiJu Labs** (within Month 1).
- [ ] Confirm eligible LIB expenses, cost caps, vendor quotation rules, and withholding tax handling.
- [ ] Confirm 4-tranche milestone disbursement (PHP 125,000/tranche), liquidation, and reporting rules.
- [ ] Confirm IP ownership, non-duplication declaration, conflict-of-interest, and related-party rules.

### 2. Founder & Startup Evidence (KeiJu Labs)
- [ ] Signed CVs / profiles for both **Jufil Ende** and **Keith Poliran**.
- [ ] Valid government-issued IDs / proof of Filipino citizenship for both founders.
- [ ] Complete 13-section startup concept proposal (`proposal.md`) + **Application Risk Register** appendix.
- [ ] 10-slide DICT Track A Pitch Deck (PDF) with embedded UI mockup screenshots.
- [ ] Current UI mockups and clickable prototype demo link.
- [ ] LGU problem interviews and BPLO/Treasury discovery notes.
- [ ] Competitor and existing government-system comparison (including DICT iBPLS interoperability positioning).
- [ ] Multi-tenant product architecture diagram (React/TypeScript, Node.js, MySQL, AI/OCR pipeline).
- [ ] Data-flow, multi-tenant isolation, and Data Privacy Act (RA 10173) security overview.
- [ ] **Four-month work plan** and 4-tranche measurable deliverables (`roadmap.md`).
- [ ] Detailed LIB budget (**PHP 500,000**) + **20% In-Kind Counterpart Table (PHP 100,000)** with supporting cost basis/quotations.

### 3. LGU Validation (Manolo Fortich & Libona, Bukidnon)
- [ ] Formalize pilot engagement with the **Municipality of Manolo Fortich** and **Municipality of Libona** (BPLO, Treasurer, MISO/MPDO).
- [ ] Conduct workflow discovery meetings with BPLO and Treasury staff in both LGUs.
- [ ] Document current permit application, renewal, fee schedule, and departmental routing workflows.
- [ ] Obtain signed non-binding Letters of Interest (LOIs) from Manolo Fortich and Libona (either signed *Conforme* or on LGU letterhead).
- [ ] Confirm non-binding prototype evaluation scope with zero procurement obligation.
- [ ] Document synthetic/anonymized test data protocol (zero live citizen records during Track A pilot).

### 4. Final Submission Quality Check
- [ ] Ensure all claims clearly distinguish existing assets (architecture, UI mockups) from planned prototype deliverables.
- [ ] Ensure AI/OCR is consistently framed as **human-in-the-loop decision support**, never autonomous permit approval.
- [ ] Ensure project scope is realistic and achievable within **four months**.
- [ ] Ensure grant budget totals **PHP 500,000** across allowable LIB categories and matches the 4-tranche schedule.
- [ ] Ensure zero unsupported claims regarding market size, guaranteed revenue, or formal government endorsement.
- [ ] Compile cleanly named PDFs, verify file size limits, and save a complete copy of the submitted packet and portal acknowledgement receipt.
