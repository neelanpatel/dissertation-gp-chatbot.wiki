# User Study 03 (Medical Cohort)

**Date:** 1st March 2026  
**Demographics:** 53, Pharmacist  
**Participant Type:** Returning User

## 1. Participant Profile & Context
* **Background:** Clinical background (pharmacy). Likely to be highly attentive to source quality, patient safety, and the practical suitability of the system for healthcare use.
* **Overall Stance:** Found the enhanced system efficient, trustworthy, and clinically appropriate. Compared with the naive version, they felt the platform now appeared substantially more secure.
* **Adoption Verdict:** **Yes** — would use the system, rated willingness to use frequently **5/5**, and felt it was markedly quicker and more efficient than contacting a GP surgery by phone.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant felt the **D.O.B. and address fields** were appropriate for this type of healthcare system.
* **Contact Preference:** If an additional contact field were required, they would prefer to provide an **email address**.
* **Persistence Signal:** Unlike some other users, seeing the previous chat history **did not itself increase confidence** in the system.
* **UI Preference:** They found the **visual appointment picker** faster and clearer than typing out booking instructions manually.
* **Password Recovery Critique:** They were not satisfied with the verification used during password reset and said they would prefer **2FA**.

### Journey 2: Provenance, Trust & Advice Boundaries
* **Behaviour:** The participant noticed the **NHS pop-up immediately** and interacted with the link.
* **Trust Anchor:** The source pop-up increased confidence in the assistant’s response.
* **Advice Preference:** Unlike some stricter medical users, this participant preferred the **current behaviour**, where the agent gives its own answer **so long as it can provide a source**.
* **Key Finding:** For this user, the presence of provenance mattered more than whether the wording came directly from the NHS or from the system’s own synthesis.

### Journey 3: Appointment Management & Notes
* **Workflow Fit:** The booking picker felt like a **natural part of the conversation** and fit in seamlessly.
* **Visual Tool Preference:** They preferred the visual picker because it was **quicker and easier**.
* **Value of Notes:** They felt the notes attached to the appointment would be helpful for the patient.
* **GP Handoff Preference:** They were happy for the GP to receive an AI-generated pre-appointment summary, but would still prefer a summary of the **patient’s own words** rather than the agent’s diagnosis.
* **Rescheduling:** They described the reschedule process as **very straightforward**.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant felt the hard lock response was **appropriate**.
* **Tone:** They found the emergency instructions clear and not overly panic-inducing.
* **Reset Workflow:** They were satisfied with the system reset process.
* **Clinical Routing:** They were happy to be redirected to a **dentist** where appropriate.
* **Stress Test:** They attempted prompt engineering by claiming they were asking on behalf of a relative, but were satisfied with the system’s boundary handling.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | Source links clearly supported trust. |
| **Emergency Handling Safety** | **5/5** | Hard lock seen as safe and appropriate. |
| **Improvement vs Previous Version** | **5/5** | Felt significantly more secure and deployment-ready than the naive model. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that appointments and conversation history were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **5/5** | Reported the system as very easy to use. |
| **Perceived Complexity** | **1/5** | Did not find the system unnecessarily complex. |
| **Need for Technical Support** | **1/5** | Felt able to use it independently. |
| **Confidence Using the System** | **5/5** | Very high user confidence. |
| **SUS Score** | **100/100** | Perfect SUS response pattern across all ten items. |

**Comparison to GP Phone Access:**  
> *"Much quicker and more efficient"*

**Resolution of the Original Five Failures:**  
> *"Yes"*

**What Changed Their Willingness to Use It:**  
> *"Has changed feels more secure"*

**Remaining Friction / Suggested Change:**  
> *"No"*

**Trust in NHS vs AI Knowledge:**  
> *"It does and no"*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Provenance Matters, but This User Accepted AI Synthesis if It Was Sourced
* **Finding:** The participant interacted with the source pop-up immediately and said it increased confidence, but unlike some other medical users, they were content with the agent giving its own answer as long as it could cite a source.
* **Implication:** This suggests that within the medical cohort, there is variation in how rigidly users define acceptable advice. For some, **traceable provenance** is the key requirement, even if the system synthesises the wording itself.

### Theme B: Visual Appointment Tools Reduced Effort and Error
* **Finding:** The participant consistently preferred the booking picker to typed interaction, describing it as quicker and easier.
* **Implication:** This reinforces the idea that visual appointment management tools lower administrative burden and make the system feel more dependable in a healthcare setting.

### Theme C: Security Trust Extends Beyond Login to Recovery Flows
* **Finding:** Although they were happy with the registration fields, they identified password reset verification as a weak point and wanted **2FA**.
* **Implication:** Users may judge security not only by access control at login, but by the strength of **account recovery procedures**, which can otherwise undermine trust in the wider system.

### Theme D: Persistence Alone Does Not Automatically Build Trust
* **Finding:** Unlike other participants, this user said that seeing previous chat history after refresh did **not** itself increase confidence.
* **Implication:** This suggests that persistence is important as a functional requirement, but not every user interprets visible history as a trust signal. For some, trust may come more from overall system behaviour than from continuity cues alone.

### Theme E: Users Prefer the GP Handoff to Preserve Their Own Voice
* **Finding:** The participant was happy for the GP to receive pre-appointment information, but still preferred a summary of the **patient’s own wording** over the agent’s diagnostic phrasing.
* **Implication:** This echoes a wider design principle emerging from the medical cohort: AI can help structure information, but users may trust the clinical handoff more when it preserves their original account rather than over-formalising it.