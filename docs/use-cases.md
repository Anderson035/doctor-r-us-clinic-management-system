# Doctor-R-Us Clinic Management System
## System Use Cases

### 1. Introduction

This document describes the primary use cases identified during the design of the proposed Doctor-R-Us Clinic Management System.

Use cases explain how different users interact with the system to complete specific tasks. They help define system functionality and clarify the responsibilities of each user.

The project identified three primary use cases:

1. Schedule an Appointment for a Patient.
2. Doctor Views Their Schedule.
3. Admin Adds a New Patient.

### 2. Use Case #1 – Schedule an Appointment for a Patient

**Primary Actor:** Receptionist

**Objective:** Allow a receptionist to schedule an appointment for an existing patient.

**Preconditions:**
- The receptionist is logged into the system.
- The patient has an existing record in the system.

**Main Flow:**
1. The receptionist selects the appointment scheduling option.
2. The system prompts the receptionist to enter the patient's information.
3. The receptionist selects the patient.
4. The system prompts for the preferred appointment day and time.
5. The receptionist selects an available appointment opening.
6. The system displays the appointment details.
7. The receptionist confirms the appointment.
8. The system saves the appointment and displays a confirmation message.

**Alternative Flow:**
- If the patient does not have an existing record, the receptionist must register the patient before scheduling.
- If the selected appointment time is unavailable, the receptionist must select another available opening.
- If the receptionist cancels the process, the system returns to the appropriate previous screen.

**Expected Outcome:** The appointment is successfully recorded in the system without creating a doctor scheduling conflict.

### 3. Use Case #2 – Doctor Views Their Schedule

**Primary Actor:** Doctor

**Objective:** Allow a doctor to view their weekly appointment schedule.

**Preconditions:**
- The doctor is registered as a system user.
- The doctor has successfully logged into the system.

**Main Flow:**
1. The doctor logs into the system.
2. The system displays the homepage.
3. The doctor selects the Doctor's Schedule and Appointments section.
4. The system retrieves the doctor's weekly schedule.
5. The system displays the schedule in a time-grid format.
6. The doctor selects an appointment to view additional information.
7. The system displays relevant appointment details.

**Alternative Flow:**
- If no appointments are scheduled, the system displays a message indicating that no data is available.
- If the schedule cannot be loaded, the system displays an error message.
- If the doctor exits the appointment details, the system returns to the weekly schedule.

**Expected Outcome:** The doctor can review their weekly schedule and access relevant appointment information.

### 4. Use Case #3 – Admin Adds a New Patient

**Primary Actor:** Administrator

**Objective:** Allow an administrator to register a new patient in the clinic management system.

**Preconditions:**
- The administrator has successfully logged into the system.
- The administrator has permission to add patient records.

**Main Flow:**
1. The administrator logs into the system.
2. The system displays the homepage.
3. The administrator selects the Add New Patient option.
4. The system displays the patient registration form.
5. The administrator enters the patient's required information.
6. The system validates the entered information.
7. The administrator selects the Save Patient button.
8. The system creates a new patient record.
9. The system generates a unique patient ID.
10. The system displays a confirmation message indicating that the patient was successfully added.

**Alternative Flow:**
- If required information is missing, the system prompts the administrator to complete the necessary fields.
- If entered information is invalid, the system displays an error message.
- If the administrator selects Cancel, the registration process is discontinued.

**Expected Outcome:** A new patient record is successfully stored in the centralized database and assigned a unique patient ID.

**Individual Contribution:** This was the use case assigned to and developed by Anderson Baquiz as part of the original team project.

### 5. Summary of Use Cases

| Use Case | Primary Actor | Main Function |
|---|---|---|
| Schedule an Appointment | Receptionist | Schedule patient appointments |
| Doctor Views Their Schedule | Doctor | Review weekly appointments |
| Admin Adds a New Patient | Administrator | Register new patients |

### 6. Importance of Use Cases

Use cases helped the team identify how different employees would interact with the proposed system.

They also helped translate system requirements into practical user scenarios. By defining the actors, preconditions, main flows, alternative flows, and expected outcomes, the team established a clearer understanding of the system's intended behavior.

The three use cases covered important clinic operations: patient registration, appointment scheduling, and doctor schedule management.

### 7. Project Scope Note

These use cases describe the intended functionality of the proposed academic system. They represent system analysis and design documentation, not proof of a completed or deployed application.
