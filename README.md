# Doctor-R-Us Clinic Management System

**A Software Engineering Project — Clinic Appointment Scheduling and Patient Management**

## Project Overview

Doctor-R-Us is a proposed Clinic Management and Appointment Scheduling System designed to improve administrative operations within a medical clinic serving approximately 50 doctors.

The system is designed to centralize patient records, manage doctor schedules, simplify appointment scheduling, and improve the way clinic employees access and maintain information.

The project focuses on reducing scheduling conflicts, improving patient registration, maintaining organized medical records, and supporting secure access to clinic information.

**Project Type:** Software Engineering / Systems Analysis and Design  
**Development Methodology:** Agile Process Model  
**Architectural Style:** Data-Centered Architecture  
**Project Status:** Academic Design and Documentation Project

## Project Objectives

- Centralize patient information and medical records.
- Improve appointment scheduling and management.
- Prevent doctors from being double-booked.
- Allow authorized employees to access relevant patient information.
- Provide role-based access to system features.
- Improve the organization of doctor schedules and appointments.
- Protect sensitive patient information through security planning.

## Proposed System Features

### Patient Management
- Register new patients.
- Automatically generate unique patient identification numbers.
- Maintain patient contact and insurance information.
- Store previous medical records and conditions.
- Update existing patient information.

### Appointment Management
- Schedule appointments based on patient preferences.
- Display available appointment dates and times.
- Select doctors and appointment lengths.
- Prevent double-booking.
- Track check-in, check-out, cancellations, and missed appointments.

### Doctor Management
- Maintain doctor information and specialties.
- Store doctor working hours and availability.
- Display weekly schedules in a time-grid format.
- Allow doctors to view their own schedules.

### User Access and Security
- Username and password authentication.
- Role-based access control.
- Separate permissions for administrators, doctors, nurses, and receptionists.
- Automatic logout after 15 minutes of inactivity.
- Activity logging and nightly database backups.

## System Architecture

The project uses a **Data-Centered Architecture** with a centralized database serving as the primary storage location for clinic information.

The database is intended to maintain patient records, appointments, doctor schedules, and user credentials.

Authorized employees interact with the system according to their assigned permissions.

## Development Methodology

The team selected the **Agile Process Model** because of its flexibility and emphasis on continuous feedback.

The project was organized into smaller deliverables, allowing team members to work on individual components, review progress, and improve documentation throughout development.

## Use Cases

The project includes three primary use cases:

| Use Case | Primary Actor |
|---|---|
| Schedule an Appointment for a Patient | Receptionist |
| Doctor Views Their Schedule | Doctor |
| Admin Adds a New Patient | Administrator |

### My Individual Contribution

**Anderson Baquiz**

My individual use case was **Admin Adds a New Patient**.

This use case documents the administrator's workflow for registering a new patient, including:

- Entering patient personal and contact information.
- Recording insurance information and policy numbers.
- Validating submitted information.
- Generating a unique patient ID.
- Saving patient information to the centralized database.
- Displaying a successful registration confirmation.

Additional contributions included approximately 33% of the project requirements, participation in selecting the Agile Process Model, and contributions to the testing and security plans.

## Testing Strategy

The proposed testing strategy includes:

- Unit Testing
- White-Box Testing
- Basis Path Testing
- Class Testing
- Behavioral Testing
- Integration Testing
- Interface Testing
- System Testing
- Black-Box Testing
- Security Testing
- User Acceptance Testing

These testing approaches were selected to evaluate individual components, interactions between system components, overall functionality, and security requirements.

## Security Planning

The security plan addresses several measures intended to protect sensitive clinic information:

- Secure password hashing.
- Role-based access control.
- User activity logging.
- Automatic session termination.
- Nightly database backups.
- Input validation.
- Threat modeling and misuse cases.

## System Diagrams

The following diagrams illustrate the system's use cases, class structure, and overall architecture.

### Use Case 1 – Schedule an Appointment
![Use Case 1 - Schedule an Appointment](diagrams/use-case-1-schedule-appointment.png)

### Use Case 2 – Doctor Views Their Schedule
![Use Case 2 - Doctor Views Their Schedule](diagrams/use-case-2-doctor-schedule.png)

### Use Case 3 – Admin Adds a New Patient
![Use Case 3 - Admin Adds a New Patient](diagrams/use-case-3-admin-adds-patient.png)

### Class Diagram
![Class Diagram](diagrams/class-diagram.png)

### Architectural Context Diagram
![Architectural Context Diagram](diagrams/architectural-context-diagram.png)

## Repository Structure

```text
doctor-r-us-clinic-management-system/
│
├── README.md
│
├── docs/
│   ├── project-overview.md
│   ├── requirements.md
│   ├── process-model.md
│   ├── use-cases.md
│   ├── security-plan.md
│   ├── testing-plan.md
│   └── executive-summary.md
│
├── diagrams/
│   ├── use-case-diagram-1.png
│   ├── use-case-diagram-2.png
│   ├── use-case-diagram-3.png
│   ├── class-diagram.png
│   └── architectural-context.png
│
└── screenshots/
    └── project-preview.png
```

*Note: Repository files and diagrams will be added as the documentation is organized and verified.*

## Project Team

- Anderson Baquiz
- Brandon Trautman
- Christopher Granados

## Project Background

This project was completed as part of a college Software Engineering course. It provided experience with software development methodologies, requirements engineering, use-case modeling, architectural design, security planning, and software testing strategies.

**Important:** This repository documents the original academic system design. It does not represent a fully implemented or deployed clinic management application.

## Project Limitations and Future Improvements

This project focused on the planning, analysis, and design of a proposed clinic management system. The system was not developed into a fully functional application during the project.

Potential future improvements include:

- Developing a functional application with a user-friendly interface.
- Implementing a centralized database for patient and appointment information.
- Integrating secure authentication and role-based access control.
- Adding automated appointment reminders and notifications.
- Developing reporting features for clinic administrators.
- Conducting additional usability, performance, and security testing.
