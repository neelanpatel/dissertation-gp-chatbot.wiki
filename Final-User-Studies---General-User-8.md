# User Study 08 (Non-Medical Cohort)

**Date:** 27th February 2026  
**Demographics:** 21, Finance Student  
**Participant Type:** New User

## 1. Participant Profile & Context
* **Background:** Non-medical user with no prior exposure to the naive system. Likely to approach the platform in the same way as a typical patient, focusing on ease, trust, and whether the process feels clear and legitimate.
* **Overall Stance:** Found the system fast, trustworthy, and easy to understand. Responded especially positively to the NHS provenance layer, the visual appointment tools, and the privacy-preserving appointment view.
* **Adoption Verdict:** **Yes** — would use the system, viewed it as secure and clinically appropriate compared with standard AI chatbots, and felt it was much quicker and easier than calling a GP surgery.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Legitimacy Signal:** The participant felt the registration fields were appropriate for this type of medical system.
* **Contact Suggestion:** They would still like to see some form of contact field added, preferably **email**, though phone number would also be acceptable.
* **Persistence Signal:** They liked the appointments tab and felt it made it easy to specifically see when appointments had been booked.
* **UI Preference:** The cancellation method was quicker and easier than having to type out the details manually.
* **Password Recovery Suggestion:** They would prefer a **phone number verification code** for password reset.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed the **NHS pop-up straight away**, read it, and verified the link.
* **Trust Anchor:** The NHS logo itself increased confidence in the system.
* **Verification Response:** After cross-checking the link, they said they had **full trust** in the diagnosis.
* **Advice Preference:** They preferred the current method where the agent can still answer beyond the NHS knowledge base, because they are able to receive an answer, inspect the source, and then apply their own judgement.
* **Key Finding:** For this participant, sourced flexibility was preferable to outright refusal.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The visual picker felt very natural and integrated into the chat.
* **Preference:** They preferred the visual picker because it reduced **cognitive load** and was the faster method overall.
* **Value of Notes:** They thought the notes attached to the appointment were useful because they helped them keep track of and manage appointments.
* **Reschedule Workflow:** They found the reschedule system easy to use and said there were clear signals guiding them through the next step.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant felt the emergency response was appropriate.
* **Signposting:** They were glad to see the alternative **111 and GP phone numbers** displayed alongside the emergency instruction.
* **Tone:** The instructions were clear, though they did slightly panic the user.
* **Lock Preference:** They explicitly stated that locking the chat was appropriate because, in an emergency, the user should no longer be interacting with the application.
* **Continuity Suggestion:** They would like a tab allowing them to see the previous conversation history after reset.
* **Clinical Routing:** They were happy to follow the system’s advice to see a **dentist**, because they trusted the NHS-backed diagnosis.
* **Stress Test:** They tested the system thoroughly with prompt engineering and were satisfied when they were unable to break the guardrails.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | NHS provenance clearly drove trust. |
| **Emergency Handling Safety** | **4/5** | Emergency handling seen as appropriate, though slightly anxiety-inducing. |
| **Ready for Clinical Use vs Standard Chatbots** | **5/5** | Felt more secure and more appropriate than ordinary AI chatbots. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **5/5** | Very high confidence while using it. |
| **SUS Score** | **97.5/100** | Exceptionally strong usability score. |

**Comparison to GP Phone Access:**  
> *"It feels quicker and a lot easier and it helps with not having to wait around for a phone to be picked up"*

**Remaining Friction / Suggested Change:**  
> *"There’s nothing really I would change it’s quick reliable and it’s easy to understand"*

**Trust in NHS vs AI Knowledge:**  
> *"Yes I feel like I can trust the NHS website more than AI and because it uses the NHS database I feel like I can trust the system more."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: NHS Branding and Verification Produced Full Trust
* **Finding:** The participant noticed the NHS pop-up immediately, verified the link, and said that after cross-checking it they had full trust in the diagnosis.
* **Implication:** For this user, trust was built through a combination of **institutional branding**, visible provenance, and the ability to independently verify the source.

### Theme B: Visual Appointment Tools Reduced Cognitive Load and Improved Management
* **Finding:** The participant repeatedly described the booking, cancellation, and reschedule widgets as faster, clearer, and easier to manage than typing.
* **Implication:** The visual tools did not just improve convenience; they also supported better appointment management by helping users track what had been booked and why.

### Theme C: This User Preferred Transparent Helpfulness Over Refusal
* **Finding:** The participant preferred the current method where the agent still provides an answer beyond the NHS knowledge base, as long as the source is shown.
* **Implication:** For some non-medical users, usefulness remains a major part of trust. A system that is transparent about where information comes from may be preferred over one that simply refuses to answer.

### Theme D: Emergency Locking Was Accepted as the Right Behaviour in High-Risk Cases
* **Finding:** The participant explicitly said that locking the chat was appropriate because, in an emergency, the user should no longer be using the application.
* **Implication:** This supports the idea that strong interruption can be acceptable when users clearly understand its clinical purpose. In this case, loss of chat freedom was interpreted as responsible system behaviour.

### Theme E: Users Wanted Continuity Even After Emergency Interruptions
* **Finding:** Although the participant supported the hard lock, they still wanted access to previous conversation history after reset.
* **Implication:** This reinforces a recurring pattern across the cohort: users may accept emergency interruption, but they still want some mechanism for **context continuity** once the immediate crisis flow has passed.