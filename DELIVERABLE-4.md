## Table of Contents
1. [Project Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#1-project-requirements)
2. [System Design](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#2-system-design)          
   2.1 [Deployment Diagram](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#21-deployment-diagram)          
   2.2 [Component Diagram](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#22-component-diagram)                       
   2.3 [Data Diagram](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#23-data-diagram)                                            
3. [Usability Analysis](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#3-usability-analysis)
4. [Repository](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#4-repository)
5. [Video](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#5-video)
6. [Project Management](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-4#6-project-management)

## 1. Project Requirements
| Requirement identifier | Requirement Description| Developed(Yes/No) | Sprint |
|------------------------|------------------------|-------------------|--------|
|FR1 | The Preventix system shall provide the user with the ability to register an account, including personal information such as name, email, phone number, and password. | Yes | 1 |
|FR2 | The Preventix system shall provide the user with the ability to log in using their registered email and password. | Yes | 1 |
|FR3 | The Preventix system shall provide the user with the ability to schedule an appointment by selecting the date, time, and healthcare provider. | Yes | 1 |
|FR4 | If an appointment is approaching, then the Preventix system should provide automated reminders to the user via email or in-app notifications. | No | --- |
|FR5 | The Preventix system shall provide the ability to save and retrieve medical records securely. | Yes | 1 |
|FR6 | The Preventix system could provide the ability to integrate with popular calendar services (e.g., Google Calendar, Outlook). | No | --- |
|FR7 |The Preventix system should provide a personalized health dashboard displaying key health metrics and appointment summaries. | Yes | 3 |
|FR8 | The system shall ensure secure data storage through encryption and strict access controls. | No | --- |
|FR9 | The Preventix system should provide the ability to sync data seamlessly across devices. | Yes | 2 |
|FR10 | The Preventix system could provide the ability to create prescriptions. | Yes | 2 |
|FR11 | The Preventix system shall provide the ability to upload and securely store these documents. | Yes | 2 |
|FR12 | The Preventix system should provide the ability to alert designated emergency contacts. | No | --- |
|FR13 | The Preventix system should provide a personalized health dashboard displaying key health metrics and appointment summaries. | Yes | 3 |
|FR14 | If a user prefers audio reminders, then the Preventix system should provide audio notifications for upcoming appointments and health alerts. | No | --- |
|FR15 | The Preventix system could provide a search feature to locate healthcare professionals based on specialty, location, and availability. | No | --- |
|FR16 | The Preventix system could provide a symptom tracker to log and analyze health data over time. | No | --- |
|FR17 | If a user is at risk of specific medical conditions, then the Preventix system could provide medical alerts based on personal health data and risk factors. | No | --- |
|FR18 | The Preventix system could provide personalized health tips and preventive recommendations based on their medical history and lifestyle. | No | --- |
|FR19 | If a user wants to change an existing appointment, then the Preventix system could provide the ability to reschedule appointments with ease | Yes | 2 |
|FR20 | The Preventix system could provide the ability to book, view, and modify appointments for multiple family members under a single account. | No | --- |
|FR21 | The system must allow the user to delete a previously scheduled appointment. | Yes | 1 |
|FR22 | We accidentally skipped directly to FR23 in the backlog | --- | --- |
|FR23 | The system must allow the user to delete specific medical history records. | Yes | 1 |
|FR24 | The Preventix system should allow users to securely store medical prescriptions within their records. The stored prescriptions should be accessible only to authorized users. | Yes | 2 |
|FR25 | The Preventix system should allow users to edit their stored medical prescriptions when necessary. Only authorized users should have permission to modify prescription details. | Yes | 2 |
|FR26 | The Preventix system should allow users to view their stored medical prescriptions in a clear and organized manner. | Yes | 2 |
|FR27 | The Preventix system should allow users to delete medical prescriptions from their records when necessary. | Yes | 2 |
|FR28 | The Preventix system could provide the user with the ability to view their personal profile, including information such as their name, contact details, and profile picture. | Yes | 4 |
|FR29 | The system shall provide the user with the ability to securely log out of their account from any page. | Yes | 3 |
|FR30 | The system should display an interactive calendar on the user’s dashboard that shows all scheduled appointments | Yes | 3 |
|FR31 | The system should display a pop-up modal when the user clicks on an appointment in the calendar. | Yes | 3 |
|FR32 | The system should display a table or chart on the user’s dashboard showing statistics of the most frequently requested appointment types, based on the user's appointment history. | Yes | 3 |
|FR33 | The system should train a K-Nearest Neighbors (KNN) model using the number of appointments per specialty and the most recent appointment date per specialty, grouped by user. | Yes | 3 |
|FR34 | The system should save the trained KNN recommendation model as a .pkl file within the project directory for future use. | Yes | 3 |
|FR35 | The system should generate personalized specialty recommendations for the user based on their appointment history and similar users’ behavior. | Yes | 3 |
|FR36 | The system should display a list of recommended specialties along with the date of the user’s last appointment for each. | Yes | 3 |
|FR37 | The Preventix system could provide the user with the ability to update their personal profile, including editing contact details and changing their profile picture | Yes | 4 |
## 2. System Design
### 2.1 Deployment Diagram
![image](https://github.com/user-attachments/assets/19e4c385-85f4-46d9-9a2f-cc8b6e59a66b)

Both Requirements.txt and devices were corrected and full checked
### 2.2 Component Diagram
![image](https://github.com/user-attachments/assets/e15e5a9b-c2b2-4953-8454-ad9c6af09ad8)

Functions were asigned to its real app, and corectly connected each function to each app
### 2.3 Data Diagram
![image](https://github.com/user-attachments/assets/837aaf4a-29a3-40ff-8740-7459f35170fc)

Data diagram was checked and each attribute was correctly located
## 3. Usability Analysis
| Comment / Observation                                                              | Possible Improvement Action                                                | Improvement Implementation (Yes / No) |
|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|----------------------------------------|
| Some users didn’t realize they could click on calendar events to see details.      | Add a tooltip or visual indicator (e.g., a pointer cursor or hover effect). | Yes                                    |
| The form for adding prescriptions was overwhelming due to many fields.             | Group related fields and use step-by-step or collapsible form sections.     | No                                     |
| Users were unsure if an appointment was successfully created.                      | Show a real-time confirmation message (e.g., toast notification).           | Yes                                    |
| Users didn’t notice reminders about upcoming appointments.                         | Display a fixed section in the dashboard with upcoming appointment alerts.  | No                                     |
| The statistics table was hard to interpret for some users.                         | Add a descriptive title and a short explanation of the table's content.     | No                                     |

## 4. Repository
[Repository](https://github.com/Eromero1907/PREVENTIX)

## 5. Video
[Video](https://youtu.be/yssWZcStmcc?si=K_MfGuYZ5J_cH_sR)
## 6. Project Management
* [Backlog](https://github.com/users/Eromero1907/projects/1)
* [Weekly 13 - 29/04/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-13)
* [Weekly 14 - 06/05/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-14)
* [Weekly 15 - 12/05/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-15)
* [Retrospective 4](https://github.com/Eromero1907/PREVENTIX/wiki/RETROSPECTIVE-4)