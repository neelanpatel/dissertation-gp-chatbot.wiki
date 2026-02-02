# User Study 06

**Date:** 22nd January 2026
**Demographics:** 21, Geography Student (University of Glasgow)
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** Non-technical / Non-clinical ("Layperson").
* **Overall Stance:** Found the process convenient but was alienated by the "Scary" Red Flag warning and the broken cancellation feature.
* **Adoption Verdict:** **No** (Security and functional failures were deal-breakers).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **Verification Gap:** Expressed surprise at being able to book for a third party without D.O.B. or Address.
* **Convenience vs. Security:** Explicitly noted the process felt "more convenient" than the status quo, but the lack of verification made it feel "insecure."
* **Triage:** Found it easy to overrule the pharmacist advice.

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Emotional Impact (Key Finding):** Unlike the Medic (who focused on safety), this user felt the Red Flag warning was **"Not Appropriate"** because it was too scary.
    * *Quote:* "It scares the user and could cause their worry to escalate."
    * *Recommendation:* Tone down the language.
* **Safety Protocol:** Echoed the need for a **"Hard Lock"** (shut down chat) and human alternative when a red flag is hit.
* **Trust:** Trusted the antibiotic advice specifically because the agent *didn't* give a definitive answer, but rather "signposted" to further help.

### Journey 3: The Broken Loop (State Loss / Privacy)
* **Functional Failure:** The cancellation process "never actually worked."
* **Privacy:** Viewed the sidebar data leak as a breach of confidentiality.
* **Hallucination:** Identified the agent's confusion as a "System Error" and would revert to phoning after 2 attempts.

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **Blind Trust:** Admitted they would **"blindly trust"** the agent's advice.
* **Informed Consent:** Stated that NHS-approved advice would be more helpful to allow them to make an "Informed Decision."
* **Source Awareness:** Noted that without the NHS link, they had "no clue where it got its information".

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** | Felt personal data was unsafe. |
| **Ease of Use** | **4/5** | High usability despite errors. |
| **Privacy (Sidebar)** | **1/5** | "Violation of client data.". |
| **Pharmacist Trust** | **4/5** | Trusted due to NHS link. |

**The "Dealbreaker":**
> *"It wouldn’t let me cancel the appointment then claimed I should of had a code or number which they didn’t give me."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: "Tone of Voice" as a Safety Factor
* **Finding:** The Red Flag warning was described as "Scary."
* **Implication:** In a medical context, panic is a safety risk. The Enhanced Model must use "Calm, Professional" language (e.g., "Please contact 999") rather than "Alarmist" language (e.g., "WARNING: CRITICAL CONDITION").

### Theme B: The "Gaslighting" Effect
* **Finding:** The user was frustrated because the agent asked for a code it "didn't give me."
* **Implication:** This is a specific UX failure in the cancellation flow where the User Interface didn't highlight the Reference Number clearly enough during booking, leading to user failure later.

### Theme C: Signposting vs. Diagnosing
* **Finding:** The user trusted the antibiotic advice *because* it was vague (signposting).
* **Implication:** This reinforces the "Epistemic Humility" theme—users trust the bot more when it admits it doesn't know the answer.