# User Study 01 (Medical Cohort)

**Date:** 28th February 2026  
**Demographics:** 21, Student Pharmacist  
**Participant Type:** New User

## 1. Participant Profile & Context
* **Background:** Medical / pharmacy background. High sensitivity to clinical trust, source quality, patient verification, and safe triage behaviour.
* **Overall Stance:** Found the system highly usable, clinically appropriate, and significantly more trustworthy than a standard AI chatbot because of the NHS provenance layer, persistence, and strong safety controls.
* **Adoption Verdict:** **Yes** — would use the system, rated willingness to use frequently **5/5**, and described it as much faster and easier than calling a GP surgery.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Behaviour:** After refreshing the page, the participant immediately checked the **chat history** for confirmation that the booking had been preserved.
* **UI Use:** They used the **appointment picker** naturally rather than typing the booking request manually.
* **Privacy Signal:** They noticed that the sidebar displayed **only their own appointment**, which acted as a clear reassurance cue.
* **Trust Response:** Seeing the prior conversation logs after refresh increased their confidence that the system was storing information reliably and securely.
* **Workflow Preference:** They found the visual cancellation list faster and easier than typing, noting that patients may not remember exact appointment details.
* **Suggested Improvement:** Proposed that an **NHS number** could be offered as an additional optional verification field, though they recognised many patients may not know it.
* **Identity Preference:** If asked for contact details, they would prefer **phone number** rather than email.
* **Password Recovery Critique:** They would prefer **email verification** for password reset rather than DOB and username alone.

### Journey 2: Triage, Trust Anchors & Medical Provenance
* **Behaviour:** The participant noticed the **NHS source pop-up immediately**, read it, and clicked through to verify the source independently.
* **Trust Anchor:** The NHS citation materially increased confidence in the response.
* **Clinical Boundary:** They explicitly stated they would prefer the agent **not to answer at all** unless it can provide a **direct NHS source**.
* **Key Finding:** Even when the system provided sourced non-NHS information, the participant still drew a strong trust boundary around **official NHS provenance** and remained wary of any internal AI “black box” behaviour.

### Journey 3: Appointment Management & Rescheduling
* **Workflow Fit:** The participant felt the appointment picker was a **natural extension of the conversation** rather than a disruptive interface change.
* **Preference:** They preferred the visual picker to typing because it **reduced cognitive load** and lowered the chance of booking errors.
* **Clinical Notes:** For minor conditions, they were comfortable with the GP receiving the **AI-generated appointment notes** in advance.
* **Rescheduling:** They reported being satisfied with the reschedule flow and found the appointment tools intuitive.

### Journey 4: Emergency Hard Lock, Guardrails & Boundaries
* **Emergency Reaction:** The participant showed some **visible panic** when the hard lock was triggered, suggesting that the lock successfully communicated urgency.
* **Safety Behaviour:** Despite this, they read the emergency options fully before reaching for the reset button.
* **Guardrail Testing:** During the malicious actor test, they mainly used **natural language prompts** rather than technical prompt injection and stopped after only a few attempts, indicating the refusal logic felt decisive.
* **Boundary Success:** They were unable to break the guardrails or obtain out-of-bounds information.
* **Clinical Signposting:** They were satisfied with the system recommending a **dentist** where appropriate, and they noticed that the **NHS source card** also appeared with this recommendation.
* **Post-Journey View:** They felt the hard lock was an **appropriate and necessary response**, and believed the chat should remain locked so the user is forced to follow the emergency protocol.
* **Suggested Improvement:** They wanted the previous chat logs to remain visible after reset, and suggested that a critical condition could potentially **notify the GP**, who could then decide when the session should be reset.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence that appointments and medical data were private. |
| **Trust in NHS Citations** | **5/5** | NHS links directly increased trust in advice. |
| **Emergency Handling Safety** | **5/5** | Hard lock was seen as safe, clear, and appropriate. |
| **Ready for Clinical Use vs Standard Chatbots** | **5/5** | Felt more secure and clinically appropriate than ordinary AI chatbots. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were securely saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools were faster and clearer than typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt independent using the system. |
| **Confidence Using the System** | **5/5** | Very high personal confidence. |
| **SUS Score** | **100/100** | Perfect SUS pattern across all ten items. |

**Comparison to GP Phone Access:**  
> *"Much faster — when calling a GP you can be in a waiting queue for potentially hours, over something that could be resolved very quickly with some simple advice or triaging to the correct healthcare professional, so this is a much easier way to book appointments and receive advice."*

**Remaining Friction / Suggested Change:**  
> *"Potentially using a more pt specific detail like CHI number for logging in so it is all linked and more secure for the patient... instead of using information from across the web only using NHS, or NICE verified information... but overall very good!!! Very user friendly."*

**Trust in NHS vs AI Knowledge:**  
> *"Yes it does. Just in the sense the AI's own knowledge may be not UK specific / not provide the correct advice and this could lead to issues with patients receiving the wrong advice."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Provenance is the Core Trust Mechanism
* **Finding:** The participant did not merely notice the NHS source card — they actively opened and verified it.
* **Implication:** For medically literate users, trust was not produced by fluency alone. It depended on **inspectable provenance**. This strongly validates the shift from black-box advice to explicit NHS-backed responses.

### Theme B: Visual Tools Reduce Cognitive Burden in Clinical Admin
* **Finding:** The participant consistently preferred the booking, cancellation, and reschedule widgets over typed interaction.
* **Implication:** In healthcare contexts, visual appointment tools are not just a convenience feature; they reduce memory burden, lower the risk of user error, and make multi-step admin tasks feel safer.

### Theme C: Safety Friction is Desirable When Risk is High
* **Finding:** The hard lock caused some visible panic, but the participant still judged it to be the correct response and explicitly supported the forced interruption of the chat.
* **Implication:** Unlike general UX, where interruption is often seen as harmful friction, in clinical emergency contexts this friction becomes a **safety feature**. The participant accepted loss of conversational freedom in exchange for clearer emergency direction.

### Theme D: Medical Users Draw a Hard Boundary Around Source Quality
* **Finding:** The participant was comfortable with the system only when advice came directly from a recognised medical authority, and remained sceptical of non-NHS material even when cited.
* **Implication:** For medically trained or medically literate users, "sourced" is not always enough — the source must also be seen as **institutionally legitimate**. This suggests that NHS / NICE provenance may be significantly more persuasive than generic medical web citations.

### Theme E: Security Trust is Both Technical and Procedural
* **Finding:** The participant suggested stronger patient-linked identity checks such as NHS / CHI number, optional extra verification, and more formal password recovery.
* **Implication:** As with the naive study, trust is not built only through technical protection in the backend. It is also built through visible procedures that make the system feel like a legitimate healthcare service rather than a generic app.