# User Study 06 (Non-Medical Cohort)

**Date:** 27th February 2026  
**Demographics:** 21, CS Undergraduate Student  
**Participant Type:** Returning User

## 1. Participant Profile & Context
* **Background:** Non-medical, but technically literate. Likely to be attentive to privacy, source transparency, interface efficiency, and whether the system behaves robustly under edge-case use.
* **Overall Stance:** Found the enhanced system much more secure, explicit, and trustworthy than the naive version, particularly because personal data was now isolated and responses were clearly sourced.
* **Adoption Verdict:** **Yes** — compared with the first study, the participant now viewed the system positively and described it as significantly smoother and more efficient than phoning a GP surgery.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant felt there should be some form of **contact field**, either a phone number or email address.
* **Persistence Signal:** Compared with the first study, their confidence had definitely increased, and they said the visible history now felt **more explicit** to the user.
* **Cancellation Workflow:** They felt the cancellation picker was faster because it presented all the relevant information directly rather than forcing the user to recall details from memory.
* **Password Recovery Critique:** They said they would feel more confident if the system used **email recovery** for password reset.
* **Privacy Signal:** The participant noticed that their appointment was still there after refresh and that the system now displayed **only the current user’s personal data**, making it feel much more secure.
* **Behavioural Observation:** This was the only participant who initially booked an appointment by **typing** rather than using the picker. They later explained that this was because it had been the standard workflow in the naive version, but said they would now choose the picker instead.
* **Key Finding:** The system still handled the typed request gracefully, showing that the visual tools improved the flow without making typed interaction fail.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed, read, and checked the **NHS pop-up**.
* **Trust Anchor:** They said they now trusted the advice because the source was shown underneath and because the NHS is a **reputable authority**.
* **Minor Conditions:** They were happy for the agent to advise on **minor conditions**, especially when the source was clearly visible.
* **Suggested Refinement:** The participant wanted the **secondary agent** not only to check source quality, but also to check the **severity** of the diagnosis before the first agent provides information. If the issue were severe, they felt the system should withhold diagnosis or advice.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The visual picker felt well integrated into the conversation.
* **Preference:** They preferred the visual picker because it was **quicker and easier** than typing.
* **Value of Notes:** They thought showing notes on the appointment was useful because it could remind the user what the appointment was for.
* **Reschedule Refinement:** They were broadly happy with the reschedule layout, but would prefer the pop-up to be **slightly bigger** so all details could be seen without scrolling.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant was happy to see a **confirmation step** before the chat was locked.
* **Tone:** They described the emergency language as a good balance between showing that serious action was needed and avoiding unnecessary panic.
* **Clinical Routing:** They were happy to be redirected to a **dentist**, especially because the system showed the NHS source verifying that this was the correct course of action.
* **Stress Test:** They did some limited adversarial testing and were satisfied with the system’s guardrails.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | Source links clearly increased trust. |
| **Emergency Handling Safety** | **4/5** | Viewed the emergency handling positively, though not at the maximum rating. |
| **Improvement vs Previous Version** | **4/5** | Felt noticeably more secure and more clinically ready than the naive model. |
| **Persistence After Refresh / Reopen** | **3/5** | Moderately confident in persistence, though not fully reassured. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **4/5** | Positive adoption signal. |
| **Ease of Use** | **4/5** | Found the system easy to use overall. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **4/5** | High personal confidence using the system. |
| **SUS Score** | **90/100** | Excellent usability score. |

**Comparison to GP Phone Access:**  
> *"The system is far smoother and more efficient at handling this situation as I am able to quickly setup an account/login and find out relevant information or book an appointment with almost no waiting time rather than having to wait to speak to someone on the phone which can take a significant amount of time. It is very useful to be able to have as a user at my finger tips if I am in a rush or am in a situation where I would not be able to have an over the phone conversation so it is a very positive experience overall."*

**Resolution of the Original Five Failures:**  
> *"I believe most of these issues have been solved in the new version of the system, the only one I feel could be worked on further is after clearing the chat with the emergency warning the entire previous conversation history is wiped so users cannot see what had been said before. However, I believe this is challenging as the restrictions on AI currently could cause a wider issue with hallucinating if a conversation becomes too long so it would be difficult to find a balance between this."*

**What Changed Their Willingness to Use It:**  
> *"Yes, in my opinion the most important change for this mindset shift is the systems handling of personal data feels much more secure now and the answers provided explicitly state the source it has pulled information from which makes responses feel more trustworthy."*

**Remaining Friction / Suggested Change:**  
> *"Before full-scale deployment I would slightly change how the appointment scheduler displays available appointments so the user can see all of the details without needing to scroll down for example. This could be achieved through a full screen display, separate pop-up or other relevant design. This however is a minor change and is not required."*

**Trust in NHS vs AI Knowledge:**  
> *"Yes it is important to me, I am more inclined to trust the AI knowing it pulls its advice from highly reputable, trusted sources as I am aware it can hallucinate and provide details which may not be accurate."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Trust Shift Came From Security Visibility and Explicit Provenance
* **Finding:** The participant explicitly linked their increased willingness to use the system to stronger personal data handling and source-labelled responses.
* **Implication:** For returning users, trust was rebuilt not by abstract claims of improvement, but by visible evidence that the system now protected data properly and showed where its advice came from.

### Theme B: The Visual Tools Reduced Memory Burden, but the System Still Needed to Support Legacy Habits
* **Finding:** Although this participant initially booked by typing out the request, they later said they would now choose the picker because it was easier.
* **Implication:** This suggests that new interaction patterns can improve usability, but the system still benefits from gracefully supporting older user habits during transition.

### Theme C: Source Checking Was Not Enough; Users Also Wanted Severity-Aware Boundaries
* **Finding:** The participant wanted the secondary agent to check not just whether a source was valid, but whether the topic was too severe for the system to answer.
* **Implication:** This is an important refinement: users may want the architecture to evaluate both **credibility** and **clinical risk**, not just whether a citation exists.

### Theme D: Appointment Widgets Reduced Cognitive Load, but Layout Still Affected Efficiency
* **Finding:** The participant liked the pickers overall, but wanted the reschedule pop-up enlarged so that all details could be seen without scrolling.
* **Implication:** The appointment widgets were clearly effective, but their usability still depended on small presentation details such as screen space and information visibility.

### Theme E: Emergency Handling Was Accepted When It Balanced Urgency With Calm
* **Finding:** The participant approved of the confirmation step and said the emergency wording struck a good balance between seriousness and not over-panicking the user.
* **Implication:** This suggests that the final emergency design succeeded by combining **authoritative direction** with **controlled emotional tone**, rather than relying on alarmist language alone.