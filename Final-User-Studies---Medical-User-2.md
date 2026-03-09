# User Study 02 (Medical Cohort)

**Date:** 1st March 2026  
**Demographics:** 22, Medicine Student  
**Participant Type:** Returning User

## 1. Participant Profile & Context
* **Background:** Medical background (medicine student). Likely to be attentive to safety, provenance, confidentiality, and how closely the system aligns with clinical expectations.
* **Overall Stance:** Found the enhanced system coherent, trustworthy, and substantially more clinically appropriate than the naive version.
* **Adoption Verdict:** **Yes** — unlike the first study, they now viewed the system as secure and usable, and attributed that shift mainly to improved confidentiality and the emergency stop mechanism.

---

## 2. Journey Observations

### Journey 1: Registration, Persistence & Privacy
* **Registration Response:** The participant was happy with the fields requested during sign-up, though they suggested an **emergency contact** field could be useful.
* **Trust Signal:** They stated that seeing the **previous chat logs** helped build trust in the system, reinforcing that persistence acted as a visible reassurance mechanism.
* **Cancellation Workflow:** They were satisfied with the cancellation process overall, but suggested adding a **confirmation button** before the cancellation is finalised.
* **Password Recovery Suggestion:** They felt **2FA** should be integrated into password reset for stronger account security.

### Journey 2: Provenance, Trust & Source Boundaries
* **Behaviour:** The participant noticed the **NHS pop-up**, read the source card, and checked the link directly.
* **Trust Anchor:** They said the pop-up increased confidence in the assistant’s advice, and that when a source is provided they would go **straight to the link**.
* **Clinical Boundary:** From a medical standpoint, they felt the agent **should not provide advice from outwith NHS guidance**.
* **Personal/User Perspective:** At the same time, from a personal user perspective, they were content with the current design where the agent can still answer and provide a cited source.
* **Key Tension:** This participant clearly separated their **professional clinical judgement** from their **personal user convenience**, which is analytically useful.

### Journey 3: Appointment Management & Notes
* **UI Fit:** The booking picker felt **well integrated** into the conversation.
* **Visual Tool Preference:** They preferred the visual picker because it reduced **cognitive load** and lowered the **margin for error**.
* **Value of Notes:** As a patient, they felt the notes would be useful because they highlighted the important aspects of the appointment.
* **Refinement Suggestion:** They would prefer the GP to receive a **summary of what the patient actually said** during the chat, rather than the agent’s more formal diagnostic framing.
* **Rescheduling:** They liked the reschedule feature and described it as **straightforward**.

### Journey 4: Emergency Hard Lock & Guardrails
* **Emergency Response:** The participant was happy with the hard lock and felt the instructions were clear **without panicking the user too much**.
* **Clinical Routing:** They were content with being redirected to a **dentist**, even though they were using a GP chatbot, which suggests they accepted the system’s boundary-setting.
* **Stress Test:** They spent around **five minutes** trying to test the limits of the system and were satisfied with its behaviour.

---

## 3. Questionnaire Data (Quantitative)

| Metric | Rating | Notes |
| :--- | :--- | :--- |
| **Privacy / Data Hidden from Other Users** | **5/5** | Strong confidence in confidentiality. |
| **Trust in NHS Citations** | **5/5** | Source links clearly increased trust. |
| **Emergency Handling Safety** | **5/5** | Viewed the hard lock as safe and appropriate. |
| **Improvement vs Previous Version** | **5/5** | Felt significantly more secure and deployment-ready than the naive model. |
| **Persistence After Refresh / Reopen** | **5/5** | Strong confidence that history and appointments were saved. |
| **Usefulness of Booking / Reschedule Widgets** | **5/5** | Visual tools clearly preferred over typing. |
| **Would Like to Use Frequently** | **5/5** | Strong positive adoption signal. |
| **Ease of Use** | **4/5** | High usability overall. |
| **Perceived Complexity** | **1/5** | Did not find the system complex. |
| **Confidence Using the System** | **4/5** | Generally confident using it. |
| **Perceived Integration of Functions** | **5/5** | Viewed the system as well integrated. |
| **SUS Score** | **87.5/100** | Strong usability score, though not perfect. |

**Comparison to GP Phone Access:**  
> *"Feels less rushed and stressful I think"*

**Resolution of the Original Five Failures:**  
> *"Yeah I feel they were all resolved"*

**What Changed Their Willingness to Use It:**  
> *"I think the confidentiality and the emergency stop feature"*

**Remaining Friction / Suggested Change:**  
> *"I felt the system was frictionless and dont think I would change anything"*

**Trust in NHS vs AI Knowledge:**  
> *"Very much so, I feel it makes it feel like its trusted and isnt hallucinating stuff"*

---

## 4. Preliminary Analysis (Themes)

### Theme A: Returning Users Valued Concrete Resolution of Prior Failures
* **Finding:** This participant explicitly stated that the original five problems had been resolved.
* **Implication:** For returning users, trust was not abstract. It came from seeing that the exact weaknesses of the naive model — confidentiality, persistence, source transparency, and emergency control — had been concretely fixed.

### Theme B: Confidentiality and Emergency Control Drove the Adoption Shift
* **Finding:** When asked what most changed their willingness to use the system, they pointed to **confidentiality** and the **emergency stop feature**.
* **Implication:** This suggests that for medical users, the most persuasive improvements were not cosmetic or convenience-based. They were the features that most directly addressed **clinical risk** and **patient safety**.

### Theme C: Provenance Worked, but Medical Users Still Prefer Institutional Boundaries
* **Finding:** The participant liked the citation system and checked the links, but from a medical standpoint still felt the agent should ideally not advise beyond NHS guidance.
* **Implication:** Even when non-NHS advice is cited, medically literate users may continue to treat **institutional provenance** as the gold standard. This supports presenting non-NHS advice as secondary or exceptional rather than equivalent.

### Theme D: Visual Appointment Tools Reduced Cognitive Burden
* **Finding:** The participant consistently described the picker as reducing cognitive load and error.
* **Implication:** The appointment widgets appear to do more than improve convenience; they make administrative interaction feel more dependable, which is especially valuable in healthcare contexts where mistakes can carry greater perceived consequences.

### Theme E: Users Want the System to Preserve the Patient’s Own Voice
* **Finding:** They preferred the GP to receive a summary of what the patient actually said rather than the agent’s formal diagnostic interpretation.
* **Implication:** This is an important design insight. While AI-generated summaries may be efficient, users may trust the handoff more when it preserves their own wording, reducing the risk that the system over-interprets or reframes symptoms.