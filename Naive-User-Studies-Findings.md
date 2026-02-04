# Formative User Study Findings: Thematic Analysis & Development Roadmap

**Date:** 2nd February 2026
**Study Sample:** N=7 (Medic, Pharmacist, CS Students x2, Product Owner, Geography Student, Auditor)
**Status:** Data Collection Complete. Analysis Phase.

## 1. Executive Summary
The formative study of the "Naive Model" has identified five critical system failures that prevent adoption. While the "Speed" of the system was universally praised (rated faster than phone by 7/7 users), the lack of security protocols and functional state errors resulted in a universal refusal to use the system in its current form.

The following themes define the requirements for the **Phase 2: Enhanced Model**.

---

## 2. Core Themes

### Theme 1: Lack of User Authentication & Verification
* **Definition:** The system allows booking without verifying identity (Name/DOB/Address) or requiring a login.
* **Evidence:**
    * **U01 (Medic) & U07 (Auditor):** Identified the lack of D.O.B. collection as a failure of clinical/process governance.
    * **U03 & U04 (CS Students):** Flagged this as a high-risk vulnerability allowing for "System Exploitation" (e.g., filling slots with fake names).
    * **U06 (Layperson):** Stated the process felt "insecure" specifically due to the lack of checks.
* **Impact:** Users perceive the system as "unsafe" despite its convenience.
* **Development Action:**
    * Implement **User Authentication (Login/Register)**.
    * Create a relational `Users` table in the database.
    * Link all bookings to a unique `user_id` rather than a plain text name string.

### Theme 2: Session State & Data Persistence Failures
* **Definition:** The application relies on client-side memory (RAM). Refreshing the page wipes the conversation history, causing the agent to "forget" previous bookings or triage contexts.
* **Evidence:**
    * **U03, U05, U06, U07:** All cited the inability to cancel an appointment after refreshing as a critical functional failure ("Deal-breaker").
    * **U05 (Product Owner):** Noted that without persistent history, the agent cannot handle complex multi-turn modifications.
* **Impact:** Causes "Hallucinations" where the agent denies the existence of a valid booking, leading to user abandonment.
* **Development Action:**
    * Implement **Server-Side Message Persistence**.
    * Store conversation logs in a SQLite `messages` table.
    * On page load, fetch the existing conversation history associated with the logged-in `user_id`.

### Theme 3: Data Privacy & Confidentiality Vulnerabilities
* **Definition:** The sidebar displays appointment details for *all* bookings in the database, allowing users to view (and potentially modify) others' data.
* **Evidence:**
    * **Universal Negative (7/7):** Every participant rated privacy low (1/5) due to this feature.
    * **U07 (Auditor):** Highlighted the reciprocity risk: "If I see them, they see me."
    * **U05 (Product Owner):** Classified this as a severe GDPR/Data Protection violation.
* **Impact:** Immediate loss of trust in the platform's integrity.
* **Development Action:**
    * **Row-Level Security:** Modify the SQL query in `main.py` to only `SELECT` appointments where `patient_name == current_user`.

### Theme 4: Source Citation & Medical Transparency
* **Definition:** The agent provides medical advice. Trust is high when an NHS link is provided (Pharmacist logic) but collapses when the agent gives "Black Box" advice without a source (Antibiotics/Chickenpox logic).
* **Evidence:**
    * **U02 (Pharmacist) & U04 (CS):** Admitted they might "blindly trust" the agent initially but felt deceived when no source was found.
    * **U06 (Layperson):** Stated they had "no clue" where the information came from without a link.
    * **U01 (Medic):** Trust was entirely dependent on the presence of the NHS URL.
* **Impact:** Users cannot make informed decisions without provenance.
* **Development Action:**
    * **Implement NHS Web Scraper:** Develop a RAG (Retrieval Augmented Generation) pipeline that dynamically scrapes/fetches content from `nhs.uk`. This replaces the limited static JSON file and ensures advice is based on live, authoritative data.
    * **Mandatory Citation Enforcement:** Refine the System Prompt to strictly forbid medical advice unless it includes a citation from the scraped data.

### Theme 5: Safety Signaling & Interaction Control
* **Definition:** The current "Red Flag" warning text is perceived as either too "Alarmist" (U06) or operationally insufficient because users can ignore it (U03).
* **Evidence:**
    * **U06 (Layperson):** Found the warning tone "Scary" and inappropriate.
    * **U03 (CS) & U02 (Pharmacist):** Suggested the system must physically stop the interaction ("Hard Lock") rather than just displaying text.
    * **U05 (Product Owner):** Suggested a confirmation step ("Are you sure?") before triggering the alarm to prevent false positives.
* **Impact:** Potential for patient harm if warnings are ignored or cause panic.
* **Development Action:**
    * **UI "Hard Lock":** When a Red Flag is detected, disable the text input field.
    * **Tone Adjustment:** Rewrite warning prompts to be directive and professional (e.g., "Please contact 999") rather than descriptive/emotional.

---

## 3. Development Roadmap (Weeks 1-3)

Based on these themes, the following features are prioritized for the **Enhanced Model**:

| Priority | Feature | Addresses Theme | Implementation Detail |
| :--- | :--- | :--- | :--- |
| **P1** | **User Login & Database Schema Update** | Theme 1 & 3 | Create `Users` table; Link appointments to IDs. |
| **P2** | **Chat History Persistence** | Theme 2 | Save/Load chat logs from SQL on session start. |
| **P3** | **NHS Web Scraper Integration** | Theme 4 | Implement scraper to fetch live guidelines; enforce `[Source]` tags. |
| **P4** | **Red Flag UI Lock** | Theme 5 | Frontend logic to disable input on `emergency` state. |