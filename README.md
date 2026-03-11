 Employee Management System

This is a Spring Boot REST API project for managing employee data.
The application allows users to add employees, view all employees, and delete employees using REST endpoints.

 Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* H2 Database
* Maven
* Postman

 Features

* Add a new employee
* View all employees
* Delete an employee by ID
* REST API based backend system

 API Endpoints

 Get All Employees

GET /employees

 Add Employee

POST /employees

Example Request Body:
{
"name": "Rahul",
"email": "[rahul@gmail.com](mailto:rahul@gmail.com)",
"department": "IT"
}
 Delete Employee

DELETE /employees/{id}

## Project Structure

Controller → Handles API requests
Service → Contains business logic
Repository → Handles database operations
Entity → Represents database table

 Author

Harshit
