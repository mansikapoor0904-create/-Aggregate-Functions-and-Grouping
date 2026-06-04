# -Aggregate-Functions-and-Grouping
Task 4: Aggregate Functions and Grouping

## Objective
The objective of this task is to learn and practice SQL aggregate functions and grouping using MySQL Workbench.

This task demonstrates:
- SUM()
- COUNT()
- AVG()
- GROUP BY

## Tools Used
- MySQL Workbench

## Database Used
Database Name: company

## Table Created
Table Name: employees

## SQL Concepts Practiced
1. COUNT() – Count total records
2. SUM() – Calculate total salary
3. AVG() – Find average salary
4. GROUP BY – Group records department-wise

## SQL Queries Used

### Create Database
```sql
CREATE DATABASE company;
Use Database
USE company;
Create Table
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);
Insert Data
INSERT INTO employees VALUES
(1, 'Rahul', 'IT', 50000),
(2, 'Aman', 'HR', 40000),
(3, 'Priya', 'IT', 60000),
(4, 'Neha', 'Sales', 45000),
(5, 'Karan', 'HR', 42000);
View Table
SELECT * FROM employees;
COUNT Function
SELECT COUNT(*) AS total_employees
FROM employees;
SUM Function
SELECT SUM(salary) AS total_salary
FROM employees;
AVG Function
SELECT AVG(salary) AS average_salary
FROM employees;
GROUP BY with COUNT
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department;
GROUP BY with SUM
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;
GROUP BY with AVG
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
Outcome

Learned how to summarize and analyze tabular data using aggregate functions and grouping in SQL.

Author

Mansi Kapoor
