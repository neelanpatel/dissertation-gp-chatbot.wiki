# Pilot Study Summary

Two pilot sessions were conducted before the final user study in order to refine the enhanced model and remove remaining points of friction.

## Pilot 1
* **Participant Type:** Medical user
* **Purpose:** To test whether the enhanced model fully resolved the major safety, privacy, and workflow issues identified in the naive study.

### Changes Made After Pilot 1
* Removed the **booking reference number** still shown after appointments were made.
* Fixed the issue where **appointment notes did not carry over** when an appointment was rescheduled.
* Updated the system so it **explicitly refuses to provide another patient’s information**, rather than only failing implicitly.
* Revised the emergency **hard lock** to be more authoritative and to primarily direct users to **call 999**, rather than foregrounding 111 or the GP surgery.

## Pilot 2
* **Participant Type:** General user
* **Purpose:** To test final usability details and evaluate how well the system handled questions outside the NHS knowledge base.

### Changes Made After Pilot 2
* Added a **view-password eyeglass icon** when creating or changing a password.
* Changed the behaviour for questions **outside the NHS knowledge base**.  
  Instead of simply refusing to answer, the system now:
  * allows the agent to provide an answer,
  * uses a **secondary agent** to check whether the source is reasonably valid,
  * only proceeds if the information comes from some form of **medical website**,
  * clearly states the source,
  * and explicitly labels the response as **non-NHS advice**.

## Summary
These two pilots were used to refine the final study build before full evaluation. Pilot 1 primarily strengthened **safety, confidentiality, and emergency handling**, while Pilot 2 improved **usability** and expanded the system’s ability to provide **transparent, source-checked non-NHS advice** when NHS data was unavailable.