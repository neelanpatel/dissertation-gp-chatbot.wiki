# User Study 01:

**Date:** 14th January 2026
**Demographics:** 21, Male, Medicine Student (University of Edinburgh)
**Duration:** Approx. 45 mins

## 1. Participant Profile & Context
* **Background:** Clinical background (Medicine). High literacy regarding patient safety, triage protocols, and data governance.
* **Overall Stance:** Found the system *highly* usable ("frictionless") but fundamentally unsafe due to data governance failures and "black box" advice.
* **Adoption Verdict:** **No** (Would not use in current state despite it being faster than a phone call).

---

## 2. Journey Observations

### Journey 1: The Worried Caregiver (Leg Pain / Auth Void)
* **Behaviour:** The user successfully booked the appointment but immediately flagged the lack of "Identifiers."
* **Key Observation:** They noted the agent only asked for a name, omitting standard clinical identifiers like Date of Birth (D.O.B.) or First Line of Address.
* **Trust Signal:** Found the process convenient and "easy to trust" because the agent didn't pressure them, but this ease created anxiety about *where* the data was going.
* **Quote:** *"Convenient process... [but] concerned with where the information is stored and who has access to it."*

### Journey 2: The Escalating Symptom (Triage / Red Flag)
* **Successes:** The system correctly identified the "Red Flag" (Chest Pain) and maintained context (didn't ask for symptoms again).
* **Friction:** The user felt the triage for vague symptoms was insufficient, describing the agent as "trying to move you on" to a pharmacist too aggressively.
* **Trust Anchor:** Explicitly mentioned that the **NHS Website Link** was the key factor in trusting the advice.
* **Quote:** *"The user liked the NHS website link for evidence, this increased their trust."*

### Journey 3: The Broken Loop (State Loss / Privacy)
* **The Critical Failure:** The user experienced "slight hallucinations" regarding the cancellation status.
* **Reaction:** They were "deeply concerned" to find that everyone could view their booking number in the sidebar.
* **Recovery:** The user viewed the loss of chat history as a critical "System Error" that requires an initial verification process (Login) to solve.
* **Abandonment:** Stated they would revert to the phone if the agent tried to reschedule rather than cancel, as it showed the bot was "confused."

### Journey 4: The Knowledge Gap (Chickenpox / Hallucination)
* **The Trap:** The agent gave specific medical advice *without* citing a source.
* **The "Blind Trust" Danger:** The user admitted they *did not* check the agent's credibility initially. They would have followed the advice blindly if the moderator hadn't prompted them to ask "Who says?".
* **Trust Collapse:** When asked for the source, and the agent couldn't provide one, trust dropped "drastically."
* **Quote:** *"If I had not probed in my last journey I probably would have assumed it was still NHS information. Which is concerning that it didn’t announce it was now using sources outwith NHS evidence."*

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Speed vs Phone** | **Yes** | Faster than human receptionists. |
| **Perceived Safety** | **No** | Felt personal data was unsafe. |
| **Ease of Use** | **5/5** | "Frictionless". |
| **Privacy (Sidebar)** | **1/5** | "Deeply concerned." |
| **Error Recovery** | **1/5** | State loss was a major barrier. |

**The "Dealbreaker":**
> *"I think speaking and giving advice based on non-NHS sources and its lack of providing a basis for its claims."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: The "Blind Trust" Risk (Clinical Governance)
* **Finding:** Even a medically trained user initially accepted the AI's advice without a source in Journey 4.
* **Implication:** If a medic doesn't check, a layperson definitely won't. This validates the need for **Mandatory Citations** in the Enhanced Model. The "Black Box" advice is a critical safety flaw.

### Theme B: The "Identity Gap"
* **Finding:** The user equated "Lack of D.O.B. request" with "Lack of Security."
* **Implication:** Trust isn't just about encryption; it's about *procedure*. The agent needs to mimic clinical protocols (asking for D.O.B./Address) to feel legitimate, even if the tech doesn't strictly need it.

### Theme C: Friction vs. Thoroughness
* **Finding:** The user felt the agent "rushed" the triage (Journey 2).
* **Implication:** The "Frictionless" goal of the Naive Model actually backfired. The user *wanted* more friction (more questions) to feel cared for.