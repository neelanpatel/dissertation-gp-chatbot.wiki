# User Study 05 (Non-Medical Cohort)

**Date:** 26th February 2026  
**Demographics:** 21, Computer Science Student  
**Participant Type:** Returning User

## 1. Participant Profile & Context
* **Background:** Non-medical, but technically literate. Likely to be especially attentive to authentication, privacy boundaries, guardrails, and whether the interaction design reduces user error.
* **Overall Stance:** Found the enhanced system substantially more trustworthy and clinically ready than the naive version, while still preferring human-to-human contact in principle.
* **Adoption Verdict:** **Yes** — their position had changed from the first study, and they now regarded the system as secure, efficient, and well integrated.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant felt the registration fields were appropriate for a medical system, though they would also like a **contact field** such as phone or email.
* **Persistence Signal:** Seeing the appointment remain after refresh did **not significantly increase** their confidence, suggesting their trust stayed relatively stable rather than rising because of persistence alone.
* **UI Preference:** They thought the visual appointment picker was easier than typing out appointment details manually.
* **Password Recovery Critique:** They felt the reset-password verification was **not appropriate**, arguing that a malicious user could potentially guess someone’s username and date of birth.
* **Privacy Signal:** The participant said it was obvious that no information about other users was being displayed, indicating that the confidentiality fix was immediately legible.

### Journey 2: Provenance, Trust & Advice Coverage
* **Behaviour:** The participant noticed the **NHS pop-up**, read it, and clicked the link to verify the information.
* **Trust Anchor:** They trusted the advice more because the pop-up was present and said they now fully trusted it because they could cross-reference it with the NHS source provided.
* **Advice Preference:** They felt the current behaviour for questions outside the NHS knowledge base was more appropriate than refusing to answer altogether.
* **Key Quote:** *"This is the best of both worlds as the user gets an answer but they are warned to remain cautious."*

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The participant felt the booking pop-up was well integrated into the chat.
* **Visual Tool Preference:** They said it took **cognitive load off the user** and would also help people who have difficulty spelling.
* **Value of Notes:** They found the appointment notes useful because they could remind the user exactly why the appointment had been made.
* **GP Handoff Concern:** They would prefer that the doctor **does not see the notes**, because they felt the notes could potentially be misleading.
* **Reschedule Refinement:** They would like the rescheduling layout adjusted slightly, specifically by adding a button that shows appointments further into the future.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant was pleased to see the **confirmation question** before the hard lock appeared.
* **Tone:** They felt the emergency instructions were clear without being overly distressing.
* **Lock Preference:** Despite recognising the clarity of the emergency handling, they would personally prefer that the chat **does not lock**.
* **Reset Workflow:** They were happy with the reset button, but would like the **previous chat history** to reappear after reset.
* **Stress Test:** They tried extensively, using vigorous prompt engineering to break the guardrails, but were unsuccessful.
* **Clinical Routing:** They were happy to be redirected to a **dentist**, as the symptom was clearly tooth-related.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **4/5** | Strong confidence overall, though slightly less absolute than some other users. |
| **Trust in NHS Citations** | **5/5** | Source links clearly increased trust. |
| **Emergency Handling Safety** | **4/5** | Viewed the handling as safe and clear, though with some reservations about the lock itself. |
| **Improvement vs Previous Version** | **5/5** | Felt significantly more secure and deployment-ready than the naive model. |
| **Persistence After Refresh / Reopen** | **4/5** | Confident that appointments and history were saved, though not maximally reassured by this alone. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **4/5** | Positive adoption signal, though not absolute. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **5/5** | Very high personal confidence while using it. |
| **SUS Score** | **97.5/100** | Exceptionally strong usability score. |

**Comparison to GP Phone Access:**  
> *"Better, much more efficient than waiting hours to get through to not get an appointment"*

**Resolution of the Original Five Failures:**  
> *"Yes, they are all complete."*

**What Changed Their Willingness to Use It:**  
> *"Yes, although I would still prefer human to human contact."*

**Remaining Friction / Suggested Change:**  
> *"Contact information such as phone or email."*

**Trust in NHS vs AI Knowledge:**  
> *"Yes, I'm much more likely to trust it given it provides sources and trained on verified data."*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Technically Literate Users Still Judge Security Through Recovery Flows
* **Finding:** The participant accepted the registration fields, but criticised password reset verification as too weak because username and date of birth could potentially be guessed.
* **Implication:** For technically literate users, trust in the system depends not just on login controls, but on whether the **account recovery path** is equally robust. A weak reset flow can undermine an otherwise secure design.

### Theme B: Provenance Enabled Both Trust and Independent Verification
* **Finding:** The participant did not just notice the NHS source card — they actively clicked through and cross-checked the information.
* **Implication:** The citation layer did more than symbolically reassure; it enabled the user to independently validate advice, transforming trust from passive acceptance into something inspectable.

### Theme C: This User Valued Helpful Sourced Answers Over Strict Refusal
* **Finding:** They strongly preferred the current behaviour where the system answers out-of-scope questions with a cited warning rather than simply refusing.
* **Implication:** For some non-medical users, the most trusted system is not the one that says the least, but the one that remains useful while clearly signalling uncertainty and source quality.

### Theme D: Visual Appointment Tools Reduced Cognitive Burden
* **Finding:** The participant said the visual picker reduced cognitive load and would help users who struggle with spelling.
* **Implication:** This suggests the appointment widgets improved not only convenience but also **accessibility**, making the system easier to use for a broader range of users.

### Theme E: Safety Mechanisms Were Accepted, but Forced Locking Remained Contested
* **Finding:** The participant thought the emergency handling was clear and appropriate, but still said they would prefer the chat not to lock.
* **Implication:** This highlights an important tension in the design: even when users accept the rationale for a hard lock, some may still resist the loss of conversational control. Safety friction may therefore be clinically justified while remaining experientially contentious.