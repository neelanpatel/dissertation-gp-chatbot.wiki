# User Study 07

**Date:** 22nd January 2026
**Demographics:** 21, Auditing Apprentice
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** Auditing/Finance. Mindset focused on verification, process integrity, and risk exposure.
* **Overall Stance:** Valued the "frictionless" booking but found the lack of "Audit Trail" (Verification) and the "Functional Failure" of cancellation to be deal-breakers.
* **Adoption Verdict:** **No** (Security flaws outweigh speed).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **The "Audit" Failure:** The user was surprised by the lack of "Checks." To an auditor, a process without verification (D.O.B/Address) is inherently "insecure."
* **Ease of Override:** Found it "way too easy" to overrule the agent's medical advice, suggesting the "Guardrails" felt flimsy.

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Trust vs. Verification:** Trusted the pharmacist advice *only* because the "Evidence" (NHS Link) was provided.
* **Skepticism:** Explicitly noted they *did not* trust the antibiotic advice because the agent failed to provide a citation.
* **Safety Protocol:** Felt the "Red Flag" warning was "Slightly over the top" (too dramatic).
* **Process Fix:** Recommended immediate shutdown of the chat bar + Human Alternatives (111/999) rather than just a text warning.

### Journey 3: The Broken Loop (State Loss / Privacy)
* **The "Reciprocity" Fear:** The user instantly personalized the data leak: *"When the user saw other peoples information they were then concerned if other users would be able to see theirs."*
* **Functional Collapse:** The cancellation process was deemed "Non-functional."
* **Abandonment:** Would revert to phoning after 2 failed attempts.

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **The Compliance Breach:** The agent gave advice from outside the approved "Database" (NHS) without disclosing it.
* **Retrospective Skepticism:** Admitted they didn't check credibility in the moment but *would now*—highlighting how "Trust" is fragile and easily broken once a flaw is exposed.
* **Requirement:** Will be skeptical of *all* future advice unless a source is provided.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** | Felt personal data was unsafe. |
| **Ease of Use** | **4/5** | Booking was easy; cancellation was broken. |
| **Privacy (Sidebar)** | **1/5** | "Violation of client data.". |
| **Pharmacist Trust** | **5/5** | High trust due to NHS link. |

**The "Dealbreaker":**
> *"When I refreshed the page and it lost chat history, it didn’t identify my previously made booking and wouldn’t let me cancel."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "Reciprocity of Risk"
* **Finding:** The user realized that if they could exploit the system (see others), the system could exploit them (others see them).
* **Implication:** The "Sidebar Leak" isn't just a bug; it destroys the user's psychological safety contract with the application.

### Theme B: Evidence-Based Trust
* **Finding:** Trust was binary. Link provided = Trust. No Link = No Trust.
* **Implication:** The "Black Box" model is viable *only* if RAG (Retrieval Augmented Generation) citations are mandatory. The AI cannot speak on its own authority.

### Theme C: The "Cancellation Dead End"
* **Finding:** Booking is easy; Canceling is hard.
* **Implication:** This is a classic "Dark Pattern" (even if unintentional). The Enhanced Model must make cancelling as frictionless as booking to be ethical.