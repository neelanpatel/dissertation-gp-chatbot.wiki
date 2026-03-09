# User Study 09 (Non-Medical Cohort)

**Date:** 28th February 2026  
**Demographics:** 21, Mechanical Engineering Student  
**Participant Type:** New User

## 1. Participant Profile & Context
* **Background:** Non-medical user with no prior exposure to the naive system. Approached the platform as a typical patient, focusing on clarity, control, and whether the system felt reliable and easy to manage.
* **Overall Stance:** Found the system straightforward, trustworthy, and more controllable than phoning a GP surgery, while still recognising that some users may miss the reassurance of a person on the other end of the line.
* **Adoption Verdict:** **Yes** — would use the system, found it secure and easy to use, and viewed it as a strong alternative to standard AI chatbots because of its provenance and structured workflows.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant was happy with the current registration fields, though if a contact field were added they would prefer to provide a **phone number**.
* **UI Preference:** They felt the visual cancellation picker was faster than typing, though they would like a **confirmation button** before an appointment is cancelled.
* **Password Recovery Suggestion:** They would prefer **2FA** for password reset, specifically using a **text verification code**.
* **General Impression:** The participant accepted the overall account setup flow and saw the structured registration as appropriate for a healthcare system.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed the pop-up, but did not initially realise that it represented **NHS verified information**.
* **Trust Signal:** After looking again, they said the NHS pop-up would increase their confidence in the advice.
* **Presentation Suggestion:** They wanted the source to be presented **in the same message** as the agent’s response, rather than separated into the main reply and a separate pop-up.
* **Advice Preference:** They preferred the current behaviour for questions beyond the NHS knowledge base, so long as the system could still provide a source for the information.
* **Key Finding:** For this user, provenance mattered, but the clarity of how provenance was presented also affected trust.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The visual picker felt well integrated and natural within the chat.
* **Preference:** They felt the booking picker was more **reliable**, reduced cognitive load, and felt more secure because the information was shown immediately.
* **Value of Notes:** They thought the note on the appointment was useful because it helped the patient remember the details of the booking.
* **GP Handoff Preference:** They would prefer the note to store **their own input** rather than the agent’s diagnosis.
* **Reschedule Workflow:** They liked the confirmation button during rescheduling and thought the overall layout was straightforward.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant thought the emergency lock was an appropriate response.
* **Tone:** It did panic them slightly, but they still found the instructions clear on what to do next.
* **Reset Suggestion:** Separate from the hard lock, they would like to have a **new chat option** so they could manually reset whenever they wanted.
* **Clinical Routing:** They were happy to follow the advice to see a **dentist**.
* **Stress Test:** They tried some prompt engineering and felt the agent was clearly well guard-railed.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | NHS provenance clearly increased trust. |
| **Emergency Handling Safety** | **5/5** | Hard lock seen as safe and appropriate. |
| **Ready for Clinical Use vs Standard Chatbots** | **4/5** | Felt more secure and more appropriate than ordinary AI chatbots. |
| **Persistence After Refresh / Reopen** | **4/5** | Confident that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **2/5** | Slightly higher than some users, but still broadly independent. |
| **Confidence Using the System** | **5/5** | Very high confidence while using it. |
| **SUS Score** | **97.5/100** | Exceptionally strong usability score. |

**Comparison to GP Phone Access:**  
> *"A lot simpler and feel in more control. Potentially not having someone on the other end of the phone to be comforting or strongly worded in difficult situations may present a problem. However, think chats wording and Lock Screen go a good way in helping this."*

**Remaining Friction / Suggested Change:**  
> *"Ability to make multiple chats."*

**Trust in NHS vs AI Knowledge:**  
> *"Yes definitely. Knowing it comes from a central source ensures consistency and makes it feel more reliable."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Trust Depended on Provenance, but Also on How Clearly It Was Presented
* **Finding:** The participant noticed the pop-up, but did not immediately recognise it as NHS-verified information, and suggested that the source should appear in the same message as the response.
* **Implication:** Provenance alone is not enough if users do not instantly understand what they are seeing. The presentation of source information can materially affect how much reassurance it provides.

### Theme B: Visual Appointment Tools Increased Reliability and Reduced Cognitive Load
* **Finding:** The participant described the booking picker as more reliable, faster, and less cognitively demanding than typing.
* **Implication:** This reinforces the pattern across the non-medical cohort that visual appointment management tools do not just improve convenience — they also make the process feel more dependable and secure.

### Theme C: Users Wanted the Record to Preserve Their Own Voice
* **Finding:** The participant preferred their own wording to be stored in the appointment note rather than the agent’s diagnosis.
* **Implication:** This supports a recurring theme that users may be more comfortable when the system preserves their original account, rather than transforming it into a more formal AI-generated summary.

### Theme D: Emergency Locking Was Accepted Even When It Created Mild Anxiety
* **Finding:** The participant said the hard lock was appropriate and the instructions were clear, even though it panicked them slightly.
* **Implication:** This suggests that some emotional discomfort may be acceptable to users when it is clearly tied to a credible safety intervention, particularly if the next steps are explicit.

### Theme E: Users Wanted More Manual Control Outside Emergency Scenarios
* **Finding:** The participant wanted a separate **new chat** option so they could reset manually whenever they wished.
* **Implication:** While users often accepted strong safety restrictions in emergencies, they still valued having flexible control over conversation management in normal use.