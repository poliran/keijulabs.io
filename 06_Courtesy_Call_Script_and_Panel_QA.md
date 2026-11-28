# Courtesy Call Script & Panel Q&A Cheat Sheet
**Proponents:** Jufil Ende & Keith Poliran (KeiJu Labs)

---

## PART 1: 5-Minute LGU Courtesy Call Flow (Manolo Fortich & Libona)

### 0:00 – 1:00 | Opening & Local Connection (Jufil)
- **What to say:**
  > "Good morning, Mayor [Quiño / Lopez], and to our BPLO and Treasurer’s Office heads. Thank you for giving us five minutes of your time. We are Jufil Ende and Keith Poliran, founders of **KeiJu Labs**, a local software studio developing **AI-eBOSS Philippines**. We are currently applying for the **DICT Startup Grant Fund (Track A)** to build a modern, AI-assisted Business Permits and Licensing platform specifically tailored for Philippine LGUs—and we want to build it alongside forward-looking Bukidnon municipalities like [Manolo Fortich / Libona] rather than guessing what your offices need."

### 1:00 – 2:30 | What AI-eBOSS Does & Why It’s Different (Keith)
- **What to say:**
  > "Most LGU permitting software today is either too expensive, hard to customize when local ordinances change, or still forces BPLO staff to manually re-type every single detail from uploaded documents. AI-eBOSS solves two big bottlenecks:
  > 1. **AI Document Assistant:** When an applicant uploads their DTI/SEC certificate, Barangay Clearance, or ID, our AI reads the document, checks if anything is missing, and pre-fills the form—while your BPLO staff still make 100% of the final approval decisions.
  > 2. **Multi-Tenant Cloud Design:** Instead of making your LGU buy and maintain expensive local servers, each municipality gets its own isolated, secure cloud environment configured to your exact fee schedules and departmental workflow."

### 2:30 – 3:45 | The Ask: Zero-Cost Pilot Partnership (Jufil)
- **What to say:**
  > "Right now, we are not asking the municipality for any budget, procurement, or live citizen data. To qualify for the DICT grant, we need validation from real LGUs. We are respectfully asking for three simple things:
  > 1. A signed, non-binding **Letter of Interest** showing your openness to evaluate our prototype.
  > 2. A brief **1-hour consultation** with your BPLO and Treasurer’s team so we can align our prototype with your actual permit checklist and fee structure.
  > 3. A **half-day demo in Month 4** where 5 to 10 of your staff test the working prototype using sample data and give us honest feedback."

### 3:45 – 5:00 | Closing & Hand-Off (Jufil & Keith)
- **What to say:**
  > "Having both Manolo Fortich and Libona involved will help us prove to DICT that homegrown Bukidnon tech talent can build a scalable GovTech platform for LGUs nationwide. We’ve prepared a 1-page brief and a draft Letter of Interest for your review—and we’d be happy to answer any questions from your BPLO or Treasurer’s team right now."

---

## PART 2: LGU Stakeholder Q&A

- **Mayor – Cost:** Zero pesos during the 4-month prototype and pilot evaluation phase (covered by DICT Track A grant). Any future post-pilot subscription follows standard government procurement rules.
- **Mayor – ARTA / RA 11032:** Automatically tracks turnaround times (3-7-20 day limits), flags bottlenecks, and generates audit logs for ARTA/DICT compliance.
- **BPLO – AI Autonomy:** AI acts strictly as a fast clerk (OCR reading & completeness checks). Authorized BPLO officers retain 100% of approval decisions.
- **BPLO – Walk-in Applicants:** Supports both online self-service and an "Assisted Walk-In Mode" where frontliners scan walk-in documents for instant auto-fill.
- **Treasurer – Tax Assessments:** Configurable local tax brackets, regulatory fee tables, assessment sheets, and structured CSV/Excel exports for eSRE/accounting reconciliation.
- **MISO / IT – Data Privacy:** Uses 100% synthetic/anonymized data during Month 4 UAT; production uses isolated per-tenant databases, encryption, and RA 10173 compliance.

---

## PART 3: Top 5 DICT Track A Evaluator Panel Q&A

1. **Overlap with DICT iBPLS (Jufil):**
   > "DICT’s iBPLS has done tremendous work moving LGUs away from paper forms, and AI-eBOSS is built to complement—not compete with—DICT interoperability standards. However, our field conversations show two gaps that many municipalities still face: first, clerks still manually read and re-encode data from uploaded PDFs and photos; second, LGUs with complex local ordinances and multi-department routing struggle to customize rigid workflows without dedicated IT staff. AI-eBOSS solves both by adding an AI/OCR document verification layer and a self-configurable multi-tenant SaaS engine."

2. **AI Hallucinations / Extraction Errors (Keith):**
   > "We engineer AI-eBOSS with a strict Human-in-the-Loop architecture—the AI never makes autonomous approval, rejection, or tax assessment decisions. Technically, we combine structured OCR field extraction with confidence scoring, displaying extracted fields side-by-side next to the original document image and highlighting low-confidence text in yellow so a BPLO officer visually verifies and clicks 'Confirm' before any record moves forward."

3. **Multi-Tenant Data Isolation (Keith):**
   > "Tenant isolation is enforced at three distinct layers: every authenticated session carries a signed `tenant_id` tied to RBAC; our Node.js/TypeScript API middleware automatically scopes every query to that tenant context; and our MySQL schema partitions tenant data with strict isolation and encryption at rest. During our Manolo Fortich and Libona pilots, we will strictly use synthetic test records in alignment with RA 10173."

4. **4-Month Timeline Feasibility (Jufil & Keith):**
   > "Our system architecture baseline and UI mockups are already completed, and we are strictly scoping Track A to a functional prototype—5 core workflows, 3 AI/OCR functions, 2 LGU tenant profiles, and 30+ test scenarios. We’ve also de-risked LGU access by engaging two neighboring municipalities right in Bukidnon: Manolo Fortich and Libona."

5. **Post-Grant Commercialization & LGU Procurement Cycles (Jufil):**
   > "We are structuring our initial commercial tier under Small Value Procurement thresholds so early-adopter LGUs can procure an annual pilot subscription without waiting for a multi-year bidding cycle. At the same time, completing Track A with signed UAT validation from two LGUs positions KeiJu Labs directly for DICT Track B commercialization funding and regional incubator backing."
