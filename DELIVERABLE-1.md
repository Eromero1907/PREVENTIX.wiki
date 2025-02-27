# Deliverable 1: Project Definition and Software Requirements
## Table of Contents
1. [Introduction](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#1-introduction)  
   1.1 [Purpose](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#11-purpose)  
   1.2 [Scope](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#12-scope)  
   1.3 [Product Overview](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#13-product-overview)  
   * 1.3.1 [Product Perspective](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#131-product-perspective)  
   * 1.3.2 [Product Functions](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#132-product-functions)  
   * 1.3.3 [User Characteristics](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#133-user-characteristics)  
   * 1.3.4 [Limitations](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#134-limitations)  
   1.4 [Definitions](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#14-definitions)  

2. [References](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#2-references)  

3. [Specific Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#3-specific-requierements)  
   3.1 [External Interface Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#31-external-interface-requirements)  
   3.2 [Functional Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#32-functional-requirements)  
   3.3 [Usability Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#33-usability-requirements)  
   3.4 [Performance Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#34-performance-requirements)  
   3.5 [Logical Database Requirements](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#35-logical-database-requirements)  
   3.6 [Design Constraints](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#36-design-constraints)  

4. [Video](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#4-video)  
5. [Project Management](https://github.com/Eromero1907/PREVENTIX/wiki/DELIVERABLE-1#5-project-management)  


## 1. Introduction
### 1.1 Purpose
Preventix is a preventive healthcare management solution designed to help users take control of their health by ensuring they stay on top of medical appointments, prescriptions, and preventive check-ups. Many individuals, due to busy schedules or lack of a structured system, miss critical health appointments or fail to follow through with prescribed treatments, leading to preventable health complications. To address this issue, Preventix provides an intelligent platform that integrates AI-powered appointment suggestions, automated reminders, and secure medical record storage. The system enables users to proactively manage their healthcare by offering timely notifications, easy access to medical history, and prescription tracking. By emphasizing prevention and consistency, Preventix helps users reduce health risks, improve long-term well-being, and make informed healthcare decisions.

### 1.2 Scope
We will develop a web application named Preventix, designed to help users efficiently manage their healthcare schedules and medical records. The software will include:  

* **Appointment Scheduling:** Users can book, view, and manage medical appointments.  
* **AI-Powered Appointment Suggestions:** Intelligent scheduling based on availability and medical history.  
* **Automated Reminders:** Timely notifications for upcoming appointments and prescription renewals.  
* **Medical History Management:** Secure storage and easy access to past medical records.  
* **Prescription Tracking:** Users can store and manage their medication schedules.  
* **Multi-Device Synchronization:** Seamless data access across multiple devices.  
* **Emergency Contact Alerts:** Notifications sent to designated contacts in urgent situations.  
* **Personalized Health Dashboard:** Displays key health metrics and upcoming appointments.  

Preventix aims to simplify healthcare management, enhance patient adherence to medical plans, and improve health outcomes by providing a user-friendly and intelligent digital solution.  

### 1.3 Product Overview
#### 1.3.1 Product Perspective

Preventix is a web application designed to centralize and optimize personal healthcare management. As a standalone digital health assistant, it operates independently and integrates seamlessly with modern web technologies for an intuitive user experience. The system will be developed using secure and scalable technologies, ensuring the confidentiality of user data. It will incorporate AI-driven appointment scheduling, cloud-based data storage, and automated reminders to improve healthcare adherence. By providing an intelligent, accessible, and user-friendly solution, Preventix will enable individuals to take proactive control of their healthcare, ensuring that medical visits, prescriptions, and health records are efficiently managed.  

#### 1.3.2 Product Functions

The Preventix system will:  

* Centralize medical appointment scheduling and management.  
* Provide AI-powered appointment recommendations.  
* Send automated reminders for appointments and medication schedules.  
* Store and manage medical records securely.  
* Allow users to track and access prescription details.  
* Enable emergency contact alerts for urgent situations.  
* Offer a personalized health dashboard with key insights.  
* Ensure data synchronization across multiple devices.  

By integrating these features, Preventix will help users stay on top of their healthcare needs with minimal effort, reducing the risk of missed appointments and improving overall health management.  

#### 1.3.3 User Characteristics

Our target users are:  

* **Busy Professionals:** Individuals with demanding schedules who need an efficient way to manage their medical appointments and prescriptions without disrupting their workflow.  

* **Patients with Chronic Conditions:** Users who require regular medical visits, prescription tracking, and health monitoring to maintain their well-being.  

* **Caregivers and Family Members:** Individuals managing healthcare for dependents, including elderly family members or children, who need an organized system for appointment scheduling and medical record access.  

* **Tech-Savvy Users:** People who prefer digital solutions for healthcare management and are comfortable using AI-powered recommendations and automated reminders.  

By addressing the needs of these user groups, Preventix ensures a seamless, proactive, and intelligent healthcare management experience.  

#### 1.3.4 Limitations

In developing Preventix, several limitations and quality requirements must be considered to ensure its effectiveness, security, and accessibility. Below are the key factors that will guide its development and help mitigate potential challenges.  

**Limitations for "Preventix"**  

1. **Regulatory Compliance:** The system must adhere to healthcare data privacy regulations, such as HIPAA or GDPR, which may restrict certain functionalities. Ensuring compliance is essential for protecting sensitive user data.  

2. **Hardware and Connectivity Constraints:** Users with older devices or limited internet access may experience reduced performance, particularly with real-time features like AI-powered appointment suggestions and cloud-based medical record storage.  

3. **Integration with External Systems:** Preventix may be limited by API constraints from third-party services such as electronic health record (EHR) systems, cloud storage providers, or telemedicine platforms. Some integrations may have usage quotas or require additional licensing.  

4. **Scalability and Performance:** High traffic during peak usage times, such as early mornings or before medical deadlines, may challenge the system’s responsiveness. Load balancing and optimization will be necessary to prevent slowdowns or downtime.  

5. **Audit and Data Accuracy:** Ensuring accurate and up-to-date medical information depends on user input and external system updates. Errors in medical history entries or missed synchronization with healthcare providers could affect decision-making.  

6. **Real-Time Synchronization:** Features like appointment reminders and emergency alerts rely on timely data updates. Any delay in synchronization across multiple devices or with healthcare systems could impact user experience and reliability.  

7. **Security and Privacy Considerations:** Preventix will handle sensitive healthcare information, requiring robust encryption, secure authentication, and access control mechanisms. Data breaches or unauthorized access must be prevented to maintain user trust.  

8. **Accessibility and Usability:** While Preventix aims for an intuitive interface, some users may have varying levels of technical proficiency. The system should include accessibility features such as screen reader support and high-contrast modes to accommodate diverse needs.  

By addressing these limitations, Preventix will ensure a reliable, secure, and user-friendly healthcare management experience.  

### 1.4 Definitions

| Acronym  | Definition |
|----------|------------|
| **AI** (Artificial Intelligence) | The simulation of human intelligence in machines, enabling tasks like learning, reasoning, and problem-solving. |
| **PWA** (Progressive Web App) | A web application that works offline, loads quickly, and provides a native app-like experience. |
| **UI/UX** (User Interface / User Experience) | UI focuses on the design and appearance of an application, while UX ensures a smooth and intuitive user experience. |
| **Frontend** | The part of a website or app that users interact with, built with technologies like HTML, CSS, and JavaScript. |
| **Backend** | The server-side of an application that handles logic, database management, and API interactions. |
| **API** (Application Programming Interface) | A set of rules that allows different software systems to communicate with each other. |
| **INS** (National Institute of Health) | A public institution dedicated to research, monitoring, and promoting public health policies. |


## 2. References  

The following sources provide supporting data and insights for the development of Preventix:  

**El País.** (2025, February 15). *La salud se consolida como la principal preocupación de los colombianos y desborda al Gobierno, al Congreso y a la Justicia.* Retrieved from [El País](https://elpais.com/america-colombia/2025-02-15/la-salud-se-consolida-como-la-principal-preocupacion-de-los-colombianos-y-desborda-al-gobierno-al-congreso-y-a-la-justicia.html).  
This article highlights the growing concern among Colombians regarding the healthcare system's challenges, emphasizing the need for innovative solutions like Preventix to address these issues.  

**Instituto Nacional de Salud (INS).** (n.d.). *Boletín Epidemiológico.* Retrieved from [INS](https://www.ins.gov.co/buscador-eventos/Paginas/Vista-Boletin-Epidemilogico.aspx).  
The INS provides updated weekly statistics on public health events in Colombia, underscoring the importance of preventive measures in healthcare.  

**Ministerio de Salud y Protección Social.** (n.d.). *Promoción y Prevención.* Retrieved from [Ministerio de Salud](https://www.minsalud.gov.co/salud/Paginas/Promoci%C3%B3nyPrevenci%C3%B3n.aspx).  
This source outlines the national strategies for health promotion and disease prevention, aligning with Preventix's mission to empower individuals in managing their health.  

**Observatorio Nacional de Salud.** (n.d.). *Carga de Enfermedad.* Retrieved from [INS](https://www.ins.gov.co/Direcciones/ONS/Paginas/Carga-de-Enfermedad.aspx).  
This resource provides insights into mortality rates and disease burden across different regions in Colombia, highlighting areas where preventive healthcare services like Preventix can make a significant impact.  

**Superintendencia Nacional de Salud.** (n.d.). *Cifras y estadísticas.* Retrieved from [Supersalud](https://www.supersalud.gov.co/es-co/nuestra-entidad/cifras-y-estadisticas).  
This source offers statistical information relevant to the healthcare sector, emphasizing the need for improved health services and preventive care solutions.  

These references collectively underscore the critical need for a platform like Preventix to enhance preventive healthcare and address the pressing health concerns in Colombia.

## 3. Specific Requierements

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

### **3.2 Functional Requirements**

- (FR01) If the user registers in the system, then Preventix shall provide the user with the ability to securely create an account with encrypted credentials.
- (FR02) If the user logs into the system, then Preventix shall provide the user with the ability to authenticate securely using encrypted credentials.
- (FR03) If the user wants to schedule, modify, or cancel a medical appointment, then Preventix shall provide the user with the ability to manage appointments accordingly.
- (FR04) If the user accesses the centralized dashboard, then Preventix shall provide the user with the ability to view and manage scheduled appointments.
- (FR05) If the user wishes to access their medical history, then Preventix shall provide the user with the ability to securely store and display past appointments, diagnoses, and treatments.
- (FR06) If the user needs to update personal information, then Preventix shall provide the user with the ability to manage their name, contact details, and emergency contacts.
- (FR07) If the user wants to configure notifications and privacy settings, then Preventix shall provide the user with the ability to update these settings.
- (FR08) If the user uploads medical documents that meet system requirements for format and size, then Preventix shall provide the user with the ability to store them securely.
- (FR09) If the user logs into the same account on multiple devices, then Preventix should provide the user with the ability to sync data seamlessly across devices.
- (FR10) If the user uploads valid prescription information, then Preventix should provide the user with the ability to store, view, and track prescriptions.
- (FR11) If the user pre-registers emergency contacts, then Preventix should provide the user with the ability to alert designated emergency contacts.
- (FR12) If the user provides relevant health data, then Preventix should provide the user with the ability to access a personalized health dashboard displaying key health metrics and appointment summaries.
- (FR13) If the user activates the audio notification setting, then Preventix should provide the user with the ability to receive audio notifications for upcoming appointments and health alerts.
- (FR14) If the user requires appointment recommendations, then Preventix should provide the user with the ability to receive AI-based suggestions based on availability and patient history.
- (FR15) If the user has an upcoming appointment, then Preventix should provide the user with the ability to receive automatic notifications as reminders.
- (FR16) If the user searches for healthcare professionals based on specialty, location, or availability, then Preventix could provide the user with the ability to find relevant professionals.
- (FR17) If the user logs health symptoms over time, then Preventix could provide the user with the ability to track and analyze symptom data.
- (FR18) If the user provides personal health data and risk factors, then Preventix could provide the user with the ability to receive medical alerts based on these factors.
- (FR19) If the user shares medical history and lifestyle information, then Preventix could provide the user with the ability to receive personalized health tips and preventive recommendations.
- (FR20) If the user wants to reschedule an appointment, then Preventix could provide the user with the ability to do so easily.
- (FR21) If the user manages appointments for multiple family members under a single account, then Preventix could provide the user with the ability to book, view, and modify appointments accordingly.

  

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

### 3.6 Design Constraints  

**Intuitive and Accessible Navigation**  
The Preventix application must include a navigation menu visible on all pages. Users should be able to easily return to the Dashboard from anywhere in the application. Breadcrumb navigation should be implemented so users always know their location within the system.  

**Visual Consistency and User Experience**  
Maintain consistent colors, fonts, and button styles across all pages to ensure a professional and cohesive interface. The color palette should align with Preventix's branding, promoting clarity and accessibility. Limit font usage to a maximum of two or three types to maintain readability and consistency.  

**Informative and Functional Dashboard**
The dashboard should provide a clear overview of the application’s features, including upcoming appointments, recent medical records, and prescription reminders. It must allow quick access to essential sections, such as "Schedule Appointment," "View Medical History," and "Prescription Management."  

**Accessibility and Usability**
Ensure that all text is easily readable by avoiding excessively small fonts and low-contrast text. Use intuitive icons to enhance understanding without relying solely on text descriptions. Forms should include clear labels and placeholders to guide users in entering the required information accurately.  

**User Feedback**
Whenever a user performs an action (e.g., scheduling an appointment, updating medical history, or uploading a document), they should receive a clear confirmation message or notification, either visual or audio-based (e.g., "Appointment successfully scheduled"). Error messages must be informative and specific, such as ❌ "Error: The selected time slot is no longer available".

## 4. Video
[Preventix Video](https://youtu.be/eJebqnTTSWU?si=wJvqVOD0-GHBEwQZ)

## 5. Project Management
* [Weekly 1 - 29/01/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-1)
* [Weekly 2 - 05/02/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-2)
* [Weekly 3 - 12/02/2025](https://github.com/Eromero1907/PREVENTIX/wiki/WEEKLY-3)
* [Retrospective 1](https://github.com/Eromero1907/PREVENTIX/wiki/RETROSPECTIVE-1)
