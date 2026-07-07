# Employee CRUD Operations

A Java Full Stack Desktop Application developed using **Java Swing**, **JDBC**, and **MySQL** to perform Employee Management System operations.

The application allows users to manage employee records through a graphical user interface with complete CRUD (Create, Read, Update, Delete) functionality.

---

# Project Overview

This project demonstrates how Java Swing can be integrated with a MySQL database using JDBC.

The application provides a user-friendly interface where users can:

- Add Employee
- Update Employee
- Delete Employee
- Search Employee
- View All Employees

The data is permanently stored in a MySQL database.

---

# Technologies Used

### Frontend

- Java Swing
- AWT
- JTable
- JFrame
- JTextField
- JButton
- JOptionPane

### Backend

- Core Java
- JDBC (Java Database Connectivity)
- MySQL Database
- Object-Oriented Programming (OOP)

---

# Features

✅ Add New Employee

- Employee ID
- Employee Name
- Employee Role
- Employee Salary

---

✅ Update Employee

Modify employee details using Employee ID.

---

✅ Delete Employee

Delete an employee record permanently.

---

✅ Search Employee

Search employee using Employee ID.

---

✅ Display Employees

Display all employees inside JTable.

---

✅ Duplicate ID Validation

The system prevents duplicate employee IDs.

---

✅ Database Connectivity

All employee data is stored inside MySQL.

---

# Project Structure

```
EmployeeCRUDOperations
│
├── src
│   └── com
│       └── employees
│            │
│            ├── Employee.java
│            ├── EmployeeGUI.java
│            ├── EmployeeManager.java
│            ├── DatabaseHelper.java
│            └── Main.java
│
├── README.md
└── employee_db.sql
```

---

# Database

Database Name

```
employee_db
```

Table Name

```
employees
```

Create Table

```sql
CREATE TABLE employees(

id INT PRIMARY KEY,

name VARCHAR(100),

role VARCHAR(100),

salary DOUBLE

);
```

---

# Screens

The GUI contains

- Employee ID
- Employee Name
- Employee Role
- Employee Salary

Buttons

- Add
- Update
- Delete
- Search
- Show All
- Clear

Table

- ID
- Name
- Role
- Salary

---

# JDBC Connection

Example Connection

```java
String url = "jdbc:mysql://localhost:3306/employee_db";
String username = "root";
String password = "your_password";

Connection con = DriverManager.getConnection(url, username, password);
```

---

# How to Run

## Step 1

Clone Repository

```bash
git clone https://github.com/yourusername/EmployeeCRUDOperations.git
```

---

## Step 2

Open Project

Open the project in

- Eclipse
- IntelliJ IDEA
- NetBeans

---

## Step 3

Create Database

Create

```
employee_db
```

Import

```
employee_db.sql
```

---

## Step 4

Update DatabaseHelper.java

Change

```java
username
password
database name
```

according to your MySQL configuration.

---

## Step 5

Add MySQL JDBC Driver

Download

```
mysql-connector-j
```

Add it to your project build path.

---

## Step 6

Run

Run

```
Main.java
```

---

# Project Workflow

```
User

↓

Java Swing GUI

↓

EmployeeManager

↓

JDBC

↓

MySQL Database

↓

Return Result

↓

GUI Updates JTable
```

---

# Object-Oriented Concepts Used

- Classes
- Objects
- Constructors
- Encapsulation
- Getters & Setters
- ArrayList
- Iterators
- Exception Handling

---

# CRUD Operations

### Create

Insert new employee into database.

### Read

Load all employees from MySQL.

### Update

Modify employee information.

### Delete

Remove employee from database.

---

# Future Enhancements

- Login Authentication
- Admin Dashboard
- Search by Name
- Filter Employees
- Employee Photo
- Export to Excel
- Export to PDF
- Pagination
- Salary Statistics
- Charts
- Dark Theme

---

# Learning Outcomes

This project helped in understanding:

- Java Swing GUI Development
- Event Handling
- JTable
- JDBC
- SQL Queries
- MySQL Integration
- Object-Oriented Programming
- CRUD Operations
- Exception Handling
- Desktop Application Development

---

# Author

**VASMHI KARTHIK**

Java Full Stack Developer

---

# License

This project is developed for educational and learning purposes.
