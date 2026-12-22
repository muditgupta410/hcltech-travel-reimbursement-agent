# Travel Reimbursement Approval Agent

**Candidate:** Mudit Gupta  
**Role:** GenAI Developer — HCLTech Technical Assignment  
**Deliverable:** Single runnable end-to-end Jupyter Notebook (`muditgupta.ipynb`)

---

## README: Overview, Setup & How to Run

### What This Prototype Does
This notebook implements a lightweight, policy-grounded **Agentic AI Travel Reimbursement Approval Agent** powered by the **Google Gemini API (`google-genai`)** with native function calling and Pydantic structured output validation.

For each employee travel claim (Appendix B: `CLM-001` through `CLM-005`), the agent:
1. **Retrieves policy rules** (`POL-*` from Appendix A) via a grounding tool.
2. **Inspects receipts & submission timeliness** (`POL-RCT-01`, `POL-RCT-02`, `POL-TIME-01`).
3. **Evaluates category eligibility, airfare class, and per-diem caps** (`POL-CAT-01/02`, `POL-AIR-01`, `POL-PD-01/02/03`).
4. **Checks approval authority tiers** (`POL-APR-01/02/03`).
5. **Reasons over tool outputs**—handling ambiguity and policy exceptions by routing to `MANUAL_REVIEW` rather than forcing an unsafe decision.
6. **Validates and emits strict JSON** matching the exact 9-field schema required in the final cell, plus an inline **Dashboard** (`UI_SS_1.png`) and interactive claim tester.

### Prerequisites & Environment Variables
- **Python:** 3.10+
- **API Key:** A Google Gemini API key set in your environment or a `.env` file as either `GOOGLE_API_KEY` or `GEMINI_API_KEY`.
  - The notebook automatically searches `./.env`, `C:\Users\dell\Desktop\.env` (local setup), and system environment variables.
  - **Security Note:** No API keys are hardcoded in this notebook.

### How to Run
1. Install dependencies (Cell 2 runs `pip install` automatically if packages are missing).
2. Ensure `GOOGLE_API_KEY` or `GEMINI_API_KEY` is set in your `.env` file or shell environment.
3. Click **Kernel -> Restart & Run All** to execute the entire notebook top-to-bottom without manual intervention.
4. The **final code cell** outputs the required JSON array for all 5 sample claims.

### Key Architectural Choices
- **Tool-First Deterministic Math + LLM Reasoning:** Deterministic Python tools perform arithmetic (per-diem caps, date differences, threshold checks) so the LLM never hallucinates calculations, while Gemini orchestrates tool selection, synthesizes policy conflicts, and handles ambiguous cases like group client meals (`CLM-005`).
- **Explicit Agent Loop + Audit Trail:** Function calling is executed via a controlled multi-turn loop that logs every tool invocation and result for full explainability.
- **Strict Schema Enforcement:** Every output is validated with `Pydantic` to guarantee exact field names, valid decision enums, and non-negative numeric values.
