
## **Functional Requirements**
* User Management: Register, login, and profile management for both administrators and employees.
* Authentication: Verify user identity during login.
* Authorization: Restrict access to certain features based on user roles (admin/employee).
* Employee CRUD Operations: Create, read, update, and delete employee records.
* Admin CRUD Operations: Perform CRUD operations on employee records with full access.

## **Non-Functional Requirements**
* Performance: System should respond promptly to user requests even under high loads.
* Security: Implement encryption for sensitive data and secure authentication mechanisms.
* Scalability: System should be able to accommodate a growing number of users and data.
* Usability: Intuitive user interface with clear navigation and error handling.

## **Use Case**
* Admin Use Cases: Manage employees, view employee details, update employee information, delete employee records.
* Employee Use Cases: View own details, update personal information.

## **System Architecture **
* **Frontend**: Angular framework for the user interface.
* **Backend**: Spring Boot application handling business logic and data management.
* **Database**: PostgreSQL for storing employee data.

