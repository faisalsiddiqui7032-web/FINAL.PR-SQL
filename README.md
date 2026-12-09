# University Course Management System

## Project Overview

The **University Course Management System** is a MySQL database project designed to manage university information, including students, departments, courses, instructors, and enrollments.

This project demonstrates SQL concepts such as database creation, CRUD operations, filtering, sorting, joins, subqueries, aggregate functions, date and string functions, window functions, and CASE expressions.

## Technologies Used

- MySQL 8.0+
- MySQL Workbench
- SQL

## Database Name

`UniversityDB`

## Database Tables

The database contains five main tables:

| Table Name | Description |
|---|---|
| Departments | Stores department information |
| Students | Stores student details |
| Courses | Stores course information |
| Instructors | Stores instructor details and salaries |
| Enrollments | Stores student course enrollment records |

## Project Structure

```text
University-Course-Management-System/
│
├── README.md
│
└── University_Course_Management.sql
```

## SQL Concepts Covered

### 1. Database and Table Creation
- CREATE DATABASE
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- AUTO_INCREMENT
- UNIQUE
- NOT NULL

### 2. CRUD Operations
- INSERT
- SELECT
- UPDATE
- DELETE

### 3. Filtering and Sorting
- WHERE
- ORDER BY
- LIMIT

### 4. Aggregate Functions
- COUNT()
- AVG()
- MAX()
- GROUP BY
- HAVING

### 5. Joins
- INNER JOIN
- LEFT JOIN

### 6. Subqueries
- Nested SELECT queries
- IN operator
- Aggregate subqueries

### 7. Date and String Functions
- YEAR()
- MONTH()
- MONTHNAME()
- DATE_FORMAT()
- CONCAT()
- CONCAT_WS()
- UPPER()

### 8. Window Functions
- COUNT() OVER()
- ORDER BY
- PARTITION BY
- Running Total

### 9. CASE Expression
- CASE
- WHEN
- THEN
- ELSE
- END

## Sample Data

The project includes sample records:

- 5 initial departments
- 12 initial students
- 10 initial courses
- 7 initial instructors
- 20 initial enrollments

Additional sample records are inserted to demonstrate CRUD operations.

## How to Run the Project

1. Install MySQL 8.0 or higher.
2. Open MySQL Workbench.
3. Connect to your MySQL server.
4. Open `University_Course_Management.sql`.
5. Copy or open the complete SQL script.
6. Execute the script.
7. Refresh the Schemas panel.
8. Select the `UniversityDB` database.
9. Run the queries and check the results.

**Note:** The SQL script starts by dropping the existing `UniversityDB` database and recreating it. Running it again will reset the database and its data.

## Project Objectives

- Understand relational database management.
- Practice SQL queries using real-world scenarios.
- Learn relationships between multiple tables.
- Perform CRUD operations.
- Retrieve information using joins and subqueries.
- Analyze data using aggregate and window functions.
- Apply conditional logic using CASE expressions.

## Author

**Name:** FAISAL

**Project:** University Course Management System

**Technology:** MySQL

## Conclusion

This project provides practical experience in SQL and relational database management. It demonstrates how to create, manage, retrieve, update, and analyze university data using MySQL.

