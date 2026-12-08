# Lesson 1: INSERT + SELECT

Welcome to **Lesson 1 of your SQL + MySQL course**.

Our goal today is to understand the foundation of SQL and become comfortable with the two most fundamental data operations:

- `INSERT` → put data into a table
- `SELECT` → retrieve data from a table

We will start from zero and gradually reach the level where you can understand how these queries are used inside real backend applications.

---

# 1. What is SQL?

## Simple definition

**SQL** stands for **Structured Query Language**.

It is a language used to communicate with relational databases.

Think of SQL as a language you use to tell a database:

> "Give me these users."

or

> "Add this new employee."

or later:

> "Change this employee's salary."

or:

> "Delete this order."

For example:

```sql
SELECT name, salary
FROM employees;
```

You're telling the database:

> "Give me the name and salary of the employees."

---

## Technical definition

SQL is a standardized declarative language used to define, manipulate, query, and control data in relational database management systems.

**Declarative** means you generally tell the database **what result you want**, rather than explicitly programming every step needed to obtain it.

For example:

```sql
SELECT name
FROM employees
WHERE salary > 50000;
```

You specify the desired result:

> employees whose salary is greater than 50,000.

The database's query engine determines how to retrieve those rows.

---

# 2. What is MySQL?

SQL and MySQL are **not the same thing**.

This distinction is extremely important.

### SQL

SQL is the **language**.

### MySQL

MySQL is a **relational database management system (RDBMS)** that understands SQL.

Think:

```text
SQL
 │
 │ language
 ↓
MySQL
 │
 │ database system
 ↓
Stores and manages your data
```

Similar idea:

```text
English → language
MySQL   → system that understands SQL
```

There are many relational database systems:

- MySQL
- PostgreSQL
- Microsoft SQL Server
- Oracle Database
- SQLite

They all use SQL, but each can have its own syntax and features.

For this course, we'll primarily use **MySQL**.

---

# 3. Database vs Table vs Row vs Column

Before learning `INSERT` and `SELECT`, you need to understand four terms.

Imagine a company database.

```text
company
│
├── employees
├── departments
├── products
└── orders
```

`company` is the **database**.

`employees` is a **table**.

---

## 3.1 Database

A database is a logical container for related data.

Example:

```text
company
```

could contain:

```text
employees
departments
orders
customers
products
```

---

# 4. What is a Table?

A table stores data in rows and columns.

Example:

```text
employees

+----+--------+-----+------------+--------+
| id | name   | age | department | salary |
+----+--------+-----+------------+--------+
| 1  | Rahul  | 25  | IT         | 50000  |
| 2  | Priya  | 28  | HR         | 60000  |
| 3  | Amit   | 24  | IT         | 45000  |
+----+--------+-----+------------+--------+
```

Think of a table like an Excel spreadsheet.

---

# 5. What is a Column?

A **column** describes one type of information.

Our table has:

```text
id
name
age
department
salary
```

Each column has a specific purpose.

| Column | Meaning |
|---|---|
| `id` | Employee identifier |
| `name` | Employee name |
| `age` | Employee age |
| `department` | Employee's department |
| `salary` | Employee salary |

---

# 6. What is a Row?

A **row** represents one complete record.

For example:

```text
1 | Rahul | 25 | IT | 50000
```

is one employee.

Another:

```text
2 | Priya | 28 | HR | 60000
```

is another employee.

So:

```text
Column → type of information
Row    → one record
```

Remember this distinction.

---

# 7. Our Sample Database

Throughout today's lesson we'll use:

```text
company
```

and:

```text
employees
```

Let's create them.

---

# 8. Create Database

```sql
CREATE DATABASE company;
```

### Breakdown

```text
CREATE
```

Tells MySQL that we want to create something.

```text
DATABASE
```

Specifies what we're creating.

```text
company
```

is the database name.

So:

```sql
CREATE DATABASE company;
```

means:

> Create a database called `company`.

---

## Select the database

Creating a database doesn't automatically mean you're working inside it.

Use:

```sql
USE company;
```

Now MySQL knows:

> Execute subsequent table-related commands inside the `company` database.

You can verify it with:

```sql
SELECT DATABASE();
```

Expected Output:

```text
+------------+
| DATABASE() |
+------------+
| company    |
+------------+
```

---

# 9. Create Our Employees Table

Run:

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary DECIMAL(10,2)
);
```

Let's understand it.

---

## `id INT`

```sql
id INT
```

means:

> Create a column called `id` that stores integer numbers.

Example:

```text
1
2
3
100
```

---

## `AUTO_INCREMENT`

```sql
id INT AUTO_INCREMENT
```

This tells MySQL to automatically generate the ID.

For example, if we insert:

```text
Rahul
Priya
Amit
```

MySQL can automatically create:

```text
1
2
3
```

We don't need to manually provide those IDs.

---

## `PRIMARY KEY`

```sql
PRIMARY KEY
```

means this column uniquely identifies each row.

So:

```text
id = 1
```

identifies one particular employee.

Two employees cannot normally have the same primary-key value.

We'll study primary keys much more deeply in **Lesson 8**.

For now remember:

> **Primary key = unique identifier for a row.**

---

# 10. `VARCHAR`

```sql
name VARCHAR(100)
```

means:

> `name` stores text with a maximum declared length of 100 characters.

Examples:

```text
Rahul
Priya
Vikas Sharma
```

---

# 11. `DECIMAL`

```sql
salary DECIMAL(10,2)
```

is appropriate for values where exact decimal precision matters, such as monetary amounts.

Examples:

```text
50000.00
62500.50
```

For this course, we'll use `DECIMAL` for salary.

---

# 12. Verify the Table

Run:

```sql
SHOW TABLES;
```

Expected Output:

```text
+-------------------+
| Tables_in_company |
+-------------------+
| employees         |
+-------------------+
```

You can inspect the table structure with:

```sql
DESCRIBE employees;
```

or:

```sql
DESC employees;
```

Expected Output will look roughly like:

```text
+------------+---------------+------+-----+---------+----------------+
| Field      | Type          | Null | Key | Default | Extra          |
+------------+---------------+------+-----+---------+----------------+
| id         | int           | NO   | PRI | NULL    | auto_increment |
| name       | varchar(100)  | YES  |     | NULL    |                |
| age        | int           | YES  |     | NULL    |                |
| department | varchar(100)  | YES  |     | NULL    |                |
| salary     | decimal(10,2) | YES  |     | NULL    |                |
+------------+---------------+------+-----+---------+----------------+
```

Don't worry if all these fields aren't completely clear yet.

We'll learn them progressively.

---

# 13. CREATE vs INSERT

This is a very important distinction.

You might confuse:

```sql
CREATE TABLE
```

and:

```sql
INSERT
```

They do different things.

### `CREATE TABLE`

Creates the **structure**.

```sql
CREATE TABLE employees (...);
```

Think:

> Build the Excel sheet.

### `INSERT`

Adds **data** to the structure.

```sql
INSERT INTO employees ...
```

Think:

> Put a new row into the Excel sheet.

So:

```text
CREATE TABLE
      ↓
Table structure exists
      ↓
INSERT
      ↓
Rows are added
```

---

# 14. What is INSERT?

## Simple definition

`INSERT` is used to add new rows of data into a table.

For example:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

This adds one employee.

---

## Technical definition

`INSERT` is a Data Manipulation Language (**DML**) statement used to create one or more new rows in an existing table.

You don't need to memorize DML yet, but remember:

```text
INSERT → adds data
```

---

# 15. Basic INSERT Syntax

The standard form we'll use is:

```sql
INSERT INTO table_name
(column1, column2, column3)
VALUES
(value1, value2, value3);
```

For our table:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

---

# 16. Break the INSERT Query Down

Look carefully:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

### `INSERT`

We want to add data.

### `INTO`

Specifies the table receiving the data.

### `employees`

The table we're inserting into.

### `(name, age, department, salary)`

These are the columns we're providing values for.

### `VALUES`

Introduces the actual values.

### `('Rahul', 25, 'IT', 50000)`

The values being inserted.

The relationship is:

```text
name       → Rahul
age        → 25
department → IT
salary     → 50000
```

---

# 17. What Happens Internally?

When you execute:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

conceptually MySQL creates a new row:

```text
+----+-------+-----+------------+----------+
| id | name  | age | department | salary   |
+----+-------+-----+------------+----------+
| 1  | Rahul | 25  | IT         | 50000.00 |
+----+-------+-----+------------+----------+
```

Notice something interesting:

We didn't insert:

```sql
id
```

Why?

Because:

```sql
AUTO_INCREMENT
```

automatically generated:

```text
1
```

---

# 18. Check Our Data

Now run:

```sql
SELECT * FROM employees;
```

We'll learn `SELECT` properly shortly.

For now, this means:

> Show everything from employees.

Expected Output:

```text
+----+-------+-----+------------+----------+
| id | name  | age | department | salary   |
+----+-------+-----+------------+----------+
| 1  | Rahul | 25  | IT         | 50000.00 |
+----+-------+-----+------------+----------+
```

---

# 19. INSERT Another Employee

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Priya', 28, 'HR', 60000);
```

Now:

```sql
SELECT * FROM employees;
```

Expected Output:

```text
+----+-------+-----+------------+----------+
| id | name  | age | department | salary   |
+----+-------+-----+------------+----------+
| 1  | Rahul | 25  | IT         | 50000.00 |
| 2  | Priya | 28  | HR         | 60000.00 |
+----+-------+-----+------------+----------+
```

---

# 20. INSERT Multiple Rows

You don't have to execute five separate queries.

You can insert multiple rows at once:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Amit', 24, 'IT', 45000),
('Neha', 30, 'Finance', 75000),
('Vikas', 26, 'IT', 55000);
```

Now:

```sql
SELECT * FROM employees;
```

Expected Output:

```text
+----+-------+-----+------------+----------+
| id | name  | age | department | salary   |
+----+-------+-----+------------+----------+
| 1  | Rahul | 25  | IT         | 50000.00 |
| 2  | Priya | 28  | HR         | 60000.00 |
| 3  | Amit  | 24  | IT         | 45000.00 |
| 4  | Neha  | 30  | Finance    | 75000.00 |
| 5  | Vikas | 26  | IT         | 55000.00 |
+----+-------+-----+------------+----------+
```

---

# 21. Why Multiple-Row INSERT?

Instead of:

```sql
INSERT ...
INSERT ...
INSERT ...
INSERT ...
```

you can use:

```sql
INSERT ...
VALUES (...),
       (...),
       (...),
       (...);
```

This is useful when:

- loading initial data
- importing data
- creating seed data
- inserting batches of records

We'll discuss more advanced data-loading strategies later.

---

# 22. Can We Insert the ID Manually?

Technically, yes.

For example:

```sql
INSERT INTO employees
(id, name, age, department, salary)
VALUES
(100, 'Arjun', 27, 'IT', 65000);
```

Now MySQL can create:

```text
100 | Arjun | 27 | IT | 65000
```

But when using `AUTO_INCREMENT`, you normally let MySQL generate the ID.

Prefer:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Arjun', 27, 'IT', 65000);
```

---

# 23. Why Specify Column Names?

You might see this:

```sql
INSERT INTO employees
VALUES
(NULL, 'Rahul', 25, 'IT', 50000);
```

It may work depending on the table definition.

But for normal application code, prefer:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

### Why?

It is:

- clearer
- safer
- easier to maintain
- less dependent on column order
- less likely to break when the schema changes

**Best practice: explicitly specify columns.**

---

# 24. What is SELECT?

Now let's learn the other half of today's lesson.

## Simple definition

`SELECT` retrieves data from a database.

Example:

```sql
SELECT *
FROM employees;
```

Meaning:

> Give me all columns and rows from `employees`.

---

## Technical definition

`SELECT` is a SQL query statement used to retrieve a result set from one or more tables or other queryable sources.

Unlike `INSERT`, it does not normally modify the stored data.

---

# 25. Basic SELECT Syntax

```sql
SELECT column1, column2
FROM table_name;
```

Example:

```sql
SELECT name, age
FROM employees;
```

---

# 26. SELECT Specific Columns

Suppose our table contains:

```text
id
name
age
department
salary
```

But we only want:

```text
name
salary
```

Use:

```sql
SELECT name, salary
FROM employees;
```

Expected Output:

```text
+-------+----------+
| name  | salary   |
+-------+----------+
| Rahul | 50000.00 |
| Priya | 60000.00 |
| Amit  | 45000.00 |
| Neha  | 75000.00 |
| Vikas | 55000.00 |
+-------+----------+
```

---

# 27. SELECT All Columns

Use:

```sql
SELECT *
FROM employees;
```

The `*` means:

> all columns.

Expected Output:

```text
+----+-------+-----+------------+----------+
| id | name  | age | department | salary   |
+----+-------+-----+------------+----------+
| 1  | Rahul | 25  | IT         | 50000.00 |
| 2  | Priya | 28  | HR         | 60000.00 |
| 3  | Amit  | 24  | IT         | 45000.00 |
| 4  | Neha  | 30  | Finance    | 75000.00 |
| 5  | Vikas | 26  | IT         | 55000.00 |
+----+-------+-----+------------+----------+
```

---

# 28. `SELECT *` vs Specific Columns

### `SELECT *`

```sql
SELECT *
FROM employees;
```

Useful when:

- quickly inspecting a table
- learning/debugging
- exploring data

### Specific columns

```sql
SELECT name, department, salary
FROM employees;
```

Preferred when building real application queries.

Why?

Suppose a table eventually has:

```text
50 columns
```

but your application needs only:

```text
name
salary
```

There is little reason to retrieve all 50 columns.

---

# 29. SELECT and INSERT Work Together

A very important mental model:

```text
INSERT
   ↓
Data enters table
   ↓
SELECT
   ↓
Data comes out
```

Example:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Karan', 29, 'IT', 70000);
```

Then:

```sql
SELECT *
FROM employees;
```

The first query **changes the stored data**.

The second query **reads the stored data**.

---

# 30. Aliases

Aliases give a temporary name to a column or table in a query.

Example:

```sql
SELECT
    name AS employee_name,
    salary AS monthly_salary
FROM employees;
```

Expected Output:

```text
+---------------+---------------+
| employee_name | monthly_salary |
+---------------+---------------+
| Rahul         | 50000.00      |
| Priya         | 60000.00      |
| Amit          | 45000.00      |
| Neha          | 75000.00      |
| Vikas         | 55000.00      |
+---------------+---------------+
```

`AS` means:

> Give this result a temporary name.

---

# 31. Alias Without AS

MySQL also allows:

```sql
SELECT
    name employee_name,
    salary monthly_salary
FROM employees;
```

But for beginners and readability, I recommend:

```sql
SELECT
    name AS employee_name,
    salary AS monthly_salary
FROM employees;
```

---

# 32. Table Aliases

You'll encounter this frequently when we learn JOINs.

For example:

```sql
SELECT e.name, e.salary
FROM employees AS e;
```

Here:

```text
employees → e
```

So instead of:

```sql
employees.name
```

we can write:

```sql
e.name
```

We'll use this heavily in **Lesson 6**.

---

# 33. Important Difference: INSERT vs SELECT

| | INSERT | SELECT |
|---|---|---|
| Purpose | Add data | Read data |
| Changes table data? | Yes | Normally no |
| Returns rows? | Usually not as a result set | Yes |
| Used by backend? | Yes | Yes |
| CRUD | Create | Read |

Think:

```text
INSERT → WRITE
SELECT → READ
```

---

# 34. SQL Statement Structure

Look at:

```sql
SELECT name, salary
FROM employees;
```

It consists of clauses.

```text
SELECT
   ↓
What do I want?

FROM
   ↓
Where should I get it from?

employees
   ↓
The table
```

Similarly:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

Conceptually:

```text
INSERT
   ↓
What operation?

INTO employees
   ↓
Which table?

(name, age, department, salary)
   ↓
Which columns?

VALUES
   ↓
What data?

('Rahul', 25, 'IT', 50000)
   ↓
Actual values
```

---

# 35. Common INSERT Mistakes

## Mistake 1 — Wrong number of values

❌

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT');
```

We specified four columns:

```text
name
age
department
salary
```

but provided only three values.

Correct:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

---

# 36. Mistake 2 — Wrong Order

Suppose:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('IT', 25, 'Rahul', 50000);
```

SQL may accept it because the types might still be compatible in some circumstances, but the data is logically wrong:

```text
name       → IT
age        → 25
department → Rahul
```

Always keep the value order aligned with the column order.

---

# 37. Mistake 3 — Forgetting Quotes for Text

❌

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
(Rahul, 25, IT, 50000);
```

Text values should normally be written as string literals:

```sql
'Rahul'
'IT'
```

Correct:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

Numbers don't require quotes:

```text
25
50000
```

---

# 38. Mistake 4 — Using Double Quotes Carelessly

Prefer:

```sql
'Rahul'
```

for string values.

SQL string literals are conventionally written using **single quotes**.

So:

```sql
'Rahul'
```

is the correct habit.

---

# 39. Mistake 5 — Inserting an ID Unnecessarily

Instead of:

```sql
INSERT INTO employees
(id, name, age, department, salary)
VALUES
(6, 'Vikas', 26, 'IT', 55000);
```

prefer:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Vikas', 26, 'IT', 55000);
```

when the ID is `AUTO_INCREMENT`.

---

# 40. Common SELECT Mistakes

## Mistake 1 — Missing FROM

❌

```sql
SELECT name;
```

For a column from a table, you normally need:

```sql
SELECT name
FROM employees;
```

---

## Mistake 2 — Misspelling a column

❌

```sql
SELECT employee_name
FROM employees;
```

if the actual column is:

```text
name
```

Correct:

```sql
SELECT name
FROM employees;
```

---

# 41. Mistake 3 — Selecting Everything Unnecessarily

This works:

```sql
SELECT *
FROM employees;
```

But if you only need:

```text
name
department
```

prefer:

```sql
SELECT name, department
FROM employees;
```

---

# 42. Mistake 4 — Forgetting the Semicolon

Usually write:

```sql
SELECT *
FROM employees;
```

The `;` indicates the end of the SQL statement in many MySQL client environments.

---

# 43. Best Practices

### 1. Use uppercase SQL keywords

Prefer:

```sql
SELECT name
FROM employees;
```

rather than:

```sql
select name
from employees;
```

SQL keywords are generally case-insensitive in MySQL, but uppercase makes queries easier to read.

---

### 2. Put each clause on its own line

Prefer:

```sql
SELECT name, salary
FROM employees;
```

instead of:

```sql
SELECT name,salary FROM employees;
```

Both work, but the first is easier to read.

---

### 3. Explicitly specify INSERT columns

Prefer:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

---

### 4. Don't use `SELECT *` everywhere

Use the specific columns your application needs.

---

### 5. Use meaningful names

Prefer:

```text
employees
department
salary
```

over confusing names such as:

```text
t1
abc
x
data1
```

---

# 44. Real-World Backend Usage

Imagine your frontend has:

```text
Create Employee
```

A user enters:

```text
Name: Vikas
Age: 26
Department: IT
Salary: 55000
```

Your frontend sends a request:

```http
POST /employees
```

The Node.js backend receives it.

Conceptually:

```text
Frontend
   ↓
POST /employees
   ↓
Node.js backend
   ↓
Validate data
   ↓
SQL INSERT
   ↓
MySQL
   ↓
Employee stored
```

The backend might execute something conceptually like:

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
(?, ?, ?, ?);
```

The `?` values come from the request.

**Do not build SQL by blindly concatenating user input.**

We'll learn parameterized queries properly when we reach the backend/API lesson.

---

# 45. Real-World SELECT

Suppose your frontend opens:

```text
Employees Dashboard
```

The backend might execute:

```sql
SELECT
    id,
    name,
    department,
    salary
FROM employees;
```

Then MySQL returns rows:

```text
1 Rahul IT 50000
2 Priya HR 60000
3 Amit IT 45000
```

Backend converts them to JSON:

```json
[
  {
    "id": 1,
    "name": "Rahul",
    "department": "IT",
    "salary": 50000
  },
  {
    "id": 2,
    "name": "Priya",
    "department": "HR",
    "salary": 60000
  }
]
```

Frontend displays them.

So:

```text
SQL database
     ↓
SELECT
     ↓
Backend
     ↓
JSON
     ↓
Frontend
```

This connection between SQL and backend development will become especially important in Lesson 12.

---

# 46. Interview Perspective

Here are some questions you should eventually be able to answer.

### Beginner

**Q1. What is SQL?**

SQL is a language used to interact with relational databases.

**Q2. What is MySQL?**

MySQL is an RDBMS that uses SQL to store, manage, and retrieve relational data.

**Q3. What does INSERT do?**

It adds new rows to a table.

**Q4. What does SELECT do?**

It retrieves data from one or more tables.

**Q5. What does `*` mean in `SELECT *`?**

It represents all columns of the selected table/result.

---

### Intermediate

**Q6. What's the difference between `INSERT` and `SELECT`?**

`INSERT` modifies the database by adding rows; `SELECT` retrieves data.

**Q7. Why should we specify columns in INSERT?**

For readability, safety, maintainability, and independence from table column ordering.

**Q8. What is `AUTO_INCREMENT`?**

A MySQL feature that automatically generates sequential values for an appropriate numeric column, commonly an integer primary key.

---

### Advanced thinking

**Q9. Is SQL the same as MySQL?**

No.

SQL is the language; MySQL is a database management system that implements SQL plus MySQL-specific features.

**Q10. Why shouldn't an application always use `SELECT *`?**

Because it can retrieve unnecessary data, increase network/database workload, expose columns that aren't needed, and make applications more fragile when schemas change.

---

# 47. Practice Exercises

**Don't look for answers yet.**

You should actually open MySQL Workbench or your MySQL terminal and attempt these.

We'll use the `employees` table we created.

---

## 🟢 Beginner — Exercise 1

Insert this employee:

```text
Name: Arjun
Age: 27
Department: IT
Salary: 65000
```

Write the `INSERT` query.

---

## 🟢 Beginner — Exercise 2

Write a query that retrieves **all employees and all columns**.

---

## 🟢 Beginner — Exercise 3

Write a query that retrieves only:

```text
name
department
```

from `employees`.

---

# 🟡 Intermediate — Exercise 4

Insert **three employees in one INSERT statement**:

```text
Name    Age    Department    Salary
------------------------------------------------
Rohan   29     IT            72000
Sneha   27     HR            58000
Kunal   31     Finance       80000
```

---

# 🟡 Intermediate — Exercise 5

Write a `SELECT` query that retrieves:

```text
id
name
salary
```

and gives these columns aliases:

```text
employee_id
employee_name
monthly_salary
```

---

# 🟡 Intermediate — Exercise 6

Write a query that retrieves:

```text
name
age
department
salary
```

but **not** the `id`.

---

# 🔴 Advanced — Exercise 7

Imagine your table has 20 columns, but your API only needs:

```text
id
name
department
```

Write the SQL query you would use.

Then explain **why `SELECT *` would not be your preferred choice**.

---

# 🔴 Advanced — Exercise 8

Write a single `INSERT` statement that adds these five employees:

```text
Rahul   25   IT       50000
Priya   28   HR       60000
Amit    24   IT       45000
Neha    30   Finance  75000
Vikas   26   IT       55000
```

Do not manually specify the IDs.

---

# 48. Mini Quiz

Don't just guess—think about each one.

### Q1

What is the difference between:

```text
Database
Table
Row
Column
```

?

---

### Q2

What does this query do?

```sql
SELECT name, salary
FROM employees;
```

---

### Q3

What is wrong with this query?

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
(Rahul, 25, IT, 50000);
```

---

### Q4

What does `AUTO_INCREMENT` do?

---

### Q5

What's the difference between these two?

```sql
SELECT *
FROM employees;
```

and:

```sql
SELECT name, salary
FROM employees;
```

---

# 49. Lesson 1 — Summary

You've learned the foundation of SQL.

## Core concepts

```text
SQL
 ↓
Language for interacting with relational databases

MySQL
 ↓
RDBMS that implements SQL

Database
 ↓
Container for related tables

Table
 ↓
Stores data in rows and columns

Row
 ↓
One record

Column
 ↓
One type/attribute of information
```

---

## Important syntax

### Create database

```sql
CREATE DATABASE company;
```

### Select database

```sql
USE company;
```

### Create table

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary DECIMAL(10,2)
);
```

### Insert one row

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000);
```

### Insert multiple rows

```sql
INSERT INTO employees
(name, age, department, salary)
VALUES
('Rahul', 25, 'IT', 50000),
('Priya', 28, 'HR', 60000);
```

### Select everything

```sql
SELECT *
FROM employees;
```

### Select specific columns

```sql
SELECT name, salary
FROM employees;
```

### Aliases

```sql
SELECT
    name AS employee_name,
    salary AS monthly_salary
FROM employees;
```

---

# 50. Rules to Remember

Memorize these concepts, not just the syntax:

```text
INSERT → adds rows

SELECT → reads rows

* → all columns

AUTO_INCREMENT → automatically generates IDs

PRIMARY KEY → uniquely identifies a row

VARCHAR → text

INT → whole numbers

DECIMAL → exact decimal values, useful for money

AS → alias

INSERT columns ↔ VALUES must correspond in order
```

And one of the most important habits:

> **Don't blindly use `SELECT *` in production application queries. Select the columns you actually need.**

---

## Your turn

**Do not start Lesson 2 yet.**

First attempt **Exercises 1–8** and the **5-question quiz**.

Send me your answers/SQL exactly as you write them. I'll review them like an instructor—**correct/incorrect → explain why → fix your query → point out any best-practice issue**.

When you're ready to continue after we've checked your Lesson 1 work, you can say:

**`Start Lesson 2`**