# Hospital Management System API

The Hospital Management System API is a backend server developed using Node.js that provides various endpoints for managing a hospital's operations. It allows users to perform actions such as adding new users, retrieving user information, setting appointments, assigning nurses, and more.

## Prerequisites

In order to use the Hospital Management System API, the following dependencies must be installed:

- Node.js
- Express
- Cors
- MySQL

## Installation

To install the required dependencies, run the following command in your terminal:

```
npm install express cors mysql
```

## API Endpoints

The following are the available endpoints provided by the Hospital Management System API:

### 1. `/HospitalManagementSystem/add`

Adds a new user to the database.

- Method: GET
- Parameters:
  - email (string)
  - password (string)
  - userType (string)
  - departmentName (string)
- Response:
  - success: Returns the result of the query execution.

### 2. `/HospitalManagementSystem/addNewUser`

Adds a new user with additional information to the database.

- Method: GET
- Parameters:
  - email (string)
  - userType (string)
  - password (string)
  - address (string)
  - healthCareNumber (string)
  - gender (string)
  - contactNumber (string)
- Response:
  - success: Returns the result of the query execution.

### 3. `/HospitalManagementSystem/select`

Retrieves user information when logging in.

- Method: GET
- Parameters:
  - email (string)
  - password (string)
- Response:
  - data: Returns the user information.

### 4. `/HospitalManagementSystem/getDoctors`

Retrieves all doctors from the database.

- Method: GET
- Parameters: None
- Response:
  - data: Returns the list of doctors.

### 5. `/HospitalManagementSystem/getDoctorsAndNurses`

Retrieves all doctors and nurses from the database.

- Method: GET
- Parameters: None
- Response:
  - data: Returns the list of doctors and nurses.

### 6. `/HospitalManagementSystem/getNurses`

Retrieves all nurses from the database.

- Method: GET
- Parameters: None
- Response:
  - data: Returns the list of nurses.

### 7. `/HospitalManagementSystem/setAppointment`

Sets an appointment for a patient.

- Method: GET
- Parameters:
  - username (string)
  - appointments (string)
  - doctorName (string)
  - reasonForVisit (string)
- Response:
  - success: Returns the result of the query execution.

### 8. `/HospitalManagementSystem/setShift`

Sets a shift for a doctor or nurse.

- Method: GET
- Parameters:
  - username (string)
  - shift (string)
- Response:
  - success: Returns the result of the query execution.

### 9. `/HospitalManagementSystem/getAppointment`

Retrieves appointments for a patient.

- Method: GET
- Parameters:
  - username (string)
- Response:
  - data: Returns the list of appointments.

### 10. `/HospitalManagementSystem/getDepartments`

Retrieves all departments from the database.

- Method: GET
- Parameters: None
- Response:
  - data: Returns the list of departments.

### 11. `/HospitalManagementSystem/getPrescriptions`

Retrieves prescriptions for a patient.

- Method: GET
- Parameters:
  - username (string)
- Response:
  - data: Returns the list of prescriptions.

### 12. `/HospitalManagementSystem/getShiftsForNurse`

Retrieves shifts for a nurse.

- Method: GET
- Parameters:
  - nurseName (string)
- Response:
  - data: Returns the list of shifts.

### 13. `/HospitalManagementSystem/getShiftsForDoctor`

Retrieves shifts for a doctor.

- Method: GET
- Parameters:
  - doctorName (string)
- Response:
  - data: Returns the list of shifts.

### 14. `/HospitalManagementSystem/assignNurse`

Assigns a nurse to an appointment.

- Method: GET
- Parameters:
  - nurseName (string)
  - appointments (string)
  - notesForNurse (string)
- Response:
  - success: Returns the result of the query execution.

### 15. `/HospitalManagementSystem/assignPrescription`

Assigns a prescription to a patient.

- Method: GET
- Parameters:
  - prescription (string)
  - appointments (string)
  - referralNote (string)
- Response:
  - success: Returns the result of the query execution.

### 16. `/HospitalManagementSystem/getAppointmentsForDoctors`

Retrieves appointments for a doctor.

- Method: GET
- Parameters:
  - doctorName (string)
- Response:
  - data: Returns the list of appointments.

### 17. `/HospitalManagementSystem/getAppointmentsForNurses`

Retrieves appointments