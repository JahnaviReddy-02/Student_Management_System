
# Student Management System

## Project Overview
The Student Management System is a Java-based application designed to manage student records efficiently. It uses JDBC to connect with a MySQL database and supports basic CRUD operations.

## Technologies Used
- Java
- Object-Oriented Programming (OOP)
- JDBC
- MySQL
- SQL

## Features
- Add new student records
- View all student records
- Search students by ID
- Update student details
- Delete student records

## Project Structure
Student_Management_System/
│
├── src/
│   └── com/
│       └── studentmanagement/
│           ├── DBConnection.java
│           ├── Student.java
│           ├── StudentDAO.java
│           └── Main.java
│
├── database.sql
└── README.md

## Database Details
Database Name: student_management

Table Name: students

Columns:
- id
- name
- email
- course

## Setup Instructions
1. Install Java JDK.
2. Install MySQL.
3. Execute the database.sql script.
4. Add MySQL Connector/J to the Java project.
5. Configure database credentials in DBConnection.java.
6. Run Main.java.

## Learning Outcomes
- Java programming and OOP concepts
- JDBC connectivity
- SQL database operations
- CRUD implementation
- Exception handling

## Project Status
Source code uploaded. Execution and testing pending.
