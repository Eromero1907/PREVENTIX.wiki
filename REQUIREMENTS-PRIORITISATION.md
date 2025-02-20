# Must
* Appointment Scheduling
* Automated Reminders
* Secure Data Storage
* Medical History Storage
* Calendar Syncing
* AI Appointment Suggestions
* Login System
# Should
* Multi-Device Syncing
* Prescription Management
* Document Upload
* Emergency Contact Alerts
# Could
* Doctor and Specialist Finder
* Symptom Tracker
* Medical Alerts
* Audio Notifications
* Personalized Health Dashboard
* Appointment Rescheduling
* Health Tips & Preventive Recommendations
* Family Member Appointment Management
# Won't
* Telehealth Integration

# Requirements Using Template
## Must Requirements
1. **User Registration Requirement**
The Preventix system shall provide the user with the ability to register an account, including personal information such as name, email, phone number, and password. This functionality shall be enabled if and only if all required fields are completed correctly. The registration process will be considered successful when the user receives a confirmation email and can log in without errors.

2. **Login System Requirement**
The Preventix system shall provide the user with the ability to log in using their registered email and password. This functionality shall be enabled if and only if the entered credentials match an existing account in the system. The login process will be considered successful when the user gains access to their personal dashboard without errors.

3. **Appointment Scheduling Requirement**
If a user wants to book a medical appointment, then the Preventix system shall provide the user with the ability to schedule an appointment by selecting the date, time, and healthcare provider. This functionality shall be enabled if and only if there are available time slots. The appointment scheduling process will be considered successful when the user receives a confirmation notification with appointment details.

4. **Automated Reminders Requirement**
The Preventix system shall provide automated reminders to the user via email or in-app notifications. This functionality shall be enabled if and only if the user has an upcoming confirmed appointment. The reminder process will be considered successful when the user receives the notification at the predefined time.

5. **Medical History Storage Requirement**
The Preventix system shall provide the ability to save and retrieve medical records securely. This functionality shall be enabled if and only if the user is authenticated. The medical history storage process will be considered successful when users can upload, view, and download their records without unauthorized access.

6. **Calendar Syncing Requirement**
The Preventix system shall provide the ability to integrate with popular calendar services (e.g., Google Calendar, Outlook). This functionality shall be enabled if and only if the user authorizes the connection. The calendar syncing process will be considered successful when appointments appear correctly in the external calendar without errors.

7. **AI Appointment Suggestions Requirement**
The Preventix system shall provide AI-based appointment suggestions based on the user’s availability, medical history, and provider schedules. This functionality shall be enabled if and only if relevant data is available for analysis. The AI appointment suggestion process will be considered successful when users receive timely and relevant appointment recommendations.

8. **Secure Data Storage Requirement**
The system shall ensure secure data storage through encryption and strict access controls. This functionality shall be enabled at all times, regardless of user activity. The secure data storage process will be considered successful when no data breaches occur, and users’ personal information remains protected.

## Preventix Should Requirements
1. **Multi-Device Syncing Requirement**
The Preventix system should provide the ability to sync data seamlessly across devices. This functionality should be enabled if and only if the user is logged into the same account on each device. The multi-device syncing process will be considered successful when updates made on one device are reflected accurately on others.

2. **Prescription Management Requirement**
The Preventix system should provide the ability to store, view, and track prescriptions. This functionality should be enabled if and only if the user uploads valid prescription information. The prescription management process will be considered successful when users can access current prescriptions and receive reminders for renewals.

3. **Document Upload Requirement**
The Preventix system should provide the ability to upload and securely store these documents. This functionality should be enabled if and only if the file format and size meet system requirements. The document upload process will be considered successful when users can successfully upload, view, and download their documents.

4. **Emergency Contact Alerts Requirement**
The Preventix system should provide the ability to alert designated emergency contacts. This functionality should be enabled if and only if emergency contacts are pre-registered by the user. The emergency contact alert process will be considered successful when alerts are delivered promptly in emergency situations.

5. **Personalized Health Dashboard Requirement**
The Preventix system should provide a personalized health dashboard displaying key health metrics and appointment summaries. This functionality should be enabled if and only if the user has provided relevant health data. The personalized health dashboard will be considered successful when users can view real-time health insights tailored to their data.

6. **Audio Notifications Requirement**
The Preventix system should provide audio notifications for upcoming appointments and health alerts. This functionality should be enabled if and only if the user activates the audio notification setting. The audio notification process will be considered successful when users receive clear and timely audio reminders.

## Preventix Could Requirements

1. **Doctor and Specialist Finder Requirement**
The Preventix system could provide a search feature to locate healthcare professionals based on specialty, location, and availability. This functionality could be enabled if and only if the database of providers is updated regularly. The doctor and specialist finder process will be considered successful when users can easily find and contact healthcare providers that match their criteria.

2. **Symptom Tracker Requirement**
The Preventix system could provide a symptom tracker to log and analyze health data over time. This functionality could be enabled if and only if the user inputs relevant health information. The symptom tracker process will be considered successful when users can identify health patterns and share this data with healthcare providers.

3. **Medical Alerts Requirement**
The Preventix system could provide medical alerts based on personal health data and risk factors. This functionality could be enabled if and only if relevant health data is available. The medical alerts process will be considered successful when users receive timely notifications that support proactive healthcare decisions.

4. **Health Tips & Preventive Recommendations Requirement**
The Preventix system could provide personalized health tips and preventive recommendations based on their medical history and lifestyle. This functionality could be enabled if and only if the user has consented to data analysis. The health tips process will be considered successful when users report improved health outcomes based on the recommendations provided.

5. **Appointment Rescheduling Requirement**
The Preventix system could provide the ability to reschedule appointments with ease. This functionality could be enabled if and only if there are available alternative time slots. The rescheduling process will be considered successful when users can modify appointments without errors or conflicts.

6. **Family Member Appointment Management Requirement**
The Preventix system could provide the ability to book, view, and modify appointments for multiple family members under a single account. This functionality could be enabled if and only if family relationships are verified. The family member appointment management process will be considered successful when users can efficiently manage multiple appointments without data conflicts.

# Functional Requirements (FR)

- **(FR01(E))** The Preventix system shall provide secure user authentication, allowing registration with encrypted credentials.(SPRINT 1)
- **(FR02(E))** The Preventix system shall provide secure user authentication, allowing login with encrypted credentials. (SPRINT 1)
- **(FR03(N))** The system shall allow users to schedule, modify, and cancel medical appointments. (SPRINT 1)
- **(FR04(E))** The system shall allow users to view and manage scheduled appointments from a centralized dashboard. (SPRINT 1)
- **(FR05(E))** The system shall securely store and display users' medical history, including past appointments, diagnoses, and treatments. (SPRINT 1)
- **(FR06(N))** The system shall allow users to manage their personal information (name, contact details, emergency contacts).
- **(FR07(N))** The system shall allow users to update their notification and privacy settings.
- **(FR08(E))** The Preventix system shall provide the ability to upload and securely store medical documents. This functionality shall be enabled if and only if the file format and size meet system requirements. (SPRINT 1)
- **(FR09(N))** The Preventix system should provide the ability to sync data seamlessly across devices. This functionality should be enabled if and only if the user is logged into the same account on each device.
- **(FR10(E))** The Preventix system should provide the ability to store, view, and track prescriptions. This functionality should be enabled if and only if the user uploads valid prescription information.
- **(FR11(N))** The Preventix system should provide the ability to alert designated emergency contacts. This functionality should be enabled if and only if emergency contacts are pre-registered by the user.
- **(FR12(N))** The Preventix system should provide a personalized health dashboard displaying key health metrics and appointment summaries. This functionality should be enabled if and only if the user has provided relevant health data.
- **(FR13(E))** The Preventix system should provide audio notifications for upcoming appointments and health alerts. This functionality should be enabled if and only if the user activates the audio notification setting.
- **(FR14(N))** The system should provide AI-based appointment suggestions based on availability and patient history.
- **(FR15(E))** The system should send automatic notifications for upcoming appointments.
- **(FR16(N))** The Preventix system could provide a search feature to locate healthcare professionals based on specialty, location, and availability.
- **(FR17(N))** The Preventix system could provide a symptom tracker to log and analyze health data over time.
- **(FR18(E))** The Preventix system could provide medical alerts based on personal health data and risk factors.
- **(FR19(N))** The Preventix system could provide personalized health tips and preventive recommendations based on users' medical history and lifestyle.
- **(FR20(E))** The Preventix system could provide the ability to reschedule appointments with ease.
- **(FR21(E))** The Preventix system could provide the ability to book, view, and modify appointments for multiple family members under a single account.

