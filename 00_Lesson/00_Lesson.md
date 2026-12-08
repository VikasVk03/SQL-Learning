# Q: teach me crud query in mysql from beginner to advanced.

Absolutely. Let’s learn **MySQL CRUD from beginner → intermediate → advanced**, in a way that is useful for both **interviews and real backend development**.

We’ll use one practical database throughout: an **Employee Management System**.

---

# MySQL CRUD — Beginner to Advanced

## 0. What is CRUD?

CRUD stands for:

| Operation | SQL | Purpose |
|---|---|---|
| **C**reate | `INSERT` | Add data |
| **R**ead | `SELECT` | Retrieve data |
| **U**pdate | `UPDATE` | Modify data |
| **D**elete | `DELETE` | Remove data |

Think of a table like an Excel sheet:

```text
employee
------------------------------------------------
id | name   | age | department | salary
------------------------------------------------
1  | Rahul  | 25  | IT         | 50000
2  | Priya  | 28  | HR         | 60000
3  | Amit   | 24  | IT         | 45000
```

CRUD means:

```text
CREATE → Add Rahul
READ   → Find Rahul
UPDATE → Change Rahul's salary
DELETE → Remove Rahul
```

---

# Part 1 — Create the Database

First create a database.

```sql
CREATE DATABASE company;
```

Select it:

```sql
USE company;
```

Check databases:

```sql
SHOW DATABASES;
```

Check the current database:

```sql
SELECT DATABASE();
```

---

# Part 2 — Create a Table

Let's create our employee table.

```sql
CREATE TABLE employee (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary DECIMAL(10,2)
);
```

### Understand each part

```sql
id INT
```

`id` stores integers.

```sql
AUTO_INCREMENT
```

MySQL automatically generates:

```text
1
2
3
4
5
...
```

```sql
PRIMARY KEY
```

Uniquely identifies each employee.

```sql
name VARCHAR(100)
```

Stores text up to 100 characters.

```sql
salary DECIMAL(10,2)
```

Stores values such as:

```text
50000.00
72500.50
```

### Important

You previously used:

```sql
salary DOUBLE(10,2)
```

That produces a deprecation warning in newer MySQL versions.

For money, prefer:

```sql
DECIMAL(10,2)
```

---

# Part 3 — CREATE → INSERT

## 3.1 Insert one record

```sql
INSERT INTO employee
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

Notice that we don't provide `id`.

MySQL automatically creates it.

Result:

```text
id | name  | age | department | salary
1  | Rahul | 25  | IT         | 50000
```

---

## 3.2 Insert multiple records

Instead of:

```sql
INSERT INTO employee (...) VALUES (...);

INSERT INTO employee (...) VALUES (...);

INSERT INTO employee (...) VALUES (...);
```

you can do:

```sql
INSERT INTO employee
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000),
('Priya', 28, 'HR', 60000),
('Amit', 24, 'IT', 45000),
('Neha', 30, 'Finance', 75000),
('Vikas', 26, 'IT', 55000);
```

Now we have:

```text
id | name  | age | department | salary
------------------------------------------------
1  | Rahul | 25  | IT         | 50000
2  | Priya | 28  | HR         | 60000
3  | Amit  | 24  | IT         | 45000
4  | Neha  | 30  | Finance    | 75000
5  | Vikas | 26  | IT         | 55000
```

---

# Part 4 — READ → SELECT

This is the most important CRUD operation.

## 4.1 Get everything

```sql
SELECT * FROM employee;
```

`*` means all columns.

---

## 4.2 Get specific columns

Instead of:

```sql
SELECT * FROM employee;
```

you can write:

```sql
SELECT name, salary
FROM employee;
```

Result:

```text
name   | salary
----------------
Rahul  | 50000
Priya  | 60000
Amit   | 45000
Neha   | 75000
Vikas  | 55000
```

### Best practice

In real applications, don't blindly use:

```sql
SELECT *
```

when you only need a few columns.

Prefer:

```sql
SELECT id, name, department
FROM employee;
```

---

# Part 5 — READ with WHERE

`WHERE` filters records.

```sql
SELECT *
FROM employee
WHERE department = 'IT';
```

Result:

```text
Rahul
Amit
Vikas
```

---

## Find by ID

```sql
SELECT *
FROM employee
WHERE id = 3;
```

---

## Find employees older than 25

```sql
SELECT *
FROM employee
WHERE age > 25;
```

---

## Salary greater than 50,000

```sql
SELECT *
FROM employee
WHERE salary > 50000;
```

---

# Part 6 — SQL Comparison Operators

You'll use these constantly.

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` | Not equal |
| `<>` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater/equal |
| `<=` | Less/equal |

Example:

```sql
SELECT *
FROM employee
WHERE salary >= 50000;
```

---

# Part 7 — AND / OR

## AND

Both conditions must be true.

```sql
SELECT *
FROM employee
WHERE department = 'IT'
AND salary > 50000;
```

Meaning:

> Employees who work in IT AND earn more than 50,000.

---

## OR

Either condition can be true.

```sql
SELECT *
FROM employee
WHERE department = 'IT'
OR department = 'HR';
```

---

# Part 8 — IN

Instead of:

```sql
WHERE department = 'IT'
OR department = 'HR'
OR department = 'Finance'
```

use:

```sql
SELECT *
FROM employee
WHERE department IN ('IT', 'HR', 'Finance');
```

Much cleaner.

---

# Part 9 — BETWEEN

Find employees whose salary is between 40,000 and 60,000:

```sql
SELECT *
FROM employee
WHERE salary BETWEEN 40000 AND 60000;
```

You can also use it with age:

```sql
SELECT *
FROM employee
WHERE age BETWEEN 25 AND 30;
```

---

# Part 10 — LIKE

Useful for searching text.

## Name starts with R

```sql
SELECT *
FROM employee
WHERE name LIKE 'R%';
```

`%` means any number of characters.

Matches:

```text
Rahul
Ravi
Rohan
```

---

## Name ends with a

```sql
SELECT *
FROM employee
WHERE name LIKE '%a';
```

---

## Name contains "vi"

```sql
SELECT *
FROM employee
WHERE name LIKE '%vi%';
```

---

# Part 11 — NULL

Suppose some employees don't have a department.

You might think:

```sql
WHERE department = NULL
```

❌ Wrong.

Use:

```sql
SELECT *
FROM employee
WHERE department IS NULL;
```

For non-null:

```sql
SELECT *
FROM employee
WHERE department IS NOT NULL;
```

### Important interview question

Why doesn't this work?

```sql
department = NULL
```

Because `NULL` means **unknown/missing**, not an ordinary value.

---

# Part 12 — UPDATE

Now let's modify data.

Suppose Rahul's salary should become 60,000.

```sql
UPDATE employee
SET salary = 60000
WHERE id = 1;
```

Check:

```sql
SELECT *
FROM employee
WHERE id = 1;
```

---

# ⚠️ VERY IMPORTANT UPDATE RULE

Never casually write:

```sql
UPDATE employee
SET salary = 60000;
```

This updates **every employee**.

Before running an update, test the condition:

```sql
SELECT *
FROM employee
WHERE id = 1;
```

Then:

```sql
UPDATE employee
SET salary = 60000
WHERE id = 1;
```

This habit will save you from destroying production data.

---

# Part 13 — Update Multiple Columns

```sql
UPDATE employee
SET
    salary = 65000,
    department = 'Engineering'
WHERE id = 1;
```

---

# Part 14 — Update Using Existing Value

Increase Rahul's salary by 10%.

```sql
UPDATE employee
SET salary = salary * 1.10
WHERE id = 1;
```

Increase everyone in IT:

```sql
UPDATE employee
SET salary = salary * 1.10
WHERE department = 'IT';
```

This is an example of a **mass update**.

---

# Part 15 — DELETE

Delete employee with ID 3:

```sql
DELETE FROM employee
WHERE id = 3;
```

Check:

```sql
SELECT *
FROM employee;
```

---

# ⚠️ VERY IMPORTANT DELETE RULE

This:

```sql
DELETE FROM employee;
```

deletes **every row**.

So always be careful with:

```sql
DELETE
UPDATE
```

especially without `WHERE`.

---

# Part 16 — ORDER BY

Sort your results.

## Salary lowest → highest

```sql
SELECT *
FROM employee
ORDER BY salary ASC;
```

`ASC` = ascending.

---

## Highest salary first

```sql
SELECT *
FROM employee
ORDER BY salary DESC;
```

---

## Multiple sorting conditions

```sql
SELECT *
FROM employee
ORDER BY department ASC, salary DESC;
```

Meaning:

1. Sort by department
2. Within each department, highest salary first

---

# Part 17 — LIMIT

Get only 3 employees:

```sql
SELECT *
FROM employee
LIMIT 3;
```

Highest-paid employee:

```sql
SELECT *
FROM employee
ORDER BY salary DESC
LIMIT 1;
```

Second-highest salary:

```sql
SELECT *
FROM employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

---

# Part 18 — DISTINCT

Find unique departments:

```sql
SELECT DISTINCT department
FROM employee;
```

Result:

```text
IT
HR
Finance
```

---

# Part 19 — Aggregate Functions

These are extremely important.

## COUNT

How many employees?

```sql
SELECT COUNT(*)
FROM employee;
```

---

## SUM

Total salaries:

```sql
SELECT SUM(salary)
FROM employee;
```

---

## AVG

Average salary:

```sql
SELECT AVG(salary)
FROM employee;
```

---

## MAX

Highest salary:

```sql
SELECT MAX(salary)
FROM employee;
```

---

## MIN

Lowest salary:

```sql
SELECT MIN(salary)
FROM employee;
```

---

# Part 20 — GROUP BY

Suppose we want average salary by department.

```sql
SELECT department, AVG(salary)
FROM employee
GROUP BY department;
```

Result conceptually:

```text
department | avg_salary
-----------------------
IT         | 51666.67
HR         | 60000
Finance    | 75000
```

---

# Part 21 — GROUP BY + COUNT

How many employees are in each department?

```sql
SELECT department, COUNT(*) AS employee_count
FROM employee
GROUP BY department;
```

`AS` creates an alias.

Instead of:

```text
COUNT(*)
```

we get:

```text
employee_count
```

---

# Part 22 — HAVING

This is where many beginners get confused.

`WHERE` filters **rows**.

`HAVING` filters **groups**.

Example:

> Show departments having more than 2 employees.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employee
GROUP BY department
HAVING COUNT(*) > 2;
```

### Remember

```text
WHERE  → before grouping
GROUP BY
HAVING → after grouping
```

---

# Part 23 — JOINS

Now we move toward real-world SQL.

Create another table:

```sql
CREATE TABLE department (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    location VARCHAR(100)
);
```

Insert:

```sql
INSERT INTO department (name, location)
VALUES
('IT', 'Mumbai'),
('HR', 'Delhi'),
('Finance', 'Bangalore');
```

Ideally, our employee table would reference this department table through a foreign key.

For example:

```text
employee
-------------------------
id | name | department_id

department
-------------------------
id | name | location
```

This is **relational database design**.

---

# Part 24 — INNER JOIN

Suppose:

```text
employee
1 Rahul  1
2 Priya  2
3 Amit   1

department
1 IT     Mumbai
2 HR     Delhi
```

Query:

```sql
SELECT
    employee.name,
    department.name,
    department.location
FROM employee
INNER JOIN department
    ON employee.department_id = department.id;
```

Result:

```text
employee | department | location
--------------------------------
Rahul    | IT         | Mumbai
Priya    | HR         | Delhi
Amit     | IT         | Mumbai
```

### Core idea

```text
employee.department_id
        ↓
department.id
```

The `ON` condition tells MySQL how the tables are related.

---

# Part 25 — LEFT JOIN

```sql
SELECT
    employee.name,
    department.name
FROM employee
LEFT JOIN department
    ON employee.department_id = department.id;
```

A `LEFT JOIN` returns **all employees**, even if their department doesn't exist.

This is extremely common in backend applications.

---

# Part 26 — Subqueries

A query inside another query.

Find employees earning more than the average salary:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Think:

```text
Step 1:
SELECT AVG(salary)
FROM employee

        ↓

Step 2:
Find employees whose salary > that value
```

---

# Part 27 — CASE

SQL can perform conditional logic.

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 70000 THEN 'High'
        WHEN salary >= 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_level
FROM employee;
```

Result:

```text
name  | salary | salary_level
-----------------------------
Rahul | 65000  | Medium
Neha  | 75000  | High
Amit  | 45000  | Low
```

---

# Part 28 — CRUD with Transactions

Now we enter more advanced SQL.

Suppose you transfer money between two accounts.

You need:

```text
Account A - ₹1000
Account B + ₹1000
```

Both operations must succeed.

Otherwise you could have:

```text
Account A - ₹1000
Account B unchanged
```

That's bad.

Use a transaction:

```sql
START TRANSACTION;

UPDATE account
SET balance = balance - 1000
WHERE id = 1;

UPDATE account
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If something goes wrong:

```sql
ROLLBACK;
```

So:

```text
START TRANSACTION
       ↓
UPDATE
       ↓
UPDATE
       ↓
COMMIT
```

or:

```text
START TRANSACTION
       ↓
ERROR
       ↓
ROLLBACK
```

---

# Part 29 — Constraints

Real databases need rules.

Example:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT CHECK (age >= 18)
);
```

Here:

### `PRIMARY KEY`

```sql
id INT PRIMARY KEY
```

Unique identifier.

### `NOT NULL`

```sql
name VARCHAR(100) NOT NULL
```

Name must be provided.

### `UNIQUE`

```sql
email VARCHAR(255) UNIQUE
```

Two users cannot have the same email.

### `CHECK`

```sql
CHECK (age >= 18)
```

Prevents invalid ages.

---

# Part 30 — Foreign Keys

Example:

```sql
CREATE TABLE department (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Then:

```sql
CREATE TABLE employee (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id INT,
    salary DECIMAL(10,2),

    FOREIGN KEY (department_id)
        REFERENCES department(id)
);
```

Now MySQL understands:

```text
employee.department_id
        ↓
department.id
```

This gives **referential integrity**.

---

# Part 31 — Indexes

Suppose your table has:

```text
10 employees
```

Searching isn't a big deal.

But imagine:

```text
10 million employees
```

and you frequently do:

```sql
SELECT *
FROM employee
WHERE email = 'rahul@example.com';
```

An index can make this much faster.

```sql
CREATE INDEX idx_employee_email
ON employee(email);
```

Now MySQL can efficiently search the indexed column.

Check indexes:

```sql
SHOW INDEX FROM employee;
```

---

# Part 32 — EXPLAIN

One of the most important commands for advanced SQL.

```sql
EXPLAIN
SELECT *
FROM employee
WHERE department_id = 5;
```

It helps you understand how MySQL plans to execute the query.

You'll eventually learn concepts like:

```text
type
possible_keys
key
rows
filtered
Extra
```

This becomes important for **database performance optimization**.

---

# Part 33 — Pagination

Very common in backend APIs.

Suppose your API has:

```text
GET /employees?page=2&limit=10
```

SQL:

```sql
SELECT *
FROM employee
ORDER BY id
LIMIT 10 OFFSET 10;
```

For page 1:

```sql
LIMIT 10 OFFSET 0
```

Page 2:

```sql
LIMIT 10 OFFSET 10
```

Page 3:

```sql
LIMIT 10 OFFSET 20
```

But for very large datasets, `OFFSET` pagination can become inefficient.

Then you'll eventually learn **keyset/cursor pagination**.

Example:

```sql
SELECT *
FROM employee
WHERE id > 1000
ORDER BY id
LIMIT 10;
```

This is often much better for large tables.

---

# Part 34 — UPSERT

Sometimes you want:

> Insert if the record doesn't exist; otherwise update it.

MySQL supports:

```sql
INSERT INTO employee
(id, name, age, department, salary)
VALUES
(1, 'Rahul', 26, 'IT', 70000)
ON DUPLICATE KEY UPDATE
    salary = 70000,
    age = 26;
```

This is called an **upsert pattern**.

Very useful in backend systems.

---

# Part 35 — Soft Delete

In real applications, you often shouldn't physically delete data.

Instead of:

```sql
DELETE FROM employee
WHERE id = 5;
```

you might have:

```sql
ALTER TABLE employee
ADD COLUMN deleted_at DATETIME NULL;
```

Then:

```sql
UPDATE employee
SET deleted_at = NOW()
WHERE id = 5;
```

Normal query:

```sql
SELECT *
FROM employee
WHERE deleted_at IS NULL;
```

The record still exists, but is treated as deleted.

This is called a **soft delete**.

---

# Part 36 — Real Backend CRUD

Eventually your backend might have APIs like:

```text
POST   /employees
GET    /employees
GET    /employees/:id
PUT    /employees/:id
DELETE /employees/:id
```

These map roughly to:

```text
POST   → INSERT
GET    → SELECT
PUT    → UPDATE
DELETE → DELETE
```

For example:

### POST `/employees`

```sql
INSERT INTO employee
(name, age, department_id, salary)
VALUES (?, ?, ?, ?);
```

### GET `/employees/10`

```sql
SELECT *
FROM employee
WHERE id = ?;
```

### PUT `/employees/10`

```sql
UPDATE employee
SET
    name = ?,
    age = ?,
    salary = ?
WHERE id = ?;
```

### DELETE `/employees/10`

```sql
DELETE FROM employee
WHERE id = ?;
```

The `?` placeholders are important because backend applications should use **parameterized queries**, rather than constructing SQL by string concatenation.

---

# Your CRUD Cheat Sheet

Keep this handy:

```sql
-- CREATE
INSERT INTO employee (name, age, department, salary)
VALUES ('Rahul', 25, 'IT', 50000);


-- READ
SELECT *
FROM employee;


-- READ with condition
SELECT *
FROM employee
WHERE id = 1;


-- UPDATE
UPDATE employee
SET salary = 60000
WHERE id = 1;


-- DELETE
DELETE FROM employee
WHERE id = 1;
```

Then build on it:

```sql
WHERE
AND / OR
IN
BETWEEN
LIKE
IS NULL
ORDER BY
LIMIT
DISTINCT
COUNT
SUM
AVG
MIN
MAX
GROUP BY
HAVING
JOIN
SUBQUERY
CASE
TRANSACTION
INDEX
EXPLAIN
UPSERT
SOFT DELETE
```

---

# The Learning Path I Recommend

Don't try to memorize all of this at once.

### Level 1 — Absolute beginner

Master these:

```text
CREATE DATABASE
USE
CREATE TABLE
INSERT
SELECT
WHERE
UPDATE
DELETE
```

### Level 2 — Filtering

Master:

```text
AND
OR
IN
BETWEEN
LIKE
NULL
ORDER BY
LIMIT
```

### Level 3 — Data analysis

Master:

```text
COUNT
SUM
AVG
MIN
MAX
GROUP BY
HAVING
```

### Level 4 — Relational SQL

Master:

```text
PRIMARY KEY
FOREIGN KEY
INNER JOIN
LEFT JOIN
RIGHT JOIN
```

### Level 5 — Advanced

Master:

```text
Subqueries
CASE
Transactions
COMMIT
ROLLBACK
Indexes
EXPLAIN
CTEs
Window Functions
Views
Stored Procedures
Triggers
```

### Level 6 — Backend/database engineering

Then learn:

```text
Parameterized queries
Connection pools
Transactions in Node.js
Database migrations
Pagination
Cursor pagination
N+1 query problem
Query optimization
Index optimization
Deadlocks
Isolation levels
ACID
Normalization
Database design
```

---

## Let's make this hands-on

Since you're already working with MySQL, I recommend **not just reading these queries**.

We'll do it like a mini course:

**Lesson 1:** `INSERT` + `SELECT`  
**Lesson 2:** `WHERE` + filtering  
**Lesson 3:** `UPDATE` + `DELETE`  
**Lesson 4:** `ORDER BY` + `LIMIT`  
**Lesson 5:** `COUNT/SUM/AVG` + `GROUP BY`  
**Lesson 6:** `JOINs`  
**Lesson 7:** Subqueries + `CASE`  
**Lesson 8:** Constraints + Foreign Keys  
**Lesson 9:** Transactions + ACID  
**Lesson 10:** Indexes + `EXPLAIN`  
**Lesson 11:** CTEs + Window Functions  
**Lesson 12:** Real-world CRUD API with **Node.js + MySQL**  
**Lesson 13:** Interview questions + SQL problems  
**Lesson 14:** Advanced query optimization

**Start with Lesson 1:** I'll give you a small `employee` table, then **10 exercises from very easy → interview level**, and you write the SQL. I'll check each query and explain exactly why it's right or wrong.
