# Doctor-R-Us Clinic Management System
## System Requirements

### 1. Introduction

This document outlines the functional and operational requirements identified for the proposed Doctor-R-Us Clinic Management System. The system was designed to support a clinic with approximately 50 doctors and multiple departments.

The requirements describe the expected behavior of the proposed system, including patient registration, appointment scheduling, doctor schedules, user access, and database management.

### 2. Patient Management Requirements

- **PAT-01:** The system must store patient names, addresses, city, state, ZIP code, phone numbers, fax numbers, cell numbers, and email addresses.
- **PAT-02:** The system must maintain separate fields for a patient's first and last name.
- **PAT-03:** The system must request a patient's name, mailing address, and phone or cell number before saving a record.
- **PAT-04:** The system must automatically generate a unique patient ID when a patient is registered.
- **PAT-05:** The system must allow receptionists, nurses, and administrators to add new patients.
- **PAT-06:** The system must allow authorized staff to update patient information, including addresses, phone numbers, and insurance details.
- **PAT-07:** The system must store patient insurance information and policy numbers.
- **PAT-08:** The system must store previous medical records or conditions.
- **PAT-09:** The system must validate entered patient information.
- **PAT-10:** The system must allow authorized users to search for and select existing patient records.

### 3. Appointment Management Requirements

- **APT-01:** The system must allow multiple appointments to be stored for each patient.
- **APT-02:** Each appointment must include a date, time, doctor, appointment length, and reason for the visit.
- **APT-03:** The system must record patient check-in times.
- **APT-04:** The system must record patient check-out times.
- **APT-05:** The system must track appointments that patients skip.
- **APT-06:** The system must track appointments that patients cancel.
- **APT-07:** The system must automatically prevent double-booking a doctor when two patients attempt to schedule an appointment at the same time.
- **APT-08:** The system must display available appointment openings filtered by the patient's preferred day and time.
- **APT-09:** The system must allow users to select an appointment date, time, length, and doctor.
- **APT-10:** The system must prompt users to enter the reason for the visit.
- **APT-11:** The system must display confirmation when an appointment is successfully scheduled.
- **APT-12:** The system must allow users to cancel the appointment scheduling process.

### 4. Doctor Schedule Requirements

- **DOC-01:** The system must store each doctor's name, doctor ID, working hours, and availability.
- **DOC-02:** The system must store doctors' emergency contact numbers and specialties.
- **DOC-03:** The system must display each doctor's weekly schedule in a time-grid view.
- **DOC-04:** Doctors must be able to view their own weekly schedules.
- **DOC-05:** Receptionists, administrators, and nurses must be able to view any doctor's weekly schedule.
- **DOC-06:** The system must display the doctor associated with each available appointment opening.
- **DOC-07:** Users must be able to view additional appointment details, including appointment time, patient name, reason for visit, and previous medical records or conditions.

### 5. User Authentication and Access Control

- **SEC-01:** Users must be able to log in using a username and password.
- **SEC-02:** Users must be able to log off the system.
- **SEC-03:** The system must deny access when invalid login credentials are entered and display an error message.
- **SEC-04:** The system must determine a user's role and permissions after login.
- **SEC-05:** Users must only be able to access features permitted by their assigned roles.
- **SEC-06:** Administrators must be able to add and inactivate users.
- **SEC-07:** Administrators must be able to change user passwords.
- **SEC-08:** The system must automatically log users out after 15 minutes of inactivity.
- **SEC-09:** Authorized receptionists, nurses, administrators, and doctors must be able to access patient medical records.

### 6. User Interface and System Feedback

- **UI-01:** The system must display a homepage after a successful login.
- **UI-02:** The homepage must include a selectable section titled "Doctor's Schedule and Appointments."
- **UI-03:** The homepage must include a selectable section titled "Add New Patient."
- **UI-04:** Selecting "Add New Patient" must display a patient registration form.
- **UI-05:** The patient registration form must include a "Save Patient" button.
- **UI-06:** The patient registration form must include a "Cancel" button.
- **UI-07:** The system must display confirmation when a patient is successfully added.
- **UI-08:** The homepage must include a selectable section titled "Schedule an Appointment."
- **UI-09:** The appointment scheduling process must provide prompts for the preferred day of the week and time of day.
- **UI-10:** The scheduling process must provide a "Confirm" button.
- **UI-11:** The scheduling process must provide a "Cancel" button.
- **UI-12:** After an appointment is confirmed, the system must redirect the user to the homepage.
- **UI-13:** The system must automatically redirect users to the homepage after a successful login.
- **UI-14:** The system must display a loading icon when data is loading or the user moves to another screen.
- **UI-15:** The system must display an error message when it fails to load.
- **UI-16:** The system must provide feedback explaining errors, possible corrections, or next steps.
- **UI-17:** The system must display "No data available" when no data is available.
- **UI-18:** The system must provide an "Exit" button to leave the Doctor's Schedule and Appointments section.
- **UI-19:** The system must provide an "Exit" button to return to the weekly schedule after viewing additional appointment information.

### 7. Database and Data Management Requirements

- **DB-01:** The system must use a centralized database to store system information and data.
- **DB-02:** The system must store information needed to generate reports about daily clinic activity.
- **DB-03:** The system must perform nightly backups of the centralized database after the clinic closes.
- **DB-04:** The system must support multiple users accessing the system simultaneously.

### 8. Development Methodology

The project selected the **Agile Process Model**. Agile was chosen because the clinic has multiple departments, approximately 50 doctors, and employees with different responsibilities.

The team identified the importance of gathering feedback throughout development. The Agile approach would allow the system to be developed in smaller sections, tested, and improved based on feedback. It would also provide flexibility if additional requirements were identified during development.

### 9. Project Scope Note

These requirements represent the proposed functionality documented for the academic project. They describe the intended system design and do not indicate that a fully operational clinic management application was implemented or deployed.
