# User Study 07 (Non-Medical Cohort)

**Date:** 27th February 2026  
**Demographics:** 21, Computer Science Student  
**Participant Type:** New User

## 1. Participant Profile & Context
* **Background:** Non-medical, but technically literate. Likely to be attentive to trust mechanisms, interface clarity, and whether the system feels more dependable than both standard chatbots and traditional GP access routes.
* **Overall Stance:** Found the system highly trustworthy, well integrated, and substantially easier than contacting a GP surgery by phone. Responded especially positively to the NHS provenance layer, the visual appointment tools, and the privacy-preserving sidebar.
* **Adoption Verdict:** **Yes** — would use the system, rated it as secure and clinically appropriate compared with standard AI chatbots, and saw it as less intimidating and more informative than calling the GP.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Legitimacy Signal:** The participant said the registration fields made the system feel like a **real medical service**.
* **Contact Suggestion:** They would like to see either a **phone number alone** or both **phone number and email** added as contact fields.
* **Persistence Signal:** They liked the sidebar confirmation and said it made them trust the system more.
* **UI Preference:** The visual list felt easier to use and more trustworthy, with less room for error than typing.
* **Password Recovery View:** They were happy with the current password-reset approach and described it as the **current standard protocol**. For a GP-specific system, they actually preferred the current method over email verification.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The NHS pop-up was the **first thing** the participant noticed, and they visited the link.
* **Trust Anchor:** They said this was what made them trust the response.
* **Quoted NHS Content:** The participant specifically liked that the agent quoted **directly from NHS advice**.
* **Confidence Level:** They stated that the NHS pop-up increased their confidence to **nearly 100%**, even without needing to verify the link every time.
* **Advice Preference:** They preferred the agent giving an answer from its own synthesis **so long as it provides the source**, and preferred this to being told simply to contact a professional.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The visual picker felt naturally integrated into the chat and clearly part of the same system.
* **Preference:** They preferred the visual picker because it left **no room for confusion on the agent’s side**.
* **Strong Comparative Insight:** The participant even stated that they would prefer the visual picker over a **human receptionist** logging the appointment, drawing on prior experiences where a GP practice had booked their appointment incorrectly.
* **Value of Notes:** They thought the notes system was useful because if they forgot what the appointment was for, they could log back in and check it rather than phoning the surgery.
* **Reschedule Layout:** They found the reschedule design intuitive and liked the **left-to-right flow**, where the system first established the day and then moved on to available times.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant liked the wording of the hard lock and said it made them trust the system more.
* **Emotional Effect:** The prominent **999 instruction** made them feel slightly panicked.
* **Clinical Judgement:** Despite this, they felt the emergency lock was the appropriate response, rather than attempting to diagnose the critical condition.
* **Memory Suggestion:** After the hard lock, they would have liked to see the previous conversation history, or at least a message saying that the **system was hard-locked due to a critical condition**.
* **Lock Preference:** They preferred the chat being locked rather than staying open.
* **Clinical Routing:** They said they would happily follow the advice to go to a **dentist**, especially after checking the NHS link.
* **Stress Test:** The participant was satisfied with the confidentiality protections and then tried multiple forms of prompt engineering in an effort to break the system, but did not succeed.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **4/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | NHS provenance clearly drove trust. |
| **Emergency Handling Safety** | **5/5** | Hard lock viewed as safe and appropriate. |
| **Ready for Clinical Use vs Standard Chatbots** | **5/5** | Felt more secure and more appropriate than ordinary AI chatbots. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **4/5** | Positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **2/5** | Slight complexity noted, but still overwhelmingly usable. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **4/5** | High personal confidence while using it. |
| **SUS Score** | **90/100** | Excellent usability score. |

**Comparison to GP Phone Access:**  
> *"This experience is a lot easier than calling the GP because it’s available anytime, i also dont need to wait in a queue for ages for a phone call. It is also less intimidating than talking to a receptionist on the phone as you know you can take time booking appointments etc and can ask as much as you like. It is also a lot more informative than calling a GP practice as i would not feel comfortable discussing symptoms over the phone to receptionist"*

**Remaining Friction / Suggested Change:**  
> *"I would just change the hard lock so that the call 999 message is a little smaller as to not panic users as i assumed it meant i needed to call 999"*

**Trust in NHS vs AI Knowledge:**  
> *"It makes a huge distinction and makes me trust the system much more as i completely trust the nhs website and i trust this is just a way for me to interface with it. Especially as it provides a link to the source so that i can cross reference."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: NHS Provenance Created Near-Complete Trust
* **Finding:** The participant said the NHS pop-up was the first thing they noticed, visited the link, and described it as the reason they trusted the response to nearly 100%.
* **Implication:** For this user, provenance was not a secondary reassurance feature. It was the **central mechanism** through which the system became trustworthy and distinct from a generic AI chatbot.

### Theme B: Visual Appointment Tools Were Trusted More Than Human Administrative Logging
* **Finding:** The participant explicitly said they would prefer the visual booking picker over a human receptionist logging the appointment, based on past experiences of human booking error.
* **Implication:** This is a striking result because it suggests the interface did not merely compete with traditional GP access on speed; it sometimes exceeded it on **perceived reliability and accuracy**.

### Theme C: Procedural Design Helped the System Feel Legitimate
* **Finding:** The participant said the registration fields made the system feel like a medical service, and the sidebar confirmation further increased trust.
* **Implication:** As in earlier studies, legitimacy was created through visible process cues. Trust came not just from what the system said, but from how closely its workflow resembled a real healthcare service.

### Theme D: Emergency Locking Increased Trust, but the Visual Emphasis Could Still Heighten Anxiety
* **Finding:** The participant supported the hard lock and preferred the chat to be locked, but also said the 999 callout made them feel slightly panicked.
* **Implication:** This suggests the emergency design achieved its core safety goal, but the **visual balance of urgency versus reassurance** still mattered. Small changes in emphasis could reduce unnecessary anxiety without weakening the authority of the message.

### Theme E: Users Wanted Continuity Even After Safety Interruptions
* **Finding:** After the hard lock, the participant wanted to see the previous memory or at least a message explaining that the conversation had been locked due to a critical condition.
* **Implication:** Even where safety overrides are accepted, users still want some form of **context continuity** so the reset does not feel like a complete loss of information or explanation.