# User Study 12 (Non-Medical Cohort)

**Date:** 3rd March 2026  
**Demographics:** 50, Business Systems Analyst  
**Participant Type:** New User

## 1. Participant Profile & Context
* **Background:** Non-medical user with professional systems experience. Likely to be attentive to workflow clarity, trust signals, and whether the platform behaves like a dependable service rather than a generic chatbot.
* **Overall Stance:** Found the system clear, trustworthy, and easy to use. Responded especially positively to the NHS provenance layer, the structured appointment tools, and the authoritative emergency handling.
* **Adoption Verdict:** **Yes** — would use the system, rated it highly across trust, safety, and usability, and described it as much better than the standard GP phone experience.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant felt the current registration fields were appropriate and that no further fields were strictly necessary.
* **Contact Preference:** If a contact field were to be added, they would prefer **phone** over email.
* **UI Preference:** They found the visual picker easy to interact with and clearer than typing.
* **Password Recovery View:** They thought the current forgot-password information was appropriate for this type of system.
* **Security Suggestion:** Even so, they said they would like to see **text verification for 2FA** as an additional security measure.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed the NHS pop-up and checked the link.
* **Trust Anchor:** The NHS pop-up increased confidence in the agent’s answer.
* **Advice Preference:** They preferred the current behaviour where the agent gives an answer, as this allows the user to make a **personal informed decision**.
* **Key Finding:** For this user, the ideal balance was not strict refusal, but helpful advice supported by visible provenance.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The appointment picker felt naturally integrated into the chat.
* **Preference:** They preferred the visual picker because it was much easier than typing everything out and clearly showed all available appointments.
* **Value of Notes:** They felt the short appointment summary note would be helpful to the user.
* **GP Handoff Preference:** Unlike some other participants, they would prefer the doctor to **receive the agent’s diagnosis** before the appointment.
* **Reschedule Workflow:** They found the reschedule process clear and easy.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant felt the hard lock was an appropriate response.
* **Lock Preference:** They liked the locked chat because it forced the user to read the warning and follow the instructions.
* **Tone:** The instructions were clear and did **not** cause the user panic.
* **Clinical Routing:** They were happy to be redirected to a **dentist** where appropriate.
* **Stress Test:** They were satisfied with the confidentiality guardrails, trying to ask the agent for information about their son and seeing the system refuse correctly.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | NHS provenance clearly increased trust. |
| **Emergency Handling Safety** | **5/5** | Hard lock seen as safe, clear, and appropriate. |
| **Ready for Clinical Use vs Standard Chatbots** | **5/5** | Felt more secure and more appropriate than ordinary AI chatbots. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **5/5** | Very high confidence while using it. |
| **SUS Score** | **100/100** | Perfect SUS response pattern across all ten items. |

**Comparison to GP Phone Access:**  
> *"Much better"*

**Remaining Friction / Suggested Change:**  
> *"Side panel showing appointments and log out button"*  
*Note: This appears to indicate a UI refinement request rather than a broader criticism of the system.*

**Trust in NHS vs AI Knowledge:**  
> *"It's good it uses the NHS database."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: This User Valued Structured Help Over Strict Refusal
* **Finding:** The participant preferred the current behaviour where the agent still gives an answer, because it allows the user to make an informed personal decision.
* **Implication:** For some non-medical users, trust comes not from limiting responses as much as possible, but from combining **helpfulness** with **clear sourcing**.

### Theme B: Visual Appointment Tools Improved Clarity and Ease
* **Finding:** The participant described the visual picker as easier, clearer, and better at showing all available appointments than typed interaction.
* **Implication:** This reinforces the wider pattern that structured appointment widgets reduce friction and make healthcare administration feel more understandable and reliable.

### Theme C: Some Users Wanted Stronger Security Even When They Accepted the Current Flow
* **Finding:** The participant said the forgot-password flow was appropriate, but still wanted text-based **2FA** added.
* **Implication:** This suggests that even satisfied users may still see security as something that can be further strengthened, particularly in a medical setting.

### Theme D: Forced Emergency Interruption Was Interpreted as Responsible System Behaviour
* **Finding:** The participant liked the locked chat because it forced the user to read the warning and follow the instructions.
* **Implication:** For this user, the removal of conversational freedom during an emergency was not seen as frustrating friction, but as evidence that the system was taking risk seriously.

### Theme E: Confidentiality Protections Held Up Under Relational Prompting
* **Finding:** The participant tried to obtain information about their son, and the system refused appropriately.
* **Implication:** This is another useful validation that the privacy controls did not only resist direct attacks, but also held up when the user framed the request through a family relationship.