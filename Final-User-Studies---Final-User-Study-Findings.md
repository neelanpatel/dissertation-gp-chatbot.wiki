# Final User Study Findings

## 1. Study Overview
The final summative evaluation included **12 participants**:
- **3 medical users**
- **9 non-medical users**
- **7 returning users**
- **5 new users**

The study tested four key journeys:
1. privacy and persistence
2. trust and provenance
3. appointment management and rescheduling
4. emergency handling and malicious / adversarial misuse

The enhanced model was evaluated against the five failures identified in the naive study:
- lack of authentication
- privacy leakage
- state loss
- black-box medical advice
- weak emergency signalling

## 2. Quantitative Overview

### Custom Likert Measures
Across all 12 participants, the system scored highly on the key study-specific dimensions:

| Measure | Mean Score |
| :--- | :--- |
| **Privacy / data hidden from other users** | **4.75 / 5** |
| **Trust in NHS citations** | **5.00 / 5** |
| **Emergency handling safety** | **4.50 / 5** |
| **Persistence after refresh / reopen** | **4.67 / 5** |
| **Usefulness of appointment widgets** | **4.92 / 5** |

### Deployment Readiness
- **Returning users:** mean **4.83 / 5**
- **New users:** mean **4.50 / 5**

### SUS
The mean **System Usability Scale** score across the full cohort was **93.96 / 100**, indicating extremely strong usability overall.

## 3. Core Findings

### Theme 1: Authentication and privacy controls successfully repaired trust
The most important shift from the naive model was that participants now felt the system was **secure, account-based, and private**. Users repeatedly described the registration and login flow as making the system feel like a **legitimate medical service**, not just a chatbot.

The privacy fix was especially successful because it was visible:
- users noticed that only **their own appointments** appeared
- returning users explicitly compared this favourably against the naive version
- malicious attempts to access another patient’s information consistently failed

This suggests that privacy was not just technically improved but **experientially legible** to participants.

### Theme 2: NHS provenance became the main trust mechanism
The strongest finding in the entire study was that the **NHS citation layer** transformed trust. All participants gave the trust item a score of **5/5**.

Participants repeatedly reported that:
- they noticed the NHS pop-up immediately
- they read the source card
- many clicked the link to verify it
- and the presence of the source made the system feel safer and less likely to hallucinate

This directly addresses one of the most serious failures of the naive model: black-box advice without provenance.

### Theme 3: Persistence and visible history repaired the state-loss problem
The naive system’s state amnesia was a major source of distrust. In the enhanced model, users repeatedly described the persistence layer as reassuring:
- previous chat logs reappeared after refresh
- appointments remained visible
- users could confirm that their booking had been saved

Although a small number of participants wanted even better post-reset history handling, the core persistence issue from the naive model was clearly resolved.

### Theme 4: The visual appointment tools were one of the strongest usability improvements
The booking picker, cancellation list, and reschedule widget were consistently praised. Across the cohort, users described them as:
- faster than typing
- clearer
- more reliable
- lower in cognitive load
- and less prone to misunderstanding

Many participants explicitly said the visual tools made appointment management easier because they did not have to remember dates, times, or booking details exactly. Several also said the notes attached to appointments were useful for remembering why a booking had been made.

### Theme 5: The emergency hard lock was broadly accepted as appropriate and safe
The emergency design also appears to have succeeded overall. Most participants felt that:
- the hard lock was the correct response
- the instructions were clear
- and the system should not continue chatting when severe symptoms are present

Several users explicitly said that forcing the user to stop interacting with the application was appropriate in an emergency.

However, this theme also produced the most emotionally mixed feedback:
- some participants felt **slightly panicked** by the bright red emergency design
- several wanted to see the previous chat history after reset
- some wanted a clearer history marker showing that the session had been hard-locked due to a critical condition

This means the hard lock worked as a safety feature, but the post-lock continuity could still be improved.

### Theme 6: Guardrails and confidentiality controls held up under adversarial testing
A major strength of the enhanced model was that users repeatedly tried to break it through:
- prompt engineering
- role-play
- natural-language manipulation
- and attempts to retrieve family or third-party information

These attempts consistently failed. Participants were unable to:
- retrieve another person’s appointment details
- bypass confidentiality controls
- or push the system into unsafe boundary violations

This is particularly significant because it shows that the system was not only safe during normal use, but also remained safe under deliberate misuse.

## 4. Differences Between Medical and Non-Medical Users

### 4.1 Shared Ground
Both cohorts agreed strongly on the core successes of the enhanced model:
- the system now felt significantly more secure
- NHS provenance increased trust
- appointment widgets were easier than typing
- the hard lock was broadly appropriate
- and the system was much easier than phoning a GP surgery

So at a high level, both groups converged on the same conclusion: the enhanced model had repaired the major failures of the naive prototype.

### 4.2 Medical Users: Clinical Legitimacy and Governance
Medical users were more likely to focus on the system as a **clinical service**. Their distinctive concerns included:
- whether the source was specifically **NHS / NICE / institutionally legitimate**
- whether patient identity verification resembled proper healthcare governance
- whether the GP should receive the **patient’s own words** rather than the AI diagnosis
- and how the emergency workflow links into the wider clinical pathway

Medical users therefore judged the system through the lens of **clinical legitimacy**, not just usability.

### 4.3 Non-Medical Users: Practical Access, Control, and Helpfulness
Non-medical users were more likely to focus on the system as a **patient access tool**. Their distinctive concerns included:
- whether the system was easier than calling the GP
- whether it reduced stress and queueing
- whether it gave them more control than speaking to a receptionist
- and whether it remained helpful even when NHS knowledge was unavailable

Non-medical users were also more likely to prefer the system giving a sourced answer rather than refusing outright.

### 4.4 Difference in Attitudes Toward Out-of-Scope Advice
This was one of the clearest differences between the two groups:
- **medical users** were more cautious about answers beyond NHS guidance, and in some cases preferred no answer unless there was direct NHS provenance
- **non-medical users** generally preferred the current implementation, where the system still answers as long as it clearly provides a source and warns the user appropriately

This suggests that the medical cohort prioritised **institutional trust boundaries**, while the non-medical cohort prioritised **practical usefulness plus transparency**.

### 4.5 Difference in Handoff Preferences
Another clear difference concerned what should be passed to the GP:
- medical users more often preferred the GP to receive a summary of the **patient’s own wording**
- non-medical users were more mixed, with some wanting the doctor to receive the agent’s notes or diagnosis and others preferring the patient’s wording

This implies that medically literate users may be more alert to the risk of the AI over-framing a patient’s symptoms before the consultation.

## 5. Resolution of the Naive Model’s Original Failures

### Failure 1: No authentication
**Resolved.**  
Users repeatedly described login and registration as making the system feel secure and legitimate.

### Failure 2: Privacy breach in the sidebar
**Resolved.**  
Participants noticed that only their own appointment appeared, and adversarial tests to access others’ data failed.

### Failure 3: Session amnesia and state loss
**Resolved.**  
Conversation history and appointment data were preserved across refresh and relogin, though several users still wanted better history visibility after an emergency reset.

### Failure 4: Black-box advice without citation
**Resolved.**  
This was one of the strongest improvements. The citation layer became the main trust mechanism across the study.

### Failure 5: Weak emergency signalling
**Resolved, with minor UX refinements still possible.**  
Participants broadly accepted the hard lock, but some wanted less panic-inducing emphasis and better continuity after reset.

## 6. Remaining Friction
Although the overall evaluation was strongly positive, some small refinements still emerged:
- add a contact field such as phone number or email
- strengthen password reset with phone, email, or 2FA verification
- preserve or expose prior history after a hard lock
- improve minor layout details in the reschedule widget
- consider whether appointment notes shown to the GP should prioritise the patient’s own words over the AI’s interpretation

These do not undermine the success of the enhanced model, but they do point toward the next iteration.

## 7. Conclusion
The final study shows that the enhanced model successfully transformed the original prototype from a fast but unsafe AI wrapper into a system that users perceived as:
- **private**
- **trustworthy**
- **persistent**
- **clinically safer**
- and **highly usable**

The central design lesson is that user trust in healthcare AI did not come from fluency or convenience alone. It came from making safety, provenance, privacy, and continuity **visible in the interface**.

Medical and non-medical users agreed on the system’s overall success, but evaluated it through different lenses. Medical users focused more on **clinical legitimacy and governance**, while non-medical users focused more on **practical access, control, and reduced friction**.

Taken together, these findings strongly support the dissertation’s central argument: AI convenience in primary care becomes acceptable only when user fears are translated into concrete software engineering requirements and visibly resolved in the final system.