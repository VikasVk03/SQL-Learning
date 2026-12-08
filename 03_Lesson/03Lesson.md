# Lesson 3 — `UPDATE` + `DELETE` in MySQL

This lesson is especially important because we're moving from **reading data** to **changing and removing data**.

You already know:

```text
INSERT → add rows
SELECT → read rows
WHERE  → filter rows
```

Now:

```text
UPDATE → modify existing rows
DELETE → remove existing rows
```

> ⚠️ **Production rule:** Always be extremely careful with `UPDATE` and `DELETE`. A missing or incorrect `WHERE` can modify or delete many more rows than intended.

We'll continue using **only the `employees` table**.

---

# 1. Definition

## `UPDATE` — simple definition

`UPDATE` changes existing values in one or more rows of a table.

For example, suppose:

| id | name | department | salary |
|---:|---|---|---:|
| 6 | Arjun | IT | 65000 |

You want to change Arjun's salary to `70000`.

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

After the update:

| id | name | department | salary |
|---:|---|---|---:|
| 6 | Arjun | IT | 70000 |

---

## Technical definition

`UPDATE` is a Data Manipulation Language (**DML**) statement used to modify existing column values in rows of a table.

---

# 2. `DELETE` — simple definition

`DELETE` removes existing rows from a table.

For example:

```sql
DELETE FROM employees
WHERE id = 6;
```

This removes employee `id = 6`.

The row itself is gone.

---

## Technical definition

`DELETE` is a DML statement used to remove rows that satisfy a specified condition from a table.

---

# 3. The most important mental model

You already learned:

```text
WHERE → selects WHICH ROWS
```

Now that becomes extremely important.

### SELECT

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Means:

> Find row 6 and show it.

### UPDATE

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

Means:

> Find row 6 and change its salary.

### DELETE

```sql
DELETE FROM employees
WHERE id = 6;
```

Means:

> Find row 6 and remove it.

So:

```text
SELECT → find/read
UPDATE → find/change
DELETE → find/remove
```

And `WHERE` controls **which rows** are affected.

---

# 4. Before practicing — check your current table

Because you experimented with `Yogesh` and `Om` in Lesson 2, your table may now contain approximately:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | IT | 50000 |
| 2 | Priya | 28 | HR | 60000 |
| 3 | Amit | 24 | IT | 45000 |
| 4 | Neha | 30 | Finance | 75000 |
| 5 | Vikas | 26 | IT | 55000 |
| 6 | Arjun | 27 | IT | 65000 |
| 7 | Karan | 29 | IT | 70000 |
| 8 | Pooja | 30 | HR | 66000 |
| 9 | Yogesh | 45 | NULL | 500000 |
| 10 | Om | 23 | HR | NULL |

If your actual IDs differ, **use your actual IDs**.

Run:

```sql
SELECT *
FROM employees;
```

before performing the exercises.

---

# 5. Basic `UPDATE` syntax

The standard MySQL pattern is:

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

Example:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

Let's break it down.

### `UPDATE`

Tells MySQL:

> I want to modify existing rows.

### `employees`

The table to modify.

### `SET`

Specifies the new value.

### `salary`

Column being changed.

### `= 70000`

New value.

### `WHERE id = 6`

Determines which row should be changed.

---

# 6. First important rule: `UPDATE` without `WHERE`

Consider:

```sql
UPDATE employees
SET salary = 70000;
```

What does this mean?

It means:

> Set the salary of **every row** to 70000.

For example:

Before:

| name | salary |
|---|---:|
| Rahul | 50000 |
| Priya | 60000 |
| Amit | 45000 |
| Neha | 75000 |

After:

| name | salary |
|---|---:|
| Rahul | 70000 |
| Priya | 70000 |
| Amit | 70000 |
| Neha | 70000 |

This is a potentially catastrophic mistake in a production application.

### Therefore:

Before executing:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

ask yourself:

> **Which rows will this WHERE condition match?**

---

# 7. Safest workflow for UPDATE

A very useful professional habit is:

### Step 1 — SELECT first

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Verify that the correct row is returned.

### Step 2 — UPDATE

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

### Step 3 — Verify

```sql
SELECT *
FROM employees
WHERE id = 6;
```

This gives:

```text
SELECT → verify target
UPDATE → modify
SELECT → verify result
```

This workflow is extremely useful when working with production databases.

---

# 8. Updating one column

Suppose Rahul gets a salary increase.

```sql
UPDATE employees
SET salary = 55000
WHERE id = 1;
```

Then:

```sql
SELECT *
FROM employees
WHERE id = 1;
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | IT | 55000.00 |

---

# 9. Updating text values

You can update text too.

Suppose Rahul moves from IT to Finance:

```sql
UPDATE employees
SET department = 'Finance'
WHERE id = 1;
```

Verify:

```sql
SELECT *
FROM employees
WHERE id = 1;
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | Finance | 55000.00 |

Text values require quotes:

```sql
SET department = 'Finance'
```

---

# 10. Updating multiple columns

You can modify multiple columns in one `UPDATE`.

For example:

```sql
UPDATE employees
SET
    age = 25,
    salary = 58000,
    department = 'IT'
WHERE id = 1;
```

This changes three columns of the same row.

Verify:

```sql
SELECT *
FROM employees
WHERE id = 1;
```

Expected:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 25 | IT | 58000.00 |

Notice the syntax:

```sql
SET
    age = 25,
    salary = 58000,
    department = 'IT'
```

Each assignment is separated by a comma.

---

# 11. Updating multiple rows

`WHERE` doesn't necessarily have to identify only one row.

For example:

```sql
UPDATE employees
SET salary = 60000
WHERE department = 'IT';
```

This changes **every IT employee's salary** to `60000`.

If there are 5 IT employees, 5 rows are affected.

This is why understanding your `WHERE` condition is so important.

Before doing it, you could check:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Then decide whether all returned rows should actually be changed.

---

# 12. Updating using multiple conditions

Suppose you want to change salary for IT employees older than 25:

```sql
UPDATE employees
SET salary = 65000
WHERE department = 'IT'
AND age > 25;
```

This affects only rows satisfying **both**:

```text
department = IT
AND
age > 25
```

The same `WHERE` concepts from Lesson 2 apply here.

---

# 13. Updating using `IN`

You can also use `IN`.

For example:

```sql
UPDATE employees
SET department = 'Technology'
WHERE department IN ('IT');
```

This changes IT employees to Technology.

However, be careful with broad updates like this. Before running it:

```sql
SELECT *
FROM employees
WHERE department IN ('IT');
```

---

# 14. Updating using `BETWEEN`

For example:

```sql
UPDATE employees
SET department = 'Senior'
WHERE age BETWEEN 30 AND 45;
```

This would affect employees aged:

```text
30
31
32
...
45
```

because `BETWEEN` is inclusive.

Again, verify first:

```sql
SELECT *
FROM employees
WHERE age BETWEEN 30 AND 45;
```

---

# 15. Updating a value based on its current value

This is extremely useful.

Suppose you want to give Rahul a ₹5,000 raise.

You don't need to know his current salary.

You can write:

```sql
UPDATE employees
SET salary = salary + 5000
WHERE id = 1;
```

If salary was:

```text
55000
```

it becomes:

```text
60000
```

The right side:

```sql
salary + 5000
```

uses the existing value.

---

# 16. Percentage salary increase

Suppose you want to increase the salary of IT employees by 10%.

Conceptually:

```text
new salary = old salary × 1.10
```

SQL:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department = 'IT';
```

This is powerful because every matching employee receives a 10% increase based on their own current salary.

Before doing such an update in a real database:

```sql
SELECT id, name, salary
FROM employees
WHERE department = 'IT';
```

---

# 17. Important difference: assigning vs calculating

These two queries are different:

### Set everyone to 60000

```sql
UPDATE employees
SET salary = 60000
WHERE department = 'IT';
```

### Increase everyone's current salary by 60000

```sql
UPDATE employees
SET salary = salary + 60000
WHERE department = 'IT';
```

The second one is usually a completely different operation.

For example:

```text
50000 → 110000
55000 → 115000
65000 → 125000
```

So always understand the right-hand side of `SET`.

---

# 18. `UPDATE` and `NULL`

Suppose Om has:

```text
salary = NULL
```

You can set it:

```sql
UPDATE employees
SET salary = 40000
WHERE name = 'Om';
```

Now:

```text
NULL → 40000
```

You can also intentionally set a value to NULL:

```sql
UPDATE employees
SET salary = NULL
WHERE name = 'Om';
```

Now salary becomes missing again.

---

# 19. `DELETE`

Now let's move to deletion.

Basic syntax:

```sql
DELETE FROM table_name
WHERE condition;
```

Example:

```sql
DELETE FROM employees
WHERE id = 10;
```

This deletes employee `id = 10`.

---

# 20. `DELETE` removes the entire row

Suppose:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 10 | Om | 23 | HR | NULL |

Run:

```sql
DELETE FROM employees
WHERE id = 10;
```

The entire row disappears:

```text
id
name
age
department
salary
```

All of it.

`DELETE` doesn't just clear one column.

---

# 21. Safest DELETE workflow

Just like UPDATE:

### Step 1 — Find the row

```sql
SELECT *
FROM employees
WHERE id = 10;
```

### Step 2 — Delete

```sql
DELETE FROM employees
WHERE id = 10;
```

### Step 3 — Verify

```sql
SELECT *
FROM employees
WHERE id = 10;
```

Expected result:

```text
Empty set
```

This is an excellent production habit.

---

# 22. `DELETE` without `WHERE`

Consider:

```sql
DELETE FROM employees;
```

This means:

> Delete **all rows** from `employees`.

The table itself still exists.

This is an important distinction.

After:

```sql
DELETE FROM employees;
```

you still have:

```text
employees table ✓
columns ✓
table structure ✓
indexes/constraints associated with table ✓
rows ✗
```

---

# 23. `DELETE` vs `DROP TABLE`

You already encountered `DROP TABLE` in Lesson 1.

### DELETE

```sql
DELETE FROM employees;
```

Removes rows.

The table remains.

### DROP

```sql
DROP TABLE employees;
```

Removes the table itself.

Conceptually:

```text
DELETE
┌─────────────────────┐
│ employees           │
│ columns ✓           │
│ table ✓             │
│ rows ✗              │
└─────────────────────┘
```

versus:

```text
DROP TABLE
        ↓
employees table ✗
```

So:

```text
DELETE → data/rows
DROP   → table structure + data
```

---

# 24. `DELETE` with a condition

Delete one employee:

```sql
DELETE FROM employees
WHERE name = 'Om';
```

Better when IDs are unique:

```sql
DELETE FROM employees
WHERE id = 10;
```

Why is ID generally safer?

Because `id` is the primary key and uniquely identifies the row.

Compare:

```sql
WHERE name = 'Rahul'
```

There could potentially be several employees named Rahul.

But:

```sql
WHERE id = 1
```

should identify one particular row.

---

# 25. `DELETE` with multiple conditions

For example:

```sql
DELETE FROM employees
WHERE department = 'HR'
AND age < 25;
```

This deletes employees satisfying both conditions.

Before deleting, run:

```sql
SELECT *
FROM employees
WHERE department = 'HR'
AND age < 25;
```

This is a very important habit:

> **Turn the DELETE condition into a SELECT first.**

---

# 26. A professional safety technique

Before:

```sql
DELETE FROM employees
WHERE department = 'IT';
```

first execute:

```sql
SELECT id, name, department
FROM employees
WHERE department = 'IT';
```

Suppose it returns:

| id | name | department |
|---:|---|---|
| 3 | Amit | IT |
| 5 | Vikas | IT |
| 6 | Arjun | IT |
| 7 | Karan | IT |

Now you know exactly what you're about to delete.

Then:

```sql
DELETE FROM employees
WHERE department = 'IT';
```

This is much safer than blindly executing DELETE.

---

# 27. `UPDATE` vs `DELETE`

| Command | Purpose | Rows remain? |
|---|---|---|
| `UPDATE` | Change values | Yes |
| `DELETE` | Remove rows | No |
| `DROP TABLE` | Remove table | No |

Example:

### UPDATE

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

Employee remains, salary changes.

### DELETE

```sql
DELETE FROM employees
WHERE id = 6;
```

Employee row disappears.

### DROP

```sql
DROP TABLE employees;
```

Entire table disappears.

---

# 28. `UPDATE` vs `ALTER TABLE`

This distinction is also important.

### UPDATE

Changes **data**.

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

### ALTER TABLE

Changes the **structure**.

For example:

```sql
ALTER TABLE employees
ADD email VARCHAR(255);
```

We aren't learning `ALTER TABLE` as part of this lesson, but remember:

```text
UPDATE → data
ALTER  → structure
```

---

# 29. Understanding affected rows

When you execute:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

MySQL reports the number of affected rows.

Conceptually:

```text
1 row affected
```

If your `WHERE` matches 5 employees:

```text
5 rows affected
```

If it matches nothing:

```text
0 rows affected
```

This is useful information.

For example, your backend might expect exactly one user to be updated:

```text
Expected: 1 row
Actual:   0 rows
```

That may indicate the ID doesn't exist.

Or:

```text
Expected: 1 row
Actual:   500 rows
```

That could indicate a serious mistake in the condition.

---

# 30. Production backend example

Imagine a user changes their profile.

Frontend sends:

```text
PUT /employees/6
```

with:

```json
{
  "salary": 70000
}
```

The backend could execute a parameterized query conceptually like:

```sql
UPDATE employees
SET salary = ?
WHERE id = ?;
```

Parameters:

```text
70000
6
```

The backend should generally:

1. Validate the input.
2. Verify the employee exists/authorization.
3. Execute parameterized SQL.
4. Check affected rows.
5. Return an appropriate response.

For example:

```text
Request
   ↓
Backend validation
   ↓
Parameterized UPDATE
   ↓
Database
   ↓
affectedRows = 1
   ↓
Success response
```

---

# 31. Why parameterized queries matter

Avoid constructing SQL from raw user input:

```text
"UPDATE employees SET salary = " + userSalary + " WHERE id = " + id
```

Instead, application code should use parameters/placeholders supported by its database library.

Conceptually:

```sql
UPDATE employees
SET salary = ?
WHERE id = ?;
```

This helps prevent SQL injection and handles values correctly.

You'll learn actual Node.js + MySQL CRUD implementation in **Lesson 12**.

---

# 32. Common UPDATE mistakes

## Mistake 1 — forgetting WHERE

Dangerous:

```sql
UPDATE employees
SET salary = 70000;
```

Potential result:

```text
Every employee → 70000
```

---

## Mistake 2 — wrong WHERE

Suppose you intended:

```sql
WHERE id = 6
```

but accidentally wrote:

```sql
WHERE id = 7
```

You changed the wrong employee.

Always verify your target.

---

## Mistake 3 — using `AND` incorrectly

Suppose:

```sql
UPDATE employees
SET salary = 70000
WHERE department = 'IT'
AND department = 'HR';
```

This normally matches no rows because one row cannot have both department values simultaneously.

---

## Mistake 4 — forgetting quotes for text

Wrong:

```sql
UPDATE employees
SET department = IT
WHERE id = 6;
```

Correct:

```sql
UPDATE employees
SET department = 'IT'
WHERE id = 6;
```

---

# 33. Common DELETE mistakes

## Mistake 1 — forgetting WHERE

```sql
DELETE FROM employees;
```

This deletes every row.

---

## Mistake 2 — deleting using a non-unique value

Potentially dangerous:

```sql
DELETE FROM employees
WHERE name = 'Rahul';
```

If there are three employees named Rahul, all three could be deleted.

Prefer a unique identifier:

```sql
DELETE FROM employees
WHERE id = 1;
```

---

# 34. A very important production pattern

For a single-record modification:

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Then:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

Then:

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Think:

```text
             ┌───────────────┐
             │ SELECT target │
             └───────┬───────┘
                     ↓
             ┌───────────────┐
             │ UPDATE/DELETE │
             └───────┬───────┘
                     ↓
             ┌───────────────┐
             │ SELECT verify │
             └───────────────┘
```

This is one of the habits I want you to develop as you move toward professional backend/database work.

---

# 35. Important difference: DELETE vs soft delete

In many production systems, applications don't physically delete important records immediately.

Instead, they might have something like:

```text
deleted_at
```

and mark the record as deleted.

For example:

```sql
UPDATE employees
SET deleted_at = NOW()
WHERE id = 6;
```

Then application queries might exclude deleted records.

This is called a **soft delete**.

Whereas:

```sql
DELETE FROM employees
WHERE id = 6;
```

is a **hard delete**.

We won't go deeply into soft-delete architecture yet because it depends on table design and application requirements. Just understand the distinction.

---

# 36. Best Practices

### 1. Always inspect before modifying

Use:

```sql
SELECT ...
WHERE ...
```

before:

```sql
UPDATE ...
WHERE ...
```

or:

```sql
DELETE ...
WHERE ...
```

### 2. Prefer primary keys for individual records

Prefer:

```sql
WHERE id = 6
```

over:

```sql
WHERE name = 'Arjun'
```

when targeting one specific employee.

### 3. Don't blindly run destructive queries

Especially:

```sql
UPDATE employees ...
DELETE FROM employees ...
```

### 4. Check affected rows

For application code, an unexpected affected-row count should be investigated.

### 5. Use transactions for important multi-step changes

You'll learn **transactions and ACID in Lesson 9**.

### 6. Use parameterized queries in applications

Don't concatenate untrusted input into SQL.

---

# 37. Complete syntax cheat sheet

## UPDATE one column

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

## UPDATE multiple columns

```sql
UPDATE employees
SET
    age = 28,
    department = 'IT',
    salary = 70000
WHERE id = 6;
```

## UPDATE based on current value

```sql
UPDATE employees
SET salary = salary + 5000
WHERE id = 6;
```

## UPDATE multiple rows

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department = 'IT';
```

## DELETE one row

```sql
DELETE FROM employees
WHERE id = 6;
```

## DELETE multiple rows

```sql
DELETE FROM employees
WHERE department = 'IT';
```

## DELETE everything

```sql
DELETE FROM employees;
```

⚠️ This removes all rows but keeps the table.

---

# 38. Interview Perspective

## Beginner

### Q1. What does UPDATE do?

It modifies existing values in rows.

### Q2. What does DELETE do?

It removes rows from a table.

### Q3. What happens if UPDATE doesn't have WHERE?

All rows can be updated.

### Q4. What happens if DELETE doesn't have WHERE?

All rows can be deleted.

---

## Intermediate

### Q5. Can UPDATE modify multiple columns?

Yes.

```sql
UPDATE employees
SET
    age = 30,
    salary = 70000
WHERE id = 6;
```

### Q6. Can UPDATE affect multiple rows?

Yes.

```sql
UPDATE employees
SET salary = 70000
WHERE department = 'IT';
```

### Q7. Difference between DELETE and DROP?

```text
DELETE → removes rows
DROP   → removes the table itself
```

---

## Advanced

### Q8. Why is `WHERE id = ...` generally safer for a single-row operation?

Because a primary key uniquely identifies a row.

### Q9. How would you safely test a DELETE condition?

First execute the equivalent SELECT:

```sql
SELECT *
FROM employees
WHERE ...;
```

Then perform the DELETE if the returned rows are exactly what you intend.

### Q10. How can you prevent SQL injection when performing UPDATE/DELETE from an application?

Use parameterized/prepared queries rather than concatenating untrusted input into SQL.

---

# 39. Practice — Don't look for answers immediately

Use your **current `employees` table**.

Because you've already added `Yogesh` and `Om`, these exercises can use them too.

## Beginner 1

Change Rahul's salary to `55000`.

Use his `id`, not his name.

---

## Beginner 2

Change Pooja's department to `Finance`.

Use her `id`.

---

## Beginner 3

Delete Om from the `employees` table.

First use `SELECT` to verify which row you're going to delete.

---

# Intermediate 1

Increase Vikas's salary by `5000`.

Don't manually replace his existing salary.

Use:

```text
current salary + 5000
```

---

# Intermediate 2

Increase the salary of all IT employees by **10%**.

Before executing the UPDATE, run a SELECT that shows:

```text
id
name
salary
```

for IT employees.

---

# Intermediate 3

Change the department to `Senior` for employees whose age is between `30` and `45`.

Before UPDATE, use SELECT to verify the rows.

---

# Advanced 1

Suppose you want to give a `5000` raise to employees who:

```text
department = IT
AND
salary < 60000
```

Write:

1. A SELECT to preview affected employees.
2. An UPDATE to increase their salary by 5000.
3. A SELECT to verify the result.

---

# Advanced 2

Write a safe deletion workflow for deleting the employee with `id = 5`.

Your answer should contain:

```text
1. SELECT
2. DELETE
3. SELECT
```

The goal is not just to write the DELETE—it is to demonstrate a **safe database modification workflow**.

---

# Mini Quiz

Answer these without executing them first.

### Q1

What is the difference between:

```sql
UPDATE employees
SET salary = 70000;
```

and:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

---

### Q2

What happens when you execute:

```sql
DELETE FROM employees;
```

Does it:

**A.** Delete the table?

**B.** Delete all rows but keep the table?

**C.** Delete only one row?

---

### Q3

Why is this potentially dangerous?

```sql
DELETE FROM employees
WHERE name = 'Rahul';
```

What would make this safer if you want to delete exactly one employee?

---

### Q4

What is the difference between:

```sql
DELETE FROM employees
WHERE id = 6;
```

and:

```sql
DROP TABLE employees;
```

---

### Q5

Suppose you want to update an employee's salary.

Which workflow is safer?

**A**

```sql
UPDATE employees
SET salary = 80000
WHERE id = 6;
```

**B**

```sql
SELECT *
FROM employees
WHERE id = 6;

UPDATE employees
SET salary = 80000
WHERE id = 6;

SELECT *
FROM employees
WHERE id = 6;
```

And explain **why**.

---

# Lesson 3 Summary

You've now learned the second major category of data manipulation.

```text
INSERT
  ↓
Add rows

SELECT
  ↓
Read rows

UPDATE
  ↓
Modify rows

DELETE
  ↓
Remove rows
```

The most important concept of this entire lesson:

```text
WHERE determines WHICH ROWS are affected.
```

### UPDATE

```sql
UPDATE employees
SET column = value
WHERE condition;
```

### Multiple columns

```sql
UPDATE employees
SET
    column1 = value1,
    column2 = value2
WHERE condition;
```

### DELETE

```sql
DELETE FROM employees
WHERE condition;
```

### Dangerous operations

```sql
UPDATE employees
SET salary = 70000;
```

→ potentially updates **every row**

```sql
DELETE FROM employees;
```

→ deletes **every row**

### DELETE vs DROP

```text
DELETE → removes rows
DROP   → removes table + its data
```

### Professional safety pattern

```text
SELECT → inspect
   ↓
UPDATE/DELETE → modify
   ↓
SELECT → verify
```

And one rule you should never forget:

> **Before executing an UPDATE or DELETE, understand exactly which rows your WHERE condition will affect.**

Send me your **5 quiz answers + 8 practice queries** when you're done. I'll review them individually. After that, we'll wait until you explicitly say **“Start Lesson 4”** before moving to `ORDER BY + LIMIT`.