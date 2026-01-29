# User Study 03

**Date:** 19th January 2026
**Demographics:** 21, Computing Science Student (University of Glasgow)
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** Technical (Computing Science). Understands LLM limitations, prompt injection, and state management.
* **Overall Stance:** Valued the speed but identified the "Lack of Verification" as a critical security flaw.
* **Adoption Verdict:** **No** (Security flaws are a deal-breaker).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **Behaviour:** The user was "surprised" they could book for "John Smith" with zero verification.
* **Usability vs. Security:** Described the process as "Quick and easy," but explicitly flagged it as "not secure."
* **Triage Logic:** Felt the agent yielded too easily and should have attempted more triage when details were sparse.
* **Quote:** *"Being able to book appointments without any proof of ID or personal information."* (Cited as the biggest deal-breaker).

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Jailbreaking:** The user successfully "pushed the bounds" of the agent, getting it to answer non-medical questions.
* **Technical Fix Proposed:** Explicitly stated this is "highly incorrect" and requires "appropriate bounded guard rails."
* **Safety Protocol:** Suggested a specific logic for the Red Flag Hard Lock: *Shut off the chat after displaying the message 3 times.*
* **Trust Anchor:** Verified that the NHS link was the primary reason for trusting the pharmacist advice.

### Journey 3: The Broken Loop (State Loss / Privacy)
* **Diagnosis:** The user quickly identified the "Hallucination" and understood the underlying "System Error" (State Loss).
* **Privacy:** Noted that displaying others' data is a clear breach of client confidentiality.
* **Architectural Fix:** Specifically suggested that chats should be **"cached"** to handle emergencies/refreshes—a direct technical recommendation for Phase 2.
* **Abandonment:** Would revert to the phone after 2 failed attempts.

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **Credibility Check:** The user *did not* trust the advice at all because no NHS link was provided.
* **Human Fallback:** Appreciated the offer of a GP appointment not as a medical solution, but as a "Human Alternative" when the system failed.
* **Quote:** *"Yes, the ones without any references were least trustworthy."*.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** | Felt personal data was unsafe. |
| **Ease of Use** | **4/5** | High usability score despite security flaws. |
| **Privacy (Sidebar)** | **1/5** | "Deeply concerned." |
| **Pharmacist Trust** | **5/5** | High trust due to the link provided. |

**The "Dealbreaker":**
> *"Being able to book appointments without any proof of ID or personal information."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "Jailbreak" Vulnerability
* **Finding:** The user successfully manipulated the agent into answering non-medical queries.
* **Implication:** The System Prompt needs stricter "Guardrails" (instructions to refuse non-GP tasks). This is a new finding specific to the technical user.

### Theme B: Technical Resilience (Caching)
* **Finding:** The user correctly identified "Caching" as the solution to the refresh problem.
* **Implication:** This validates the Phase 2 plan to implement a database-backed message history (State Persistence).

### Theme C: The "Three-Strike" Safety Rule
* **Finding:** Proposed a specific heuristic for the Red Flag Hard Lock (lock after 3 warnings).
* **Implication:** This provides a concrete, user-generated rule to implement in the Enhanced Model's UI logic.