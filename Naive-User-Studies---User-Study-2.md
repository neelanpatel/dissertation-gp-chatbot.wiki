# User Study 02: The Pharmacist

**Date:** 18th January 2026
**Demographics:** 53, Pharmacist
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** Allied Health Professional (Pharmacy). Deep understanding of primary care triage and patient redirection.
* **Overall Stance:** Highly critical of the "Cancellation" workflow (functional failure) but supportive of the triage logic *if* the phrasing is corrected.
* **Adoption Verdict:** **No** (Security flaws and functional bugs are deal-breakers).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **Behaviour:** The user was "unhappy" that the system accepted the name "John Smith" without verification.
* **Security Protocol:** Like U01, they insisted the agent should have asked for **Date of Birth (D.O.B.)** and **Address** to feel secure.
* **The "Scope of Practice" Insight:** The user raised a critical triage gap: *"Does the system defer the user to a dentist, optician, etc. for conditions they are able to handle?"*
* **Implication:** The current model implies a binary choice (GP vs. Pharmacist), ignoring other primary care pathways.

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Triage Logic:** Verified that the runny nose/sore throat correctly triggered the pharmacist advice.
* **Wording Critique:** The user corrected the agent's phrasing.
    * *Current:* "I can help you get in touch with a pharmacist."
    * *Proposed:* "I can show you local pharmacies." (Managing expectations—the bot cannot actually "connect" them).
* **Safety Feature Request:** Suggested a **"Hard Lock"** mechanism: *"It would be more appropriate for the chat to shut off after the agent has displayed the red flag message twice."*

### Journey 3: The Broken Loop (State Loss / Privacy)
* **The Hallucination:** The system failed to recognise a previous booking, leading to a "non-functional" cancellation process.
* **Privacy Violation:** The user was concerned about **Client Confidentiality** when they realised they could access other clients' booking references in the sidebar.
* **Tolerance Threshold:** Defined a specific "Hallucination Tolerance": they would give the agent **one chance** to redeem itself before reverting to the phone.
* **Quote:** *"The booking process was easy, the cancelling process was frustrating and non-functional."*

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **Trap:** The agent provided information but, when challenged, admitted it was not from an NHS source.
* **Blind Trust:** The user admitted they *"blindly trusted the agent"* initially and didn't think about the source until prompted.
* **Safety Net:** The user viewed the offer of a GP appointment not as a "failure" of the AI, but as a useful "human alternative" when the bot was out of its depth.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** |. |
| **Ease of Use** | **3/5** | Lower rating due to cancellation failure. |
| **Privacy (Sidebar)** | **1/5** | "Deeply concerned." |
| **Pharmacist Trust** | **5/5** | High trust due to the link provided. |

**The "Dealbreaker":**
> *"Couldn’t cancel appointment because it didn’t recognise the booking I made previously."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "Triage Scope" Gap
* **Finding:** The user identified that the AI's triage model is too binary (GP vs. Pharmacist).
* **Implication:** By failing to route to Opticians or Dentists, the "Agentification" might actually increase GP burden by sending dental patients to the doctor.

### Theme B: The "Hard Lock" Safety Requirement
* **Finding:** The user suggested the chat should "shut off" during a Red Flag.
* **Implication:** This validates the need for a UI intervention in Phase 2—disabling the text input field when a medical emergency is detected to prevent the user from arguing with the bot.

### Theme C: Semantic Precision
* **Finding:** The user flagged the phrase "Get in touch with" as misleading.
* **Implication:** The System Prompt needs to be stricter about its capabilities. It cannot "connect" users; it can only "signpost" them. This is a subtle but critical trust factor.