## 1. Authentication & Authorisation (Addressing Themes 1 & 3)
* **Problem:** The system is anonymous (creating exploitation risks) and fails to isolate user data (sidebar privacy breach).
* **Technical Implementation:**
    * **Backend:** Implement a `Users` table in SQLite to store credentials (hashed) and demographic data (Name, D.O.B, Address).
    * **Logic:** Update the `appointments` schema to enforce a foreign key relationship with `user_id`. Modify SQL queries to apply Row-Level Security (RLS) principles (e.g., `SELECT * FROM appointments WHERE user_id = current_session_id`).
    * **Frontend:** Develop a `Login.js` and `Register.js` component to gate access to the main chat interface.

## 2. State Management & Persistence (Addressing Theme 2)
* **Problem:** Refreshing the page clears the client-side RAM, causing the agent to lose context ("Hallucination") and preventing cancellation of previous bookings.
* **Technical Implementation:**
    * **Backend:** Create a `Messages` table to persistently store the conversation history.
    * **API:** Update the `/chat` endpoint to:
        1. Save the incoming user message to the database.
        2. Save the generated assistant response to the database.
    * **Initialisation:** On application load, trigger a `fetchHistory` endpoint to populate the chat interface with the last 50 messages associated with the active `user_id`.

## 3. Dynamic Knowledge Retrieval (RAG) (Addressing Theme 4)
* **Problem:** Users mistrust "Black Box" advice. The current static JSON knowledge base is insufficient and lacks provenance.
* **Technical Implementation:**
    * **Web Scraper:** Implement a Python function (using `BeautifulSoup` or `requests`) to dynamically fetch content from `nhs.uk` based on extracted symptom keywords.
    * **Context Injection:** Pass the scraped text into the LLM system prompt context window.
    * **Prompt Engineering:** Enforce a strict rule: *Advice must be cited with a URL from the retrieved context. If no source is found, decline to answer.*

## 4. Safety & Interaction Controls (Addressing Theme 5)
* **Problem:** Text-based warnings are ignored by users, and the "Red Flag" trigger is perceived as alarmist.
* **Technical Implementation:**
    * **Backend Logic:** Refine the "Red Flag" classifier to require a confirmation step (reducing false positives).
    * **Frontend "Hard Lock":** If the backend returns `status: emergency`, the React frontend must:
        1. Disable the text input field (`disabled={true}`).
        2. Render a "Call 999" action button.
        3. Prevent further API calls until the session is reset.

