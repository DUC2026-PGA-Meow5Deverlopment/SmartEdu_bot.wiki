# Meeting Minutes Log

## Week 9: 06/06/2026 - Meeting Minutes Log
Attending: YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea
Status: Bot Code Clean-up & Refactoring
Decisions Made:
Move Bot Files: Moved the bot folder from /bot to /src to make the project cleaner.
Separate Code Responsibilities:
/src/handlers/ will only handle Telegram messages and menus.
/src/services/ (api_service.py) will handle all API connections using httpx.
Fix Background Thread: Updated backend/main.py to start the bot from its new location so it stays online 24/7.
Network Protection: Added 8s/15s timeouts and error handling so the bot doesn't crash if the backend server goes down.
Action Items:
CHAK Kongkea: Set up the new /src folder structure and write the safe api_service.py code.
All Members: Update your local code to import files from /src instead of /bot.

## Week 8:30/05/2026 - Meeting Minutes Log
Week 8: 30/05/2026 - Meeting Minutes Log
Attending: YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea
Status: Technical Checkpoint & Milestone Finalization
Decisions Made:
Architecture Documentation: Finalized the Physical ERD and committed it to the GitHub Wiki.
Schema Verification: Moved the definitive schema.sql to the src/models/ directory for automated repository verification.
Demo Strategy: Confirmed the /view_catalog command is operational and pulls live data from the product table.
Action Items:
All Members: Perform a final audit of the GitHub Project Board to ensure all tasks are linked to individual developer assignments and moved to the "Done" column.
CHAK Kongkea: Verify that the schema.sql file content matches the Physical ERD displayed on the Wiki.

## Week 7: 23/05/2026 - Meeting Minutes Log
Discussion the Software Requirements Specification.

## Week 6: 16/05/2026 - Meeting Minutes Log
Week 6: Meeting Minutes Log
Pull Code and Connect Bot: Download the latest code and link it directly to the bot.
Update Bot for 24/7 Uptime: Ensure the bot stays online 24/7 for users and optimize it for faster response times.
Migrate Database to Supabase: Move and fully complete the database setup inside Supabase.
Update Parent Alerts: Add a feature to send notifications and reminders to parents about homework, holidays, and other updates.
*(Add new entries at the top of this page every week)*

## Week 5: 09/05/2026 - Project Realignment
* **Attending:** YON Simida, PHOUNG CHAN phattra, Rathana Kongchhun, VUTH Vatana, CHAK Kongkea
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the EDU Tech mockup.
    2. Reset the repository to remove leaked API keys.
    3. Finalized python as the language.
* **Action Items:**
    * CHAK Kongkea to finish the Wiki setup.
    * Rathana Kongchhun to link the first 3 Issues to the Project Board.









