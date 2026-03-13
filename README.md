# Student Management System - Spring Boot

A RESTful backend application built using Spring Boot that manages student records.

## Tech Stack

- Java
- Spring Boot
- Spring Data JPA
- Maven
- MySQL
- Lombok
- Swagger (optional)

## Architecture

The project follows a layered architecture:

Controller → Service → Repository → Database

DTO and Mapper layers are used to separate API models from database entities.

## Features

- Create Student
- Get All Students
- Get Student by ID
- Get Student by Email
- Update Student
- Delete Student
- Pagination
- Validation
- Global Exception Handling
- Logging
- Proper HTTP Status Responses

## API Endpoints

POST /students  
GET /students  
GET /students/{id}  
GET /students/email/{email}  
PUT /students/{id}  
DELETE /students/{id}  
GET /students/page?page=0&size=5

## Running the Project

Clone the repository
