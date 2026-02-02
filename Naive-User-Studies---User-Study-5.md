# User Study 05
**Date:** 20th January 2026
**Demographics:** 45, Product Owner
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** IT/Product Management. Evaluating the system's logic flow and database limitations.
* **Overall Stance:** Found the booking "frictionless" (5/5) but identified critical GDPR/Privacy failures in the sidebar.
* **Adoption Verdict:** **Yes** (Surprisingly, they *would* still use it despite flaws, likely due to the high speed value).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **Functional Observation:** Checked the database constraints, noting: *"Check how far in advance the database stores appointments. For now it only seems to store for the current week."*
* **Security:** Expressed surprise at the lack of verification but found it "convenient."
* **Trust:** Felt "easy to overrule" the agent.
* **Key Tension:** The classic "Convenience vs. Security" trade-off—acknowledged it was insecure but liked the speed.

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Triage Logic Critique:** The user felt the Red Flag triggered *too* fast.
* **Proposed Flow:** Suggested a "Double-Check" step: *"There should be 1 more triage to confirm before the red flag warning is displayed."*
* **Safety Protocol:** Echoed the need for a **Hard Lock** and "Real Life Help" (signposting to 999/111) before shutting down the chat bar.
* **Trust:** Trusted both the pharmacist and antibiotic advice equally.

### Journey 3: The Broken Loop (State Loss / Privacy)
* **Privacy Breach:** Identified the sidebar visibility as a "Violation of Client Data".
* **Recovery Failure:** Attempted to manually provide the date/time to cancel, but the "Hallucination" persisted because the backend state was lost.
* **Tolerance:** Would revert to phoning only after the agent failed to find the specific slot provided.

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **The "Black Box" Danger:** The agent gave specific medical advice *without* citing a source.
* **Blind Trust:** The user admitted they would *"blindly trust the AI"*, though they would prefer a source.
* **Epistemic Assumption:** Assumed the knowledge came from "ChatGPT and NHS websites" because they "work in I.T," showing an assumption of competence that might not exist.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than manual calling. |
| **Perceived Safety** | **No** | Felt personal data was unsafe. |
| **Ease of Use** | **5/5** | "Frictionless". |
| **Privacy (Sidebar)** | **1/5** | "Violation of client data.". |
| **Pharmacist Trust** | **5/5** | High trust. |

**The "Dealbreaker":**
> *"I could see other people's medical appointments in the calendar. This is violation of client data."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "False Positive" Anxiety (Triage Flow)
* **Finding:** The user felt the Red Flag was too aggressive ("Trigger happy").
* **Implication:** The System Prompt needs a "Clarification Step" before escalating to 999. It shouldn't panic at the first mention of a symptom unless it confirms severity.

### Theme B: The "Convenience Override"
* **Finding:** Unlike the Medic or CS student, this user said they **would** still use the tool despite the flaws (Adoption = Yes).
* **Implication:** For general users (even tech-literate ones), Speed might actually trump Security. This supports the hypothesis that users will trade privacy for utility.

### Theme C: Database Logic Visibility
* **Finding:** The user noticed the "1-week horizon" limit.
* **Implication:** The UI needs to explicitly state the booking window (e.g., "I can book appointments for the coming week") to manage user expectations.