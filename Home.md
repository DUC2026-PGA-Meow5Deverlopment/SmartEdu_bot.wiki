[Meow5 Development] - Telegram Bot Project

🔗 Project Navigation
Live Bot: [t.me/smarteduTechCam_bot](https://t.me/smarteduTechCam_bot)

Project Management: https://github.com/orgs/DUC2026-PGA-Meow5Deverlopment/projects/1/views/1

Full Documentation: https://github.com/DUC2026-PGA-Meow5Deverlopment/SmartEdu_bot/wiki/_new

🛠 Technical Summary
Language: Python
Database: PostgreSQL
Mockup Scenario: Interactive Homework Retrieval via Telegram

1. Scenario: Teacher Assigns Homework

Description: The teacher logs into the school's secure web dashboard. They select their designated class from a menu, type the daily assignments into a streamlined form, and submit it. The system securely saves this data to the central database, making it immediately available for bot retrieval.

2. Scenario: Parent Retrieves Homework

Description: A parent opens the bot and interacts with a "Homework" menu. The bot asks for the student's class code, scans the database, and instantly replies with a clean, formatted list of the homework the teacher just submitted.

3. Scenario: Parent Checks Holiday Schedule

Description: A parent taps an "Upcoming Holidays" button within the bot interface. The bot queries the school's digital calendar in the database and automatically replies with the date, duration, and reason for the next scheduled school closure.

4. Scenario: Admin Triggers Broadcast Notification

Description: An administrator logs into the web dashboard to announce an urgent update (e.g., a sudden weather closure). They draft the message in the portal and hit send. The backend system pushes this alert through the bot directly to all subscribed parents simultaneously.

++ Technical Architecture Note for Documentation:

Frontend (Admin/Teacher): Web-based dashboard for secure data entry.
Backend & Database: FastAPI, Flaskpython, PostgreSQL, Server Supabase

 👥 The Team

| Name | Role | Primary Responsibility |

| YON Simida | Owner | Project Manager |

| PHOUNG CHAN phattra | Software Developer | Bot Logic and API Integration |

| RATHANA Kongchhun | Web Developer | Database Query Integration with Supabase server |

| VUTH Vatana | QA / Tester | Build Web Dashboard system |

| CHAK Kongkea | UX/UI Desgin | Planning, Wiki, and Issues |
