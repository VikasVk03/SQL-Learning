# Lesson 5 — `COUNT()` / `SUM()` / `AVG()` + `GROUP BY`

Excellent. We now move from **sorting and limiting rows** to **calculating information from many rows**.

This is a very important SQL lesson because aggregation is used heavily in:

- dashboards
- analytics
- reports
- admin panels
- salary reports
- sales systems
- financial systems
- backend APIs
- interview SQL problems

And we'll continue using **only your `employees` table**.

---

# 1. Your Current `employees` Data

Based on the data you attached:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 25 | Technology | 71,500 |
| 2 | Priya | 28 | HR | 60,000 |
| 3 | Amit | 24 | Technology | 66,000 |
| 4 | Neha | 30 | Senior | 75,000 |
| 5 | Vikas | 26 | Technology | 71,500 |
| 6 | Arjun | 27 | Technology | 71,500 |
| 7 | Karan | 29 | Technology | 71,500 |
| 8 | Pooja | 30 | Senior | 66,000 |
| 9 | Yogesh | 45 | Senior | 500,000 |

Total employees:

```text
9
```

Total salary:

```text
₹1,053,000
```

Average salary:

```text
₹117,000
```

We'll learn how SQL calculates these automatically.

---

# 2. What is an Aggregate Function?

An **aggregate function** takes values from multiple rows and produces a **single calculated result**.

For example:

```sql
SELECT COUNT(*)
FROM employees;
```

Instead of returning 9 employee rows, it returns:

| COUNT(*) |
|---:|
| 9 |

Conceptually:

```text
9 employee rows
       ↓
   COUNT()
       ↓
   one result
```

Some important aggregate functions are:

| Function | Purpose |
|---|---|
| `COUNT()` | Count rows/values |
| `SUM()` | Add values |
| `AVG()` | Calculate average |
| `MIN()` | Find smallest value |
| `MAX()` | Find largest value |

For today's lesson, our primary focus is:

```text
COUNT()
SUM()
AVG()
GROUP BY
```

---

# 3. `COUNT()`

## Simple definition

`COUNT()` tells you **how many records/values exist**.

For example:

```sql
SELECT COUNT(*)
FROM employees;
```

### Expected Output

| COUNT(*) |
|---:|
| 9 |

There are 9 employees.

---

# 4. `COUNT(*)`

This is one of the most important forms of `COUNT()`.

```sql
SELECT COUNT(*)
FROM employees;
```

It counts the **rows**.

Think:

```text
employees
    ↓
How many rows?
    ↓
COUNT(*)
    ↓
9
```

### Important

`COUNT(*)` counts rows even if some individual columns contain `NULL`.

---

# 5. `COUNT(column)`

You can also count a particular column.

```sql
SELECT COUNT(salary)
FROM employees;
```

Currently every employee has a salary, so:

### Expected Output

| COUNT(salary) |
|---:|
| 9 |

But there is an important difference.

`COUNT(column)` **does not count `NULL` values**.

For example, conceptually:

```text
salary
------
71500
60000
NULL
75000
```

Then:

```sql
COUNT(salary)
```

returns:

```text
3
```

while:

```sql
COUNT(*)
```

returns:

```text
4
```

This distinction becomes extremely important in real databases.

---

# 6. `COUNT(name)`

You can also write:

```sql
SELECT COUNT(name)
FROM employees;
```

Since all your current employee names are present:

### Expected Output

| COUNT(name) |
|---:|
| 9 |

Again:

```text
COUNT(*)
```

→ counts rows.

```text
COUNT(column)
```

→ counts non-NULL values in that column.

---

# 7. Why do we use `COUNT()`?

Real-world examples:

```text
How many employees?
How many Technology employees?
How many employees have salaries?
How many employees joined a particular department?
How many records exist?
```

For example:

```sql
SELECT COUNT(*)
FROM employees
WHERE department = 'Technology';
```

### Expected Output

| COUNT(*) |
|---:|
| 5 |

Your Technology employees are:

```text
Rahul
Amit
Vikas
Arjun
Karan
```

So there are 5.

---

# 8. `SUM()`

## Simple definition

`SUM()` adds numeric values together.

For example:

```sql
SELECT SUM(salary)
FROM employees;
```

### Expected Output

| SUM(salary) |
|---:|
| 1053000 |

So:

```text
Total employee salary = 1,053,000
```

---

# 9. How `SUM()` works

Your salaries are:

```text
71500
60000
66000
75000
71500
71500
71500
66000
500000
```

Conceptually:

```text
71500
+60000
+66000
+75000
+71500
+71500
+71500
+66000
+500000
----------------
1053000
```

SQL does this automatically:

```sql
SELECT SUM(salary)
FROM employees;
```

---

# 10. `SUM()` with `WHERE`

You can combine today's concepts with Lesson 2.

Suppose:

> Calculate total salary of Technology employees.

```sql
SELECT SUM(salary)
FROM employees
WHERE department = 'Technology';
```

Your Technology salaries:

```text
Rahul   71500
Amit    66000
Vikas   71500
Arjun   71500
Karan   71500
```

### Expected Output

| SUM(salary) |
|---:|
| 347000 |

---

# 11. `AVG()`

## Simple definition

`AVG()` calculates the arithmetic average.

Formula:

```text
Average = total / number of values
```

For all employees:

```sql
SELECT AVG(salary)
FROM employees;
```

Total salary:

```text
1,053,000
```

Number of employees:

```text
9
```

Therefore:

```text
1,053,000 / 9
= 117,000
```

### Expected Output

| AVG(salary) |
|---:|
| 117000.0000 |

MySQL may display a decimal representation such as:

```text
117000.0000
```

---

# 12. `AVG()` and `NULL`

Just like `COUNT(column)`, `AVG(column)` ignores `NULL` values.

Suppose salaries were:

```text
50000
60000
NULL
70000
```

Then:

```text
AVG(salary)
```

is:

```text
180000 / 3
= 60000
```

It does **not** divide by 4.

So remember:

```text
COUNT(*)       → counts rows
COUNT(column)  → ignores NULL
SUM(column)    → ignores NULL
AVG(column)    → ignores NULL
```

---

# 13. `COUNT`, `SUM`, and `AVG` together

You can use multiple aggregate functions in one query.

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees;
```

### Expected Output

| total_employees | total_salary | average_salary |
|---:|---:|---:|
| 9 | 1053000 | 117000.0000 |

This is extremely useful for dashboards.

For example:

```text
Employee Dashboard
--------------------------
Total Employees     9
Total Salary        1,053,000
Average Salary      117,000
```

One SQL query can provide all three.

---

# 14. Aliases with Aggregate Functions

You already learned aliases in Lesson 1.

Without aliases:

```sql
SELECT
    COUNT(*),
    SUM(salary),
    AVG(salary)
FROM employees;
```

The result column names may be:

```text
COUNT(*)
SUM(salary)
AVG(salary)
```

Instead:

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees;
```

Much easier to understand.

---

# 15. What problem does `GROUP BY` solve?

This is the most important concept of Lesson 5.

Suppose I ask:

> How many employees are in each department?

We don't want:

```text
Total employees = 9
```

We want:

```text
Technology → 5
HR         → 1
Senior     → 3
```

This is where `GROUP BY` comes in.

---

# 16. What is `GROUP BY`?

### Simple definition

`GROUP BY` puts rows with the same value into groups.

For your data:

```text
Technology
Technology
Technology
Technology
Technology
HR
Senior
Senior
Senior
```

`GROUP BY department` conceptually creates:

```text
Technology group
-----------------
Rahul
Amit
Vikas
Arjun
Karan

HR group
-----------------
Priya

Senior group
-----------------
Neha
Pooja
Yogesh
```

Then aggregate functions can calculate something **for each group**.

---

# 17. Basic `GROUP BY` syntax

```sql
SELECT column, aggregate_function(column)
FROM table
GROUP BY column;
```

Example:

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### Expected Output

| department | COUNT(*) |
|---|---:|
| HR | 1 |
| Senior | 3 |
| Technology | 5 |

Now we have a separate count for every department.

---

# 18. Query breakdown

Let's break this down:

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### `SELECT department`

We want to display the department.

### `COUNT(*)`

Count employees.

### `FROM employees`

Use the employees table.

### `GROUP BY department`

Create one group for each department.

Conceptually:

```text
employees
    ↓
GROUP BY department
    ↓
┌──────────────┐
│ HR           │ → 1 employee
├──────────────┤
│ Senior       │ → 3 employees
├──────────────┤
│ Technology   │ → 5 employees
└──────────────┘
```

---

# 19. `GROUP BY` + `SUM()`

Question:

> What is the total salary for each department?

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

### Expected Output

| department | total_salary |
|---|---:|
| HR | 60000 |
| Senior | 641000 |
| Technology | 347000 |

Let's verify:

### HR

```text
60000
```

### Senior

```text
75000 + 66000 + 500000
= 641000
```

### Technology

```text
71500 + 66000 + 71500 + 71500 + 71500
= 347000
```

Total:

```text
60000 + 641000 + 347000
= 1,048,000
```

Wait — notice something important.

Your table's total salary from the earlier calculation was **1,053,000**, but the department totals above sum to **1,048,000**.

Let's recalculate your attached data carefully:

```text
Rahul   71,500
Priya   60,000
Amit    66,000
Neha    75,000
Vikas   71,500
Arjun   71,500
Karan   71,500
Pooja   66,000
Yogesh 500,000
```

Technology:

```text
71,500 + 66,000 + 71,500 + 71,500 + 71,500
= 347,000
```

Senior:

```text
75,000 + 66,000 + 500,000
= 641,000
```

HR:

```text
60,000
```

Therefore:

```text
347,000 + 641,000 + 60,000
= 1,048,000
```

So the **correct total salary is ₹1,048,000**, and the average is:

```text
1,048,000 / 9
= 116,444.4444...
```

### Correct overall result

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees;
```

Expected:

| total_employees | total_salary | average_salary |
|---:|---:|---:|
| 9 | 1048000 | 116444.4444... |

**Use the database result as the source of truth**, especially when doing calculations manually.

---

# 20. `GROUP BY` + `AVG()`

Question:

> What is the average salary in each department?

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

### Expected Output

| department | average_salary |
|---|---:|
| HR | 60000.0000 |
| Senior | 213666.6667 |
| Technology | 69400.0000 |

For Technology:

```text
347000 / 5
= 69400
```

For Senior:

```text
641000 / 3
= 213666.6667
```

---

# 21. All three together

This is one of the most useful queries you'll learn today:

```sql
SELECT
    department,
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

### Expected Output

| department | employee_count | total_salary | average_salary |
|---|---:|---:|---:|
| HR | 1 | 60000 | 60000.0000 |
| Senior | 3 | 641000 | 213666.6667 |
| Technology | 5 | 347000 | 69400.0000 |

This is essentially a **department salary report**.

---

# 22. Think of `GROUP BY` like buckets

This mental model is extremely useful.

Imagine three buckets:

```text
       employees
           ↓
     GROUP BY department
           ↓
   ┌──────────────┐
   │ HR           │
   │ Priya        │
   └──────────────┘

   ┌──────────────┐
   │ Senior       │
   │ Neha         │
   │ Pooja        │
   │ Yogesh       │
   └──────────────┘

   ┌──────────────┐
   │ Technology   │
   │ Rahul        │
   │ Amit         │
   │ Vikas        │
   │ Arjun        │
   │ Karan        │
   └──────────────┘
```

Then:

```text
COUNT()
```

counts items in each bucket.

```text
SUM()
```

adds salary values in each bucket.

```text
AVG()
```

calculates average salary in each bucket.

---

# 23. `GROUP BY` does not permanently change the table

Just like `ORDER BY`, `GROUP BY` doesn't modify data.

```sql
SELECT
    department,
    COUNT(*)
FROM employees
GROUP BY department;
```

does not change:

```text
employees
```

It only creates a **grouped result set**.

---

# 24. `WHERE` + `GROUP BY`

You can filter rows **before grouping**.

Question:

> How many Technology employees are there by age greater than 25?

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE age > 25
GROUP BY department;
```

Let's identify employees with age > 25:

```text
Priya   28  HR
Neha    30  Senior
Vikas   26  Technology
Arjun   27  Technology
Karan   29  Technology
Pooja   30  Senior
Yogesh  45  Senior
```

### Expected Output

| department | employee_count |
|---|---:|
| HR | 1 |
| Senior | 3 |
| Technology | 3 |

---

# 25. Very important: `WHERE` vs `GROUP BY`

Remember:

```text
WHERE
↓
filters individual rows

GROUP BY
↓
creates groups
```

For example:

```sql
SELECT
    department,
    COUNT(*)
FROM employees
WHERE salary > 70000
GROUP BY department;
```

Conceptually:

```text
All employees
      ↓
WHERE salary > 70000
      ↓
remaining rows
      ↓
GROUP BY department
      ↓
calculate COUNT()
```

---

# 26. `GROUP BY` + `ORDER BY`

Now let's combine Lesson 4 and Lesson 5.

Question:

> Show departments from highest total salary to lowest.

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;
```

### Expected Output

| department | total_salary |
|---|---:|
| Senior | 641000 |
| Technology | 347000 |
| HR | 60000 |

Notice something interesting:

```sql
ORDER BY total_salary DESC
```

`total_salary` is an alias created by:

```sql
SUM(salary) AS total_salary
```

MySQL allows this in `ORDER BY`.

---

# 27. Top department by employee count

Question:

> Which departments have the most employees?

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC;
```

### Expected Output

| department | employee_count |
|---|---:|
| Technology | 5 |
| Senior | 3 |
| HR | 1 |

If you only wanted the first department:

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC
LIMIT 1;
```

Now we're combining:

```text
GROUP BY
+
COUNT
+
ORDER BY
+
LIMIT
```

That's already a very realistic SQL query.

---

# 28. `HAVING` — filtering groups

This is a concept you should learn alongside `GROUP BY`.

Suppose you want:

> Show only departments that have at least 3 employees.

You cannot use `WHERE` for the aggregate result.

Instead:

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 3;
```

### Expected Output

| department | employee_count |
|---|---:|
| Senior | 3 |
| Technology | 5 |

---

# 29. `WHERE` vs `HAVING`

This is a **very common interview question**.

### `WHERE`

Filters individual rows **before grouping**.

```sql
WHERE salary > 70000
```

### `HAVING`

Filters groups **after grouping/aggregation**.

```sql
HAVING COUNT(*) >= 3
```

Mental model:

```text
FROM
 ↓
WHERE       ← filter rows
 ↓
GROUP BY    ← create groups
 ↓
aggregate  ← COUNT/SUM/AVG
 ↓
HAVING      ← filter groups
 ↓
ORDER BY
 ↓
LIMIT
```

This is a simplified conceptual execution flow.

---

# 30. Example: `WHERE` + `GROUP BY` + `HAVING`

Question:

> Among employees earning more than 65,000, show departments having at least 2 employees.

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department
HAVING COUNT(*) >= 2;
```

Let's reason through it.

First:

```sql
WHERE salary > 65000
```

removes employees earning 65,000 or less.

Then:

```sql
GROUP BY department
```

creates department groups.

Then:

```sql
HAVING COUNT(*) >= 2
```

keeps only groups with at least 2 employees.

This is a very important pattern.

---

# 31. Common mistake — `WHERE COUNT(*)`

A beginner may write:

```sql
SELECT department, COUNT(*)
FROM employees
WHERE COUNT(*) >= 3
GROUP BY department;
```

❌ Incorrect.

Why?

Because `WHERE` works on **rows before aggregation**.

`COUNT(*)` is an aggregate result.

Use:

```sql
HAVING COUNT(*) >= 3
```

instead.

---

# 32. Common mistake — selecting columns incorrectly

Consider:

```sql
SELECT department, name, COUNT(*)
FROM employees
GROUP BY department;
```

This is problematic because you're grouping by department but also asking for an individual `name`.

One department contains multiple names.

For example:

```text
Technology
    Rahul
    Amit
    Vikas
    Arjun
    Karan
```

Which `name` should SQL return for Technology?

There isn't one logically defined answer.

For grouped queries, selected non-aggregated columns generally need to be part of the grouping.

A clean query is:

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

Or:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

---

# 33. Important distinction: row-level vs group-level

This is the biggest concept of Lesson 5.

### Without `GROUP BY`

```sql
SELECT AVG(salary)
FROM employees;
```

You get:

```text
ONE overall average
```

### With `GROUP BY`

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

You get:

```text
ONE average per department
```

Visual:

```text
Without GROUP BY

employees
   ↓
AVG()
   ↓
1 result
```

versus:

```text
With GROUP BY

employees
   ↓
GROUP BY department
   ↓
HR       → AVG()
Senior   → AVG()
Technology → AVG()
```

---

# 34. `COUNT(*)` vs `COUNT(column)` — Interview Important

Suppose:

```text
id | name | salary
---|------|--------
1  | A    | 50000
2  | B    | NULL
3  | C    | 70000
```

Then:

```sql
SELECT COUNT(*)
FROM employees;
```

returns:

```text
3
```

But:

```sql
SELECT COUNT(salary)
FROM employees;
```

returns:

```text
2
```

because `NULL` isn't counted.

This is one of the most common SQL interview questions.

---

# 35. Real-world backend example

Imagine an admin dashboard:

```text
EMPLOYEE ANALYTICS

Total Employees:      9
Total Payroll:        ₹1,048,000
Average Salary:       ₹116,444
```

One query:

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_payroll,
    AVG(salary) AS average_salary
FROM employees;
```

Then a department report:

```text
Department       Employees    Payroll
--------------------------------------
Technology          5         347000
Senior              3         641000
HR                  1          60000
```

Query:

```sql
SELECT
    department,
    COUNT(*) AS employees,
    SUM(salary) AS payroll
FROM employees
GROUP BY department;
```

A Node.js backend could execute these queries and return JSON to a frontend dashboard.

---

# 36. Production use cases

Aggregations are everywhere.

### E-commerce

```sql
SUM(order_amount)
```

→ total revenue

```sql
COUNT(*)
```

→ number of orders

```sql
AVG(order_amount)
```

→ average order value

---

### Banking

```sql
SUM(transaction_amount)
```

→ total transactions

```sql
COUNT(*)
```

→ number of transactions

---

### HFT / trading systems

Since you're interested in quantitative systems, aggregation becomes especially important.

Conceptually:

```text
COUNT(trades)
SUM(volume)
AVG(price)
```

could be used to calculate trading statistics.

Later, when we cover more advanced SQL, you'll encounter aggregation together with **time windows, window functions, indexes, and query optimization**.

---

# 37. Interview Questions

### Beginner

**Q1. What does `COUNT(*)` do?**

Counts rows.

---

**Q2. What does `SUM()` do?**

Adds numeric values.

---

**Q3. What does `AVG()` do?**

Calculates the average of non-NULL numeric values.

---

### Intermediate

**Q4. Difference between `COUNT(*)` and `COUNT(salary)`?**

```text
COUNT(*)      → counts rows
COUNT(salary) → counts non-NULL salary values
```

---

**Q5. What does `GROUP BY` do?**

Groups rows having the same value so aggregate functions can calculate results for each group.

---

**Q6. Difference between `WHERE` and `HAVING`?**

```text
WHERE  → filters rows before grouping
HAVING → filters groups after aggregation
```

---

### Advanced

**Q7. Find departments with more than 2 employees.**

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

---

**Q8. Find the department with the highest total salary.**

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 1;
```

---

# 38. Practice Questions

Don't look for answers yet.

## Beginner — 3

### Q1

Find the **total number of employees**.

Expected output:

```text
total_employees
```

---

### Q2

Find the **total salary of all employees**.

Use an alias:

```text
total_salary
```

---

### Q3

Find the **average salary of all employees**.

Use:

```text
average_salary
```

---

# Intermediate — 3

### Q4

Find the number of employees in each department.

Expected columns:

```text
department
employee_count
```

---

### Q5

Find the total salary of each department.

Expected columns:

```text
department
total_salary
```

---

### Q6

Find the average salary of each department and display the departments from **highest average salary to lowest average salary**.

Expected columns:

```text
department
average_salary
```

---

# Advanced — 2

### Q7

Find departments that have **at least 3 employees**.

Expected columns:

```text
department
employee_count
```

Hint:

```text
GROUP BY
HAVING
```

---

### Q8

Find the department having the **highest total salary**.

Return:

```text
department
total_salary
```

Hint:

```text
GROUP BY
SUM()
ORDER BY
LIMIT
```

---

# 39. Mini Quiz — 5 Questions

Answer these without running the queries first if possible.

### Q1

What is the difference between:

```sql
COUNT(*)
```

and:

```sql
COUNT(salary)
```

?

---

### Q2

What will this query return?

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

Will it return:

**A.** One total count

**B.** One count for each department

**C.** One row for each employee

---

### Q3

Which is correct for filtering groups with at least 3 employees?

**A**

```sql
WHERE COUNT(*) >= 3
```

**B**

```sql
HAVING COUNT(*) >= 3
```

**C**

```sql
WHERE employee_count >= 3
```

---

### Q4

What is the difference between these two queries?

```sql
SELECT AVG(salary)
FROM employees;
```

and:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

---

### Q5

Predict the result conceptually:

```sql
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC
LIMIT 1;
```

What does this query find?

---

# 40. Lesson 5 Cheat Sheet

```text
COUNT()
   ↓
How many?

SUM()
   ↓
How much total?

AVG()
   ↓
What's the average?

GROUP BY
   ↓
Calculate separately for each group

WHERE
   ↓
Filter rows

HAVING
   ↓
Filter groups
```

### Most important patterns

**Total employees:**

```sql
SELECT COUNT(*)
FROM employees;
```

**Total salary:**

```sql
SELECT SUM(salary)
FROM employees;
```

**Average salary:**

```sql
SELECT AVG(salary)
FROM employees;
```

**Employees per department:**

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

**Salary per department:**

```sql
SELECT department, SUM(salary)
FROM employees
GROUP BY department;
```

**Average salary per department:**

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

**Filter groups:**

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) >= 3;
```

**Top group:**

```sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 1;
```

---

## The key mental model

You have now learned five major query concepts:

```text
SELECT
  ↓
Which columns?

WHERE
  ↓
Which rows?

GROUP BY
  ↓
How should rows be grouped?

ORDER BY
  ↓
In what order?

LIMIT
  ↓
How many results?
```

And aggregation answers:

```text
COUNT → How many?
SUM   → How much?
AVG   → What's the average?
```

**Stop here for Lesson 5.** Complete the **8 practice questions + 5 quiz questions**. Don't move to Lesson 6 until you explicitly say **“Start Lesson 6.”**
