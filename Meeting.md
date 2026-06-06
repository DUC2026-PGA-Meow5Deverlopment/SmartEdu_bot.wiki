# 📋 Engineering Meeting Minutes Log
> **Project:** EduTech Bot Platform  
> *Note: Prepend new weekly entries to the top of this document to maintain a reverse-chronological ledger.*

---

## 🚀 Week 9: Architecture Refactoring & Service Isolation
* **Date:** June 06, 2026
* **Status:** Bot Code Clean-up & Refactoring
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea

### 💡 Decisions Made
* **Repository Restructuring:** Relocated the core codebase folder from `/bot` to `/src` to realign with standard industrial directory layouts.
* **Separation of Concerns (Task A):** Explicitly isolated functional architectural layers across the project:
  * `/src/handlers/`: Strictly limited to intercepting incoming Telegram messages, commands, and formatting UI menus.
  * `/src/services/` (`api_service.py`): Dedicated exclusively to encapsulating external outbound network integrations and data fetching via `httpx`.
* **Daemon & Thread Management:** Patched `backend/main.py` routine configurations to initialize the bot execution loop cleanly from its new directory path to preserve 24/7 background uptime.
* **Defensive Engineering (Task B):** Instantiated robust networking guardrails within `api_service.py` by configuring an $8\text{s}$ connection timeout and a $15\text{s}$ read timeout boundary. Added strict `try/except` exception blocks to intercept remote API failures gracefully without risking master server execution crashes.

### 🎯 Action Items
* **CHAK Kongkea:** Scaffold the updated `/src` subdirectories and implement the crash-proof, fail-safe boilerplate configurations inside `api_service.py`.
* **All Members:** Refactor local development workspaces to target the new `/src` absolute import paths instead of deprecated `/bot` references.

---

## 🛠️ Week 8: Technical Checkpoint & Milestone Finalization
* **Date:** May 30, 2026
* **Status:** Physical Schema Validation
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea

### 💡 Decisions Made
* **Architecture Documentation:** Evaluated and approved the final iteration of the Physical ERD, committing the asset directly to the official GitHub Wiki.
* **Schema Verification:** Migrated the production-ready database initialization script (`schema.sql`) into the `/src/models/` directory to facilitate automated repository verification loops.
* **Demo Strategy:** Confirmed that the `/view_catalog` bot command is fully operational and safely pulls transactional data elements directly from the live `product` table.

### 🎯 Action Items
* **All Members:** Perform a final audit of the active Sprint on the GitHub Project Board; ensure all tasks are linked to individual developer assignments and moved to the **Done** column.
* **CHAK Kongkea:** Match the data types and foreign key bindings inside `schema.sql` against the Physical ERD displayed on the Wiki to guarantee absolute alignment.

---

## 📝 Week 7: Requirements Definition
* **Date:** May 23, 2026
* **Status:** Backlog Grooming
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea

### 💡 Decisions Made
* **SRS Specification:** Reviewed, amended, and finalized the core functional and non-functional bounds for the Software Requirements Specification (SRS) documentation artifact.

---

## ⚙️ Week 6: Platform Setup & Database Migration
* **Date:** May 16, 2026
* **Status:** Database & Infrastructure Sync
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea

### 💡 Decisions Made
* **Code Integration:** Pulled upstream codebase variations and verified the secure link between local execution environments and the live bot token interface.
* **Uptime Optimization:** Applied operational parameters to minimize query response latency and ensure steady 24/7 client workspace availability.
* **Cloud Database Migration:** Shifted local testing storage engines over to Supabase, completing the configurations for structured tables, indexing parameters, and secure remote connection vectors.
* **Alerting Feature Design:** Outlined core logic requirements for an automated Parent Notification engine designed to push scheduled reminders and updates regarding homework assignments, academic events, and holiday notices.

---

## 🔄 Week 5: Project Realignment & Security Audit
* **Date:** May 09, 2026
* **Status:** Phase 2 Audit & Pivot
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea

### 💡 Decisions Made
1. **Product Selection:** Officially finalized the absolute adoption of the **EduTech** platform mockup concept for all future design and engineering sprints.
2. **Security Mitigation:** Performed a hard-reset of the central GitHub repository history tree to permanently scrub exposed third-party API credentials and protect system infrastructure.
3. **Stack Standardization:** Explicitly elected **Python** as the exclusive language baseline for all core application architectures and back-end processing pipelines.

### 🎯 Action Items
* **CHAK Kongkea:** Complete the architectural layout setup for the official GitHub Organization Wiki landing page.
* **Rathana Kongchhun:** Link the initial 3 project requirement baseline Issues over to the tracking columns on the master Project Board.