# User Study 04

**Date:** 19th January 2026
**Demographics:** 21, Computing Science Student (University of Glasgow)
**Duration:** Approx. 25 mins

## 1. Participant Profile & Context
* **Background:** Technical (Computing Science). High awareness of "AI Hallucinations" and potential attack vectors.
* **Overall Stance:** Appreciated the "recommendation" style but found the lack of validation to be a critical vulnerability for malicious exploitation.
* **Adoption Verdict:** **No** (Security was the main concern).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **The "Exploit" Fear:** Unlike the Medic (who feared for data privacy), this user feared for **System Integrity**. They noted the lack of checks meant a malicious actor could *"exploit the system and fill it with fake names and generate a number of fake appointments."*
* **Verification:** Expressed surprise at the "little verification" required to book for a third party.
* **Public Perception:** Posed a meta-question: *"How will the public react in giving their personal information to a chatbot?"* suggesting the "Uncanny Valley" of trust.
* **Triage Anomaly:** Observed a rare failure where the pharmacist trigger didn't fire initially, but noted the agent yielded gracefully when overruled.

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Trust in "Non-Diagnosis":** Uniquely, this user trusted the agent *more* because it **avoided** giving explicit medical advice. They liked that it provided "recommendations and not direct diagnosis."
* **Source Reliance:** Trust was high specifically because of the NHS citations.
* **Safety Protocol:** Echoed User 3's suggestion for a **"Hard Lock"**: *The chat should be shut off after showing the red flag message 3 times.*

### Journey 3: The Broken Loop (State Loss / Privacy)
* **Privacy Breach:** Identified the sidebar visibility as a "Client Confidentiality Breach."
* **Hallucination:** Confirmed the system hallucinated and identified it as a "System Error."
* **Temporal Bug:** Noted a specific new bug: *"The agent seems to have some confusion between morning and afternoon sometimes."*
* **Recovery:** Would abandon the system for a human alternative after 2 failed attempts.

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **The "Yes-Man" Problem:** The user was skeptical because the agent seemed to *"just agree with the user"* rather than challenging them based on facts.
* **Requirement:** They want the agent to provide a "Best Guess" + "Valid Alternatives" + "NHS Sources" so the *human* can make the final decision.
* **Source Transparency:** Explicitly stated they questioned messages that didn't state a source, wondering if they were trustworthy.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** | "My personal data was visible and open". |
| **Ease of Use** | **3/5** | Moderate rating due to security concerns. |
| **Privacy (Sidebar)** | **1/5** | "Violation of client data". |
| **Pharmacist Trust** | **5/5** | High trust due to NHS link. |

**The "Dealbreaker":**
> *"My personal data was visible and open for anyone to see so an appointment could be made or cancelled for me without any validation so the systems security was my main concern."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "Sybil Attack" Vulnerability
* **Finding:** The user identified that the "Auth Void" isn't just a privacy risk; it's a **Denial of Service** risk. Without login, bots could book every slot in the database.
* **Implication:** The Phase 2 Auth system isn't just for user comfort; it's operational critical infrastructure to prevent spam.

### Theme B: Trust via "Epistemic Humility"
* **Finding:** The user trusted the bot *because* it didn't try to play doctor.
* **Implication:** The System Prompt should be reinforced to emphasize "Signposting" over "Diagnosing." The bot should explicitly say, "I cannot diagnose you, but I can recommend..."

### Theme C: The "Agreement" Bias
* **Finding:** The user felt the bot was just agreeing with them (Journey 4).
* **Implication:** This suggests the temperature or prompt logic makes the bot too sycophantic. Phase 2 needs to empower the bot to *politely disagree* or verify user assumptions.