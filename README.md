# 🎓 Kayaan AI School - Backend Automation Engine

![Status](https://img.shields.io/badge/Status-Live-success)
![Platform](https://img.shields.io/badge/Platform-n8n-FF6600)
![Database](https://img.shields.io/badge/Database-Airtable-18BFFF)
![Interface](https://img.shields.io/badge/Interface-WhatsApp-25D366)

This repository contains the core logic engine and backend architecture for the **Kayaan AI School** Learning Management System (LMS), developed for the **3MTT NextGen Knowledge Showcase**.

**Developer Name:** Abdulbaaset  
**3MTT ID:** FE/26/6508081856  
**Impact Pillar:** Education & Digital Inclusion  

---

## 🏗️ The Architecture (The "Two-Island" Model)

To eliminate the friction of traditional web-based LMS portals, this system delivers an entire educational curriculum natively through WhatsApp. It is built on a highly stable, decoupled "Two-Island" architecture to prevent data loss and ensure instantaneous delivery.

### Island 1: Ingestion & Onboarding (Webhook)
* **Trigger:** A student purchases a course via the Paystack frontend gateway.
* **Process:** Paystack fires a POST webhook containing the user's data and unique payment reference.
* **Action:** n8n catches the payload, parses the JSON, and creates a secure, active student profile inside the Airtable database, mapping their enrolled course.

### Island 2: The Lesson Engine (WhatsApp Trigger)
* **Trigger:** The student sends a message to the Kayaan WhatsApp bot.
* **The Traffic Cop Logic (`If3` Node):**
  * **Path A (First Timers):** If the message contains a `?reference=` link, the bot securely slices the code, cross-references it with the Airtable database, links the student's phone number to their profile, and replies with an automated Welcome/Activation message.
  * **Path B (Active Learners):** If the message is a command (`Enroll` or `Done`), it passes through a Bouncer node (`If1` with case-insensitivity).
* **The Mathematical Infinite Loop:** When a valid command is received, n8n executes the mathematical formula `{{ Number($json['Current Video Number'] || 0) + 1 }}`. It updates the student's progress in Airtable, dynamically searches the Curriculum database for the corresponding next lesson, and delivers the video link via the WhatsApp API in under 3 seconds.

---

## 🚀 How to View/Import this Workflow

This repository contains the raw JSON export of the n8n workflow. 

1. Install [n8n](https://n8n.io/) locally or create an n8n Cloud account.
2. Create a new, blank workflow.
3. Open the menu (`...`) in the top right corner and select **Import from File**.
4. Upload the `Kayaan_AI_School.json` file from this repository.
5. *Note: For security, all API keys, bearer tokens, and webhook URLs have been stripped from this JSON export.*

## 🧰 Prerequisites to Run

If you wish to deploy this system yourself, you will need to connect the following credentials inside n8n:
* **Airtable Personal Access Token** (Requires two tables: `Students` and `Curriculum`).
* **Meta / WhatsApp Cloud API Account** (For the trigger and message delivery nodes).
* **Paystack Account** (To trigger the ingestion webhook).

---
*Developed by Abdulbaaset for the 3MTT NextGen Knowledge Showcase (March 2026).*
