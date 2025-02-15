# Deliverable 1: Project Definition and Software Requirements
## Table of Contents

## 1. Introduction
### 1.1 Purpose

### 1.2 Scope

### 1.3 Product Overview
**1.3.1 Product Perspective**

**1.3.2 Product Functions**

**1.3.3 User Characteristics**

**1.3.1 Limitations**

### 1.4 Definitions

### 3.1 External Interface Requirements
| Item Name                          | Purpose Description                                                 | Source of Input or Destination of Output           | Valid Range, Accuracy, and/or Tolerance | Units of Measure | Response Time | Relationships with Other Inputs/Outputs | Screen Formats/Organization | Window Formats/Organization | Data Formats | Command Formats | Confirmation Messages |
|------------------------------------|------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------|----------------|--------------|---------------------------------|-----------------------------|----------------------------|--------------|----------------|----------------------|
| **Appointment Setting Interface**   | Allows users to schedule and manage medical appointments         | Input from user; output to system database       | Valid appointment data, correct format | Date, time     | <5 sec       | Related to appointment scheduling          | Appointment booking form     | Integrated into dashboard   | JSON        | HTTP API request | "Appointment scheduled successfully" |
| **Notification System Interface**  | Sends reminders via email and SMS                                | Input from system; output to email/SMS provider  | Valid recipient, valid message format  | Text, timestamp | <5 sec       | Related to appointment reminders          | Notification settings        | Integrated into user profile | JSON        | HTTP POST request | "Reminder sent successfully" |
| **Authentication Interface**       | Allows users to log in with third-party authentication providers  | Input from OAuth providers; output to system     | Valid OAuth token, correct user data   | Text, tokens   | <3 sec       | Related to user authentication            | Login page                   | Authentication pop-up       | JSON        | OAuth 2.0 request | "Login successful" |
| **Medical Information API**        | Retrieves doctor and hospital information                        | Input from National Health Database; output to users | Valid doctor credentials, up-to-date info | Text, links    | <3 sec       | Related to doctor selection and search    | Search results               | Integrated into search page | JSON        | HTTP GET request | "Doctor information loaded" |
| **Document Upload Interface**      | Allows users to upload medical documents                         | Input from user; stored in cloud storage        | PDF, JPG, PNG formats; max 5MB         | File size      | <5 sec       | Related to medical history management     | File upload section          | Integrated into dashboard   | JSON, Binary | HTTP POST request | "File uploaded successfully" |
| **User Profile Interface**         | Allows users to manage their personal information and settings   | Input from user; stored in system database      | Valid personal data format             | Text           | <3 sec       | Related to authentication and appointments | Profile settings section     | Integrated into user profile | JSON        | HTTP POST request | "Profile updated successfully" |
| **Medical Record Interface**       | Provides access to user medical history                         | Input from system database; output to user      | Valid medical records, encrypted data  | Text, dates    | <4 sec       | Related to appointment history and prescriptions | Medical history section | Integrated into dashboard | JSON        | HTTP GET request | "Medical records loaded successfully" |
| **Prescription Interface**         | Allows users to view and manage their prescriptions              | Input from doctors, stored in system database   | Valid prescriptions, active medications | Text, dates    | <3 sec       | Related to medical records and pharmacy services | Prescription list         | Integrated into dashboard | JSON        | HTTP GET request | "Prescriptions loaded successfully" |


### 3.3 Usability Requirements

| ID   | Requirement | Validation Criteria |
|------|------------|---------------------|
| UR01 | The system must have a simple and intuitive design. | Users should be able to navigate the application easily without prior instructions. |
| UR02 | The system must use visually appealing elements with a professional medical theme. | The application should include high-quality UI components with a well-chosen color palette suitable for a healthcare environment. |
| UR03 | The system must allow users to quickly access important functions. | Key functions (appointment scheduling, medical history, reminders) should be accessible within a few clicks. |
| UR04 | The system must provide clear and readable typography. | The text should be easy to read to ensure a comfortable user experience, especially for individuals with visual impairments. |
| UR05 | The system must provide immediate feedback when a user performs an action. | Buttons, forms, and actions should provide real-time confirmation or error messages to ensure clarity. |

### 3.4 Performance Requirements

| Code  | Requirement | Definition |
|-------|------------|------------|
| PR001 | Concurrent Users Support | The system shall support up to 500 concurrent users without performance degradation. This ensures a stable and responsive application under normal and peak usage scenarios. |
| PR002 | Response Time for Key Actions | The system shall process appointment scheduling, medical history retrieval, and reminders within 3 seconds under normal load conditions. This ensures a smooth user experience. |
| PR003 | Secure Data Storage Capacity | The application shall handle up to 100 medical records and appointment logs without impacting performance. This ensures scalability for patient data. |
| PR004 | Notification Delivery Time | The system shall deliver reminders and alerts (both visual and audio) within 3 seconds after being triggered. This ensures timely notifications for users. |
| PR005 | AI Appointment Suggestions Speed | The AI-based appointment recommendation system shall generate suggestions within 2 seconds based on user preferences and availability. |

### 3.5 Logical Database Requirements

| Code  | Complete Requirement | Types of Information Used | Frequency of Use | Access Capabilities | Data Entities and Relationships | Integrity Constraints |
|-------|----------------------|--------------------------|-----------------|----------------------|--------------------------------|----------------------|
| **LDR01** | The system shall store user account information securely. | Name (String), Email (String), Password (Hashed) | High for reads (logins); medium for writes (registrations, updates) | Users can create and manage accounts; Admins have full access | `User` | Email must be unique; Passwords must be stored securely |
| **LDR02** | The system shall store and manage medical appointments. | Patient ID (UUID), Doctor ID (UUID), Date (DateTime), Status (String) | High for reads (checking appointments); medium for writes (scheduling, updating) | Users can book, modify, and cancel appointments; Doctors manage availability | `Appointment` (related to `User` and `Doctor`) | Appointments cannot overlap; Status must be updated in real-time |
| **LDR03** | The system shall store users' medical history securely. | User ID (UUID), Diagnosis (Text), Prescriptions (Text), Treatment Notes (Text) | High for reads (medical history access); low for writes (occasional updates) | Users can read medical history; Doctors can update records | `MedicalRecord` (related to `User` and `Doctor`) | Data must be encrypted and accessible only to authorized users |
| **LDR04** | The system shall store and track reminders for scheduled appointments. | Reminder ID (UUID), User ID (UUID), Appointment ID (UUID), Timestamp (DateTime), Delivery Status (String) | High for writes (sending reminders); medium for reads (viewing logs) | Users receive reminders; The system tracks reminder delivery status | `Reminder` (related to `Appointment` and `User`) | Reminders must be sent at least 24 hours before the appointment |
| **LDR05** | The system shall store prescription information securely. | Prescription ID (UUID), User ID (UUID), Doctor ID (UUID), Medication Details (Text), Date Issued (DateTime) | Medium for reads (viewing prescriptions); low for writes (prescribing medication) | Users can view prescriptions; Doctors can issue prescriptions | `Prescription` (related to `User` and `Doctor`) | Prescriptions cannot be modified once issued |
