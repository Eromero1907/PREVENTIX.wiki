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

## 3.3 Usability Requirements

| ID   | Requirement | Validation Criteria |
|------|------------|---------------------|
| UR01 | The system must have a simple and intuitive design. | Users should be able to navigate the application easily without prior instructions. |
| UR02 | The system must use visually appealing elements with a professional medical theme. | The application should include high-quality UI components with a well-chosen color palette suitable for a healthcare environment. |
| UR03 | The system must allow users to quickly access important functions. | Key functions (appointment scheduling, medical history, reminders) should be accessible within a few clicks. |
| UR04 | The system must provide clear and readable typography. | The text should be easy to read to ensure a comfortable user experience, especially for individuals with visual impairments. |
| UR05 | The system must provide immediate feedback when a user performs an action. | Buttons, forms, and actions should provide real-time confirmation or error messages to ensure clarity. |

## 3.4 Performance Requirements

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
