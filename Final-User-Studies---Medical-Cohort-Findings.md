# Medical Cohort Findings

## Cohort Overview
The medical cohort consisted of **3 participants**:
- 1 new user
- 2 returning users

This cohort included a **student pharmacist**, a **medicine student**, and a **pharmacist**. Quantitatively, this group produced the strongest scores in the entire study, with mean ratings of **5/5** for privacy, trust in citations, emergency handling, persistence, and appointment widgets, and a mean **SUS score of 95.8/100**.

## Distinctive Medical-Only Findings

### 1. Medical users drew a harder boundary around source legitimacy
The clearest difference in the medical cohort was that trust was not based on citation alone, but on the **institutional legitimacy** of the source. Medical participants were the only users to explicitly distinguish between:
- advice sourced directly from the **NHS**
- advice sourced from a **non-NHS medical website**
- and advice generated from the model’s own internal reasoning

One participant stated they would prefer the agent **not to answer at all** unless it could provide a direct NHS source. Another said that, from a **medical standpoint**, the system should not provide advice outwith NHS guidance, even though as a user they were personally content with the current implementation.

### 2. Medical users wanted stronger patient verification tied to healthcare identity
While many users wanted a contact field or stronger password reset verification, only the medical cohort proposed verification methods tied more directly to **clinical identity and governance**. These suggestions included:
- making **NHS number** an optional additional field
- using a more patient-specific identifier such as **CHI / NHS number**
- adding an **emergency contact**
- and improving the legitimacy of recovery flows in a way that better mirrors formal healthcare systems

This suggests that medical users assessed trust not just through technical security, but through whether the workflow felt like a **proper clinical process**.

### 3. Medical users were more concerned about how information is handed off to the GP
The medical cohort was also more reflective about the distinction between:
- the **patient’s own wording**
- the **agent’s diagnosis**
- and what should actually be shown to the GP before the consultation

Across this cohort, there was a repeated preference for the GP receiving a summary of the **patient’s own words** rather than a potentially over-formalised AI diagnosis. Even where participants accepted the usefulness of appointment notes, they were more cautious about how those notes might shape the clinician’s preconceptions.

### 4. Medical users were the only group to suggest clinician-linked escalation
One medical participant suggested that when a critical condition is detected, the system should potentially **notify the GP**, with the clinician deciding when the session should be reset. This was not raised by the non-medical group.

This is an important distinction: non-medical users mainly discussed whether the hard lock felt clear or alarming, whereas medical users were more likely to think about how the emergency workflow fits into the **wider clinical pathway**.

## Summary
The medical cohort did not simply judge whether the system was usable. They judged whether it was **clinically legitimate**. Their distinctive concerns centred on:
- the authority of the source, not just the presence of a citation
- patient verification that resembles real healthcare governance
- preserving the patient’s own voice in the handoff to clinicians
- and linking emergency handling more explicitly to wider clinical responsibility

In short, medical users evaluated the system less as a chatbot and more as a **clinical service**.