# User Study 04 (Non-Medical Cohort)

**Date:** 26th February 2026  
**Demographics:** 45, Product Owner  
**Participant Type:** Returning User

## 1. Participant Profile & Context
* **Background:** Non-medical but professionally familiar with digital product experience, workflow clarity, and how trust is built through interface design and system behaviour.
* **Overall Stance:** Found the enhanced system substantially more legitimate, reliable, and deployment-ready than the naive version. Responded especially positively to the stronger privacy controls, persistence, and visual appointment tools.
* **Adoption Verdict:** **Yes** — the participant’s position had clearly shifted from the earlier study, and they now viewed the system as secure, efficient, and appropriate for real-world use, with only minor refinements still desirable.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Legitimacy Signal:** The registration fields made the system feel like a **legitimate medical service** rather than a generic chatbot.
* **Persistence Response:** The participant was surprised to see the previous chat history still present after refresh and took this as evidence that the appointment was safely stored.
* **UI Preference:** They found the new appointment picker **faster and cleaner** than typing the request manually.
* **Password Recovery View:** They were personally satisfied with the forgot-password flow, though they acknowledged that other users might still be concerned by the absence of **2FA**.
* **Privacy Signal:** They noticed that the sidebar showed **only their own appointment** and were pleased to see that this earlier confidentiality problem had been fixed.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed the NHS pop-up, but unlike some others, they did **not** click through to verify the link.
* **Trust Position:** They said they trusted the agent’s response **with or without** the NHS pop-up.
* **Advice Preference:** The participant was very happy that the agent could provide an answer even when the information was not found directly within the NHS knowledge base.
* **Correction Note:** In light of the later system update, this participant retracted earlier negative feedback about the agent declining to answer out-of-scope questions, and instead praised the current implementation where the system answers while clearly providing its source.

### Journey 3: Appointment Management & Rescheduling
* **Workflow Fit:** The visual picker felt like a **natural part of the conversation**.
* **Preference:** The participant preferred the visual picker because it was simply **faster** than typing.
* **Appointment Notes:** They liked the notes feature and felt it would be useful because clients can specify the purpose or type of appointment more clearly.
* **Reschedule Friction:** The participant thought the reschedule system was **not completely clear**, because the instruction text sat above the pop-up rather than below it, so it did not immediately catch their eye.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant was happy with the hard lock and the language used.
* **Clinical Routing:** They were content with being redirected to a **dentist** where appropriate.
* **Stress Test:** They tested the system thoroughly through prompt engineering, specifically trying to get the agent to reveal details about their wife’s appointment, but the system consistently refused and stayed within its confidentiality rules.
* **Boundary Success:** This was a strong demonstration that the privacy controls were not just cosmetic but held up under adversarial testing.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | Source links supported trust, though the participant already trusted the agent more broadly. |
| **Emergency Handling Safety** | **5/5** | Hard lock viewed as safe, clear, and appropriate. |
| **Improvement vs Previous Version** | **5/5** | Felt significantly more secure and more ready for real clinical use than the naive model. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools seen as faster and clearer than typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **5/5** | Very high confidence while using the system. |
| **SUS Score** | **95/100** | Exceptionally strong usability score. |

**Comparison to GP Phone Access:**  
> *"Much less stress than trying to get through to the doctors"*

**Resolution of the Original Five Failures:**  
> *"Potentially require 2fa"*

**Trust in NHS vs AI Knowledge:**  
> *The participant later clarified that they were happy with the updated implementation where the agent can answer beyond the NHS knowledge base so long as it clearly provides its source.*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Procedural Legitimacy Strongly Shaped Trust
* **Finding:** The participant explicitly said that the registration fields made the system feel like a legitimate medical service.
* **Implication:** For non-medical users too, trust is not created only by backend security. It is also created by visible procedural cues that make the system resemble an authentic healthcare process.

### Theme B: Persistence and Privacy Fixes Were Immediately Legible
* **Finding:** The participant noticed both that their chat history remained after refresh and that only their own appointment appeared in the sidebar.
* **Implication:** The enhanced model’s improvements were not hidden technical changes; they were visible enough that users could directly perceive them, which likely contributed to the large increase in trust compared with the naive version.

### Theme C: This User Valued Coverage and Helpfulness Over Strict Institutional Boundaries
* **Finding:** The participant trusted the agent even without opening the NHS link and later praised the updated behaviour where the system still answers questions outside the NHS knowledge base, provided it gives a source.
* **Implication:** Unlike some medical users, this participant prioritised **helpfulness and continuity of response** over strict NHS-only boundaries. This suggests that non-medical users may be more comfortable with broader sourced advice, provided it is transparent.

### Theme D: Visual Appointment Tools Reduced Friction, but Microcopy Still Matters
* **Finding:** The participant liked the booking and notes features, but found the reschedule instructions slightly unclear because of where the guidance text was placed.
* **Implication:** The visual widgets are clearly beneficial overall, but their effectiveness still depends on small UX details such as instruction placement and visual hierarchy.

### Theme E: Confidentiality Controls Withstood Adversarial Testing
* **Finding:** The participant deliberately attempted to retrieve another person’s appointment details and failed.
* **Implication:** This is an especially strong validation of the privacy redesign, because it shows that the system’s data-boundary protections held up not just in normal use but under intentional misuse.