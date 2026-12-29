# Doctor-R-Us — Project Overview

## 1. Introduction

Doctor-R-Us is a proposed Clinic Management and Appointment Scheduling System designed to improve administrative operations within a medical clinic serving approximately 50 doctors.

The system aims to centralize patient information, simplify appointment scheduling, organize doctor availability, and provide authorized clinic employees with access to essential information.

This project was completed as part of a college Software Engineering course. The team applied software engineering methodologies to analyze system requirements, design system workflows, select an architectural model, and establish security and testing strategies.

## 2. Problem Statement

Managing patient information and scheduling appointments across a medical clinic can become challenging when information is maintained through disconnected processes.

Without a centralized system, clinic employees may experience difficulties organizing patient records, tracking appointments, managing doctor availability, and maintaining accurate information.

Scheduling conflicts, including double-booked appointments, can also disrupt clinic operations and negatively affect the patient experience.

Doctor-R-Us proposes a centralized solution to address these challenges by organizing patient records, appointment information, doctor schedules, and employee access within one system.

## 3. Project Objectives

The primary objectives of Doctor-R-Us are:

- Centralize patient records and personal information.
- Simplify patient registration and information management.
- Improve appointment scheduling and availability tracking.
- Prevent doctors from being double-booked.
- Maintain organized doctor schedules.
- Track patient check-in, check-out, cancellations, and missed appointments.
- Provide secure access based on employee roles.
- Maintain patient insurance information and medical history.
- Support reliable data storage and database backups.

## 4. Intended System Users

The proposed system supports four primary employee roles.

### Administrators
- Register new patients.
- Manage employee accounts.
- Add or deactivate system users.
- Reset user passwords.
- Oversee system access and security.

### Receptionists
- Register and update patient information.
- Schedule patient appointments.
- View doctor availability and weekly schedules.
- Manage appointment-related information.

### Doctors
- View their individual weekly schedules.
- Review appointment information.
- Access relevant patient medical records and visit details.

### Nurses
- Access authorized patient information.
- View doctor schedules.
- Assist with patient record management.

Access to system information and features is determined by assigned user permissions.

## 5. System Scope

The proposed Doctor-R-Us system includes the following functional areas:

**Patient Management**
- Patient registration and identification.
- Personal and contact information.
- Insurance information and policy numbers.
- Previous medical records and conditions.

**Appointment Management**
- Appointment scheduling.
- Doctor and time-slot selection.
- Appointment cancellations and missed appointments.
- Patient check-in and check-out tracking.
- Prevention of scheduling conflicts.

**Doctor Management**
- Doctor identification and contact information.
- Medical specialties.
- Working hours and availability.
- Weekly appointment schedules.

**System Security**
- Username and password authentication.
- Role-based access control.
- Password hashing.
- User activity logging.
- Automatic logout after inactivity.
- Database backups.

## 6. Development Methodology

The team selected the Agile Process Model.

Agile was chosen because the proposed system would support multiple departments, approximately 50 doctors, and different employee roles.

The methodology allows development to be divided into smaller sections, with opportunities to review progress, receive feedback, and accommodate changing requirements.

The team organized the project into individual deliverables, including use cases, requirements, architectural design, security planning, and testing documentation.

## 7. System Architecture

Doctor-R-Us uses a proposed Data-Centered Architecture.

A centralized database serves as the primary storage location for patient information, appointment records, doctor schedules, and employee credentials.

System users interact with the centralized database through the application's functions, with access restricted according to their assigned permissions.

This architecture was selected to support:
- Data consistency.
- Reduced data duplication.
- Centralized information management.
- Component independence.
- Reliable database backups.

## 8. Project Deliverables

The original academic project included:

- Agile Process Model selection.
- Functional and system requirements.
- Three documented use cases.
- Use-case diagrams.
- Class diagram.
- Data-centered architectural design.
- Architectural context diagram.
- Software testing plan.
- Security plan.
- Executive summary.

## 9. Individual Contribution

**Anderson Baquiz**

My primary individual use case was **Admin Adds a New Patient**.

This use case documented the administrator's process for registering new patients, including collecting personal information, recording insurance details, validating submitted information, generating a unique patient identification number, and saving patient records to the centralized database.

Additional contributions included:
- Approximately 33% of the project requirements.
- Development of the testing plan.
- Development of the security plan.
- Participation in selecting the Agile Process Model.
- Participation in weekly team progress meetings.

## 10. Project Status

Doctor-R-Us was completed as an academic Software Engineering design and documentation project.

The original deliverables describe the proposed system's requirements, workflows, architecture, security measures, and testing strategies.

The project does not represent a fully implemented or deployed application. Any future software implementation would be considered an extension of the original academic project.
