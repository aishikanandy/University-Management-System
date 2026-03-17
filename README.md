## University Management System (SQL)

## Objective

- The goal of this project is to create a database for a University Management System that manages information about students, courses, and enrollments.
- This project will demonstrate the use of primary keys to uniquely identify records and foreign keys to establish relationships between tables.

## Tools Used

- SQL Server

## Database Structure

- # Students Table
  
- ○ StudentID(INT, Primary Key, Auto-increment)
- ○ FirstName(NVARCHAR(50), NOT NULL)
- ○ LastName(NVARCHAR(50), NOT NULL)
- ○ Email(NVARCHAR(100), NOT NULL)

  
- # Courses Table
  
- ○ CourseID(INT, Primary Key, Auto-increment)
- ○ CourseName(NVARCHAR(100), NOT NULL)
- ○ Credits(INT, NOT NULL)

  
- # Enrollments Table

- ○ EnrollmentID (INT, Primary Key, Auto-increment)
- ○ StudentID(INT, Foreign Key referencing Students)
- ○ CourseID(INT, Foreign Key referencing Courses)
- ○ EnrollmentDate (DATE)

## Key Concepts Used

- Primary Keys for unique identification
- Foreign Keys for relationships
- Data Integrity using constraints (NOT NULL, UNIQUE, CHECK)
- SQL Joins for combining data

## Features

- Add and manage students
- Manage courses and credits
- Track student enrollments
- Retrieve combined data using JOIN queries

## Sample Queries

- Retrieve Students
- Retrieve Courses
- Retrieve Enrollments with Student and Course Information

## Insights

- Tracks which students are enrolled in which courses
- Helps identify course popularity
- Demonstrates real-world relational database usage

## Author

Aishika Nandy
