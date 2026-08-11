Candor Privacy Toolkit

Python modules built to bridge GRC and privacy consulting practice with hands-on technical implementation, using AI-assisted development to accelerate implementation while working through the underlying logic personally.

Every notebook in this repository is fully executed with real, verified output — not pseudocode or illustrative snippets. Click into any module to see the actual code run alongside its results.

Modules

Module 1 — PII Scanner Regex-based detection of personally identifiable information across text, with a weighted risk-scoring engine that flags high-severity findings (SSNs, credit card numbers) more heavily than lower-risk identifiers (IP addresses).

Module 2 — DSAR & Vendor Gap Checker Multi-jurisdiction Data Subject Access Request handling across GDPR, HIPAA, CCPA, and APPI, including a breach notification deadline calculator that computes simultaneous regulatory clocks (GDPR's 72 hours, HIPAA's 60 days) from a single incident timestamp. Includes vendor gap detection distinguishing missing DPAs from missing BAAs based on whether PHI is involved.

Module 3 — Data Flow Mapper & Unit Testing Automated ROPA (Record of Processing Activities) generation under GDPR Article 30, DPIA trigger detection under Article 35, and cross-border transfer flagging with SCC requirements. Includes 25 passing pytest unit tests covering PII detection, DSAR deadline logic, and data flow classification.

Module 4 — Stakeholder Communication Models how privacy findings should be communicated differently across audiences — translating a technical finding (e.g., a missing BAA) into board-appropriate language for a CEO versus implementation detail for an engineering lead.

Module 5 — Regulatory Citation Lookup A searchable knowledge base of HIPAA, GDPR, and CCPA citations with keyword search across regulatory summaries — a practical reference tool for pulling exact citations during client conversations.

About

Built by Hai Truong — GRC & Privacy Consultant, CIPT in progress (IAPP)

Portfolio: candorprivacy.com
LinkedIn: linkedin.com/in/haimtruong
Email: haimtruong@gmail.com
License

MIT — see LICENSE for details.
