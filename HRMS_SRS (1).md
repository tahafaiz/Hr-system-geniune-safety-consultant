# Software Requirements Specification (SRS)

## Project Title: Human Resource Management System (HRMS)

## 1. Introduction

The Human Resource Management System (HRMS) is a web-based application
designed to automate and simplify HR activities. It provides a
centralized platform for managing employee records, GPS-based
attendance, leave requests, recruitment, and payroll. The system reduces
manual work, minimizes errors, and ensures secure management of
organizational information.

## 2. Project Scope

The system will provide the following features: - Employee record
management. - GPS-based attendance check-in and check-out. - Workplace
location verification. - Leave application, approval, and balance
tracking. - Public careers portal for job applications. - Recruitment
and candidate management. - Candidate-to-employee conversion without
duplication. - Automatic monthly salary calculation and payslip
generation.

## 3. User Roles

1.  **Administrator:** Manages users, roles, permissions, and system
    settings.
2.  **HR Manager:** Manages employees, attendance, leaves, recruitment,
    and payroll.
3.  **Employee:** Views personal records, marks attendance, applies for
    leave, and downloads payslips.
4.  **Job Applicant:** Views vacancies and submits job applications.

## 4. Functional Requirements

-   The system shall provide secure login and role-based access.
-   The system shall allow HR managers to manage employee records.
-   Employees shall mark attendance using GPS verification.
-   Employees shall submit leave requests.
-   HR managers shall approve or reject leave requests.
-   The system shall maintain leave balances.
-   Applicants shall apply for jobs through the careers portal.
-   HR managers shall manage recruitment applications.
-   Selected candidates shall be converted into employee records without
    duplication.
-   The system shall calculate monthly salaries using attendance
    records.
-   The system shall generate and maintain employee payslips.

## 5. Non-Functional Requirements

-   **Security:** Protect employee information through authentication
    and access control.
-   **Performance:** Provide fast responses and efficient data
    processing.
-   **Reliability:** Maintain accurate and consistent records.
-   **Usability:** Provide a simple and user-friendly interface.
-   **Compatibility:** Support desktop, tablet, and mobile devices.
-   **Maintainability:** Use a modular structure for easy updates and
    maintenance.

## 6. Technology Requirements

  Component      Technology
  -------------- --------------------------------------------
  Frontend       HTML, CSS, JavaScript, React.js, Bootstrap
  Backend        PHP, Laravel
  Database       MySQL
  Local Server   XAMPP
  GPS            Browser Geolocation API
  Deployment     Online Web Hosting

## 7. Database Requirements

The system will maintain the following main database tables: - Users -
Roles - Employees - Departments - Attendance - Work Locations - Leave
Requests - Leave Balances - Job Vacancies - Candidates - Applications -
Payroll - Payslips

## 8. System Constraints

-   Internet connectivity is required for online access.
-   GPS attendance requires location permission.
-   Only authorized users can access protected modules.
-   Salary calculations depend on configured organizational payroll
    rules.
-   The system must prevent duplicate employee records.

## 9. Testing and Deployment

The system will be tested to ensure that all modules work correctly,
including authentication, employee management, GPS attendance, leave
management, recruitment, and payroll. After successful testing, the
application will be deployed to an online hosting server.

## 10. Expected Outcome

The expected outcome is a centralized and secure Human Resource
Management System that automates HR operations, reduces manual errors,
improves attendance monitoring, simplifies recruitment, and provides
accurate salary calculations and employee records.
