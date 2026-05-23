# Software Requirements Specification (SRS)
**Project Name:** School Telegram Bot Notification System  
**Date:** May 23, 2026  
**Document Version:** v1.0  

---

# 1. Target User Personas
This section defines the core user groups identified during the discovery phase.

## 1.1 Persona: Parent

* **Description:** Parents or guardians who want to monitor homework, school announcements, and emergency information through Telegram Bot.
* **Key Attributes:** Communication-focused, mobile-first users, safety-conscious, convenience-driven.

### Interview Cohort:
* **Parent:** Requested homework reminders, urgent announcements, and holiday notifications through Telegram Bot.

---

## 1.2 Persona: Teacher

* **Description:** Teachers who need an easier way to send homework and school announcements to students and guardians.
* **Key Attributes:** Classroom-management focused, communication-oriented, time-sensitive.

### Interview Cohort:
* **Teacher:** Requested homework delivery, guardian monitoring, holiday updates, and overtime activity notifications.

---

## 1.3 Persona: Manager

* **Description:** School managers responsible for monitoring reports, transcripts, and yearly holiday information.
* **Key Attributes:** Management-focused, reporting-oriented, organizational oversight.

### Interview Cohort:
* **Manager:** Requested reports regarding transcripts, homework by semester, and yearly holiday summaries.

---

# 2. User Interview Insights & Pain Points

*Derived from raw interview data collected on May 23, 2026.*

## 2.1 Parent Insights

* “As a guardian, I would like the school to organize the creation of a Telegram Bot to make it easier to follow up on homework.”
* “When the teacher puts homework, it can alert the Telegram Bot and help remind students to do homework.”
* “The Telegram Bot should announce urgent information such as holidays or emergency programs.”
* “The Telegram Bot should show holiday or emergency days from the principal or teachers.”
* “The purpose is for guardians to receive important information in a timely manner.”

---

## 2.2 Teacher Insights

* “I would like the school to create a Telegram Bot to facilitate sending homework to students.”
* “The Telegram Bot should allow guardians to monitor their children’s homework.”
* “The school should create a feature for updating holidays to guardians.”
* “The Telegram Bot should notify guardians about overtime activities such as the English Speaking Club.”
* “This feature will help guardians avoid worrying about their children.”

---

## 2.3 Manager Insights

* “I only need reports regarding transcripts.”
* “We want reports about homework by class and by semester.”
* “We want to know how many assignments students have completed.”
* “We also want yearly holiday information reports.”
* “The system should mainly focus on reporting features.”

---

# 3. Functional Feature Summary

This section translates user needs into high-level features, structured by user role.

## 3.1 Parent Features

| Feature ID | Feature Name | Description | Priority |
| --- | --- | --- | --- |
| **REQ-P01** | Homework Notification | As a parent, I want homework alerts through Telegram so that I can monitor my child’s assignments. | High |
| **REQ-P02** | Emergency Announcement Alerts | As a parent, I want urgent announcements such as holidays and emergency programs so that I stay informed. | High |
| **REQ-P03** | Holiday Notification | As a parent, I want to receive holiday and emergency-day updates from the school so that I can prepare in advance. | High |
| **REQ-P04** | Activity Overtime Notifications | As a parent, I want notifications about overtime school activities so that I do not worry about my child. | Medium |

---

## 3.2 Teacher Features

| Feature ID | Feature Name | Description | Priority |
| --- | --- | --- | --- |
| **REQ-T01** | Homework Assignment System | As a teacher, I want to send homework through Telegram Bot so that students and parents receive assignments instantly. | High |
| **REQ-T02** | Parent Homework Monitoring | As a teacher, I want parents to monitor student homework through Telegram Bot so that student progress improves. | High |
| **REQ-T03** | School Announcement Broadcasting | As a teacher, I want to broadcast school announcements and holidays so that guardians receive updates quickly. | High |
| **REQ-T04** | Activity Notification System | As a teacher, I want to notify parents about school programs and overtime activities so that communication improves. | Medium |

---

## 3.3 Manager Features

| Feature ID | Feature Name | Description | Priority |
| --- | --- | --- | --- |
| **REQ-M01** | Transcript Reporting | As a manager, I want transcript reports so that academic records are organized. | High |
| **REQ-M02** | Homework Reports | As a manager, I want homework reports by class and semester so that student performance can be monitored. | High |
| **REQ-M03** | Assignment Tracking Reports | As a manager, I want to know how many assignments students have completed so that progress can be evaluated. | Medium |
| **REQ-M04** | Yearly Holiday Reports | As a manager, I want yearly holiday information reports so that school schedules are properly managed. | Medium |

---

# 4. Next Steps & Traceability

* [ ] Map features into development sprint tasks.
* [ ] Design Telegram Bot workflow and notification system.
* [ ] Create UI/UX wireframes for Parent, Teacher, and Manager dashboards.
* [ ] Prepare database design for homework, reports, announcements, and holidays.
* [ ] Validate requirements with stakeholders and school management.
* [ ] Begin Telegram Bot API integration and testing.

---