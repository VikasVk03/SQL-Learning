# Lesson 4 — `ORDER BY` + `LIMIT`

Great. I can see your **current `employees` table**, so from this lesson onward we'll continue using exactly this data.

### Your current data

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

> We will **not create another table** in this lesson.

---

# 1. What is `ORDER BY`?

### Simple definition

`ORDER BY` is used to **sort the rows returned by a query**.

For example:

```sql
SELECT *
FROM employees
ORDER BY salary;
```

This tells MySQL:

> "Show all employees, but arrange them according to salary."

By default, sorting is **ascending (`ASC`)**.

So the salary goes:

```text
60,000
66,000
66,000
71,500
71,500
71,500
71,500
75,000
500,000
```

---

### Technical definition

`ORDER BY` is a SQL clause used to define the **ordering of rows in the result set** based on one or more expressions/columns.

It does **not permanently change the order of rows stored in the table**.

This distinction is very important.

---

# 2. What does `ORDER BY` actually do?

Suppose your table contains:

```text
Rahul
Priya
Amit
Neha
Vikas
Arjun
Karan
Pooja
Yogesh
```

You execute:

```sql
SELECT *
FROM employees
ORDER BY salary;
```

MySQL conceptually does:

```text
employees table
       ↓
SELECT rows
       ↓
sort according to salary
       ↓
return sorted result
```

The original table is **not modified**.

If you subsequently execute:

```sql
SELECT *
FROM employees;
```

you should not think of the table as having been permanently rearranged.

---

# 3. Why do we use `ORDER BY`?

Very frequently in real applications.

For example:

### Highest-paid employees

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

### Youngest employees

```sql
SELECT *
FROM employees
ORDER BY age ASC;
```

### Alphabetical employee list

```sql
SELECT *
FROM employees
ORDER BY name ASC;
```

### Most recent/highest IDs

```sql
SELECT *
FROM employees
ORDER BY id DESC;
```

---

# 4. `ASC` vs `DESC`

There are two main sorting directions.

## `ASC` — Ascending

Small → large

```sql
ORDER BY salary ASC;
```

Example:

```text
60,000
66,000
66,000
71,500
71,500
71,500
71,500
75,000
500,000
```

`ASC` is the default, so these are equivalent:

```sql
ORDER BY salary;
```

and

```sql
ORDER BY salary ASC;
```

---

## `DESC` — Descending

Large → small

```sql
ORDER BY salary DESC;
```

Result:

```text
500,000
75,000
71,500
71,500
71,500
71,500
66,000
66,000
60,000
```

### Remember

```text
ASC  → A → Z
       1 → 9
       low → high

DESC → Z → A
       9 → 1
       high → low
```

---

# 5. Basic syntax

```sql
SELECT column1, column2
FROM table_name
ORDER BY column_name ASC;
```

Or:

```sql
SELECT column1, column2
FROM table_name
ORDER BY column_name DESC;
```

### Every part

```sql
SELECT name, salary
```

Select these columns.

```sql
FROM employees
```

Get the data from `employees`.

```sql
ORDER BY salary
```

Sort the result according to salary.

```sql
ASC
```

Sort from low → high.

---

# 6. Example 1 — Sort employees by salary

Run:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

### Expected Output

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 2 | Priya | 28 | HR | 60000 |
| 3 | Amit | 24 | Technology | 66000 |
| 8 | Pooja | 30 | Senior | 66000 |
| 1 | Rahul | 25 | Technology | 71500 |
| 5 | Vikas | 26 | Technology | 71500 |
| 6 | Arjun | 27 | Technology | 71500 |
| 7 | Karan | 29 | Technology | 71500 |
| 4 | Neha | 30 | Senior | 75000 |
| 9 | Yogesh | 45 | Senior | 500000 |

---

# 7. Example 2 — Highest salary first

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

### Expected Output

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 9 | Yogesh | 45 | Senior | 500000 |
| 4 | Neha | 30 | Senior | 75000 |
| 1 | Rahul | 25 | Technology | 71500 |
| 5 | Vikas | 26 | Technology | 71500 |
| 6 | Arjun | 27 | Technology | 71500 |
| 7 | Karan | 29 | Technology | 71500 |
| 3 | Amit | 24 | Technology | 66000 |
| 8 | Pooja | 30 | Senior | 66000 |
| 2 | Priya | 28 | HR | 60000 |

---

# 8. Sorting by `name`

You can sort text too.

```sql
SELECT *
FROM employees
ORDER BY name ASC;
```

### Expected Output

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 3 | Amit | 24 | Technology | 66000 |
| 6 | Arjun | 27 | Technology | 71500 |
| 7 | Karan | 29 | Technology | 71500 |
| 4 | Neha | 30 | Senior | 75000 |
| 8 | Pooja | 30 | Senior | 66000 |
| 2 | Priya | 28 | HR | 60000 |
| 1 | Rahul | 25 | Technology | 71500 |
| 5 | Vikas | 26 | Technology | 71500 |
| 9 | Yogesh | 45 | Senior | 500000 |

---

# 9. Sorting by age

Youngest first:

```sql
SELECT name, age
FROM employees
ORDER BY age ASC;
```

### Expected Output

| name | age |
|---|---:|
| Amit | 24 |
| Rahul | 25 |
| Vikas | 26 |
| Arjun | 27 |
| Priya | 28 |
| Karan | 29 |
| Neha | 30 |
| Pooja | 30 |
| Yogesh | 45 |

Oldest first:

```sql
SELECT name, age
FROM employees
ORDER BY age DESC;
```

---

# 10. What is `LIMIT`?

Now we introduce the second major concept.

`LIMIT` tells MySQL:

> **"Return only this many rows."**

For example:

```sql
SELECT *
FROM employees
LIMIT 3;
```

This returns only **3 rows**.

### Expected Output

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 25 | Technology | 71500 |
| 2 | Priya | 28 | HR | 60000 |
| 3 | Amit | 24 | Technology | 66000 |

But there is an important issue.

**Without `ORDER BY`, you should not rely on which 3 rows you get.**

For predictable results, combine `ORDER BY` + `LIMIT`.

---

# 11. `ORDER BY` + `LIMIT`

This is one of the most important combinations in SQL.

Suppose you want:

> Top 3 highest-paid employees.

Use:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

### Expected Output

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 9 | Yogesh | 45 | Senior | 500000 |
| 4 | Neha | 30 | Senior | 75000 |
| 1 | Rahul | 25 | Technology | 71500 |

Notice:

```sql
ORDER BY salary DESC
```

first establishes the ranking.

Then:

```sql
LIMIT 3
```

takes the first 3 rows from that ordered result.

Conceptually:

```text
All employees
     ↓
Sort salary highest → lowest
     ↓
500000
75000
71500
71500
71500
71500
66000
66000
60000
     ↓
LIMIT 3
     ↓
500000
75000
71500
```

---

# 12. Very important: `LIMIT` alone vs `ORDER BY + LIMIT`

### This:

```sql
SELECT *
FROM employees
LIMIT 3;
```

means:

> Give me 3 rows.

It does **not** mean:

> Give me the first 3 employees by ID.

---

### This:

```sql
SELECT *
FROM employees
ORDER BY id ASC
LIMIT 3;
```

means:

> Sort by ID from smallest to largest, then give me 3 rows.

Now the result is predictable:

| id | name |
|---:|---|
| 1 | Rahul |
| 2 | Priya |
| 3 | Amit |

---

# 13. Real-world example — Top 3 salaries

This is extremely common.

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

### Expected Output

| name | salary |
|---|---:|
| Yogesh | 500000 |
| Neha | 75000 |
| Rahul | 71500 |

---

# 14. Real-world example — Lowest 3 salaries

```sql
SELECT name, salary
FROM employees
ORDER BY salary ASC
LIMIT 3;
```

### Expected Output

| name | salary |
|---|---:|
| Priya | 60000 |
| Amit | 66000 |
| Pooja | 66000 |

---

# 15. Using `WHERE` + `ORDER BY` + `LIMIT`

Now let's combine concepts from **Lessons 2 and 4**.

Suppose:

> Find the top 3 highest-paid Technology employees.

Your query:

```sql
SELECT name, department, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;
```

### Execution concept

```text
FROM
 ↓
employees
 ↓
WHERE
 ↓
only Technology employees
 ↓
ORDER BY
 ↓
highest salary first
 ↓
LIMIT
 ↓
take 3
 ↓
SELECT
 ↓
return requested columns
```

### Expected Output

| name | department | salary |
|---|---|---:|
| Rahul | Technology | 71500 |
| Vikas | Technology | 71500 |
| Arjun | Technology | 71500 |

There is a tie here, which introduces an important professional concept.

---

# 16. Multiple-column `ORDER BY`

Suppose several employees have exactly the same salary.

Your data has:

```text
Rahul   71500
Vikas   71500
Arjun   71500
Karan   71500
```

If you write:

```sql
ORDER BY salary DESC
```

all four have the same salary.

You can provide a **second sorting condition**.

```sql
SELECT name, age, salary
FROM employees
ORDER BY salary DESC, age ASC;
```

Meaning:

> First sort by salary high → low.  
> If salaries are equal, sort by age low → high.

### Expected relevant order

| name | age | salary |
|---|---:|---:|
| Rahul | 25 | 71500 |
| Vikas | 26 | 71500 |
| Arjun | 27 | 71500 |
| Karan | 29 | 71500 |

---

# 17. Different directions for different columns

You can do:

```sql
SELECT name, age, salary
FROM employees
ORDER BY salary DESC, age ASC;
```

Here:

```text
salary → DESC
age    → ASC
```

This is perfectly valid.

Another example:

```sql
SELECT name, department, salary
FROM employees
ORDER BY department ASC, salary DESC;
```

Meaning:

1. Department alphabetically
2. Within each department, highest salary first

---

# 18. `LIMIT` with an offset

MySQL also supports:

```sql
LIMIT offset, count;
```

For example:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3, 3;
```

This means:

```text
offset = 3
count  = 3
```

So:

> Skip the first 3 rows and return the next 3.

With salaries sorted:

```text
1. Yogesh   500000
2. Neha      75000
3. Rahul     71500
4. Vikas     71500
5. Arjun     71500
6. Karan     71500
7. Amit      66000
8. Pooja     66000
9. Priya     60000
```

Rows 1–3 are skipped.

Rows 4–6 are returned.

### Expected Output

| id | name | salary |
|---:|---|---:|
| 5 | Vikas | 71500 |
| 6 | Arjun | 71500 |
| 7 | Karan | 71500 |

---

# 19. Alternative `LIMIT` syntax

MySQL also supports:

```sql
LIMIT 3 OFFSET 3;
```

This is equivalent to:

```sql
LIMIT 3, 3;
```

I recommend understanding both.

### Readability

This:

```sql
LIMIT 3 OFFSET 3;
```

can be easier for beginners to understand as:

```text
return 3 rows
after skipping 3 rows
```

---

# 20. Pagination — real backend usage

This is where `LIMIT` becomes extremely important.

Imagine your application has:

```text
10,000 employees
```

You don't want to send all 10,000 records to the browser at once.

You might have:

```text
Page 1 → 20 employees
Page 2 → next 20
Page 3 → next 20
...
```

For example:

```sql
SELECT id, name, department, salary
FROM employees
ORDER BY id ASC
LIMIT 20 OFFSET 0;
```

Page 1.

Page 2:

```sql
SELECT id, name, department, salary
FROM employees
ORDER BY id ASC
LIMIT 20 OFFSET 20;
```

Page 3:

```sql
SELECT id, name, department, salary
FROM employees
ORDER BY id ASC
LIMIT 20 OFFSET 40;
```

The general formula is:

```text
OFFSET = (page_number - 1) × page_size
```

For page 5 with 20 records:

```text
(5 - 1) × 20
= 80
```

So:

```sql
LIMIT 20 OFFSET 80;
```

---

# 21. Important production issue with pagination

Consider:

```sql
SELECT *
FROM employees
LIMIT 20 OFFSET 1000;
```

For very large datasets, large offsets can become inefficient because the database may need to process/skip many rows.

Later, when we reach **indexes and query optimization**, we'll learn a more scalable technique called **keyset/cursor pagination**.

For now, just remember:

> `LIMIT/OFFSET` is simple and useful, but very large offsets can become inefficient.

---

# 22. Query execution order

You have now learned:

- `SELECT`
- `FROM`
- `WHERE`
- `ORDER BY`
- `LIMIT`

A simplified conceptual execution order is:

```text
FROM
  ↓
WHERE
  ↓
SELECT
  ↓
ORDER BY
  ↓
LIMIT
```

But SQL is **written** as:

```sql
SELECT ...
FROM ...
WHERE ...
ORDER BY ...
LIMIT ...;
```

For example:

```sql
SELECT name, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;
```

Don't write:

```sql
SELECT ...
FROM ...
LIMIT ...
ORDER BY ...
WHERE ...
```

The clause order matters.

---

# 23. Query breakdown

Let's completely break down:

```sql
SELECT name, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;
```

### `SELECT`

```sql
SELECT name, salary
```

Return only:

```text
name
salary
```

### `FROM`

```sql
FROM employees
```

Read rows from `employees`.

### `WHERE`

```sql
WHERE department = 'Technology'
```

Keep only Technology employees.

### `ORDER BY`

```sql
ORDER BY salary DESC
```

Arrange those employees from highest salary to lowest.

### `LIMIT`

```sql
LIMIT 3
```

Return only the first 3 rows.

---

# 24. `ORDER BY` does NOT modify your table

This is a very important distinction.

When you execute:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

you are **not changing** employee records.

Compare:

| Command | Changes stored data? |
|---|---|
| `SELECT` | ❌ No |
| `WHERE` | ❌ No |
| `ORDER BY` | ❌ No |
| `LIMIT` | ❌ No |
| `INSERT` | ✅ Yes |
| `UPDATE` | ✅ Yes |
| `DELETE` | ✅ Yes |

So `ORDER BY` is a **result presentation/query operation**.

---

# 25. Common mistakes

## Mistake 1 — Forgetting `DESC`

You want highest salary first:

❌

```sql
SELECT *
FROM employees
ORDER BY salary;
```

This gives lowest → highest.

Correct:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

---

## Mistake 2 — Assuming `LIMIT` gives highest salaries

❌

```sql
SELECT *
FROM employees
LIMIT 3;
```

This does **not** mean top 3 salaries.

Correct:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

---

## Mistake 3 — Wrong clause order

❌

```sql
SELECT *
FROM employees
LIMIT 3
ORDER BY salary DESC;
```

Correct:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

---

## Mistake 4 — Forgetting that ties exist

You have four employees with salary `71500`.

If you do:

```sql
ORDER BY salary DESC
LIMIT 3;
```

only three rows will be returned, even though four employees share that salary.

If your application requires deterministic ordering, add a tie-breaker:

```sql
ORDER BY salary DESC, id ASC
LIMIT 3;
```

This is a very good production habit.

---

# 26. Best practices

### 1. Explicitly specify direction when clarity matters

Instead of:

```sql
ORDER BY salary;
```

you can write:

```sql
ORDER BY salary ASC;
```

It makes your intention obvious.

---

### 2. Use a tie-breaker

Instead of:

```sql
ORDER BY salary DESC
```

consider:

```sql
ORDER BY salary DESC, id ASC
```

when deterministic ordering matters.

---

### 3. Don't use `SELECT *` unnecessarily

Instead of:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

production code may use:

```sql
SELECT id, name, department, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

This avoids retrieving unnecessary columns.

---

### 4. Use `ORDER BY` with pagination

Don't build pagination around:

```sql
SELECT *
FROM employees
LIMIT 20 OFFSET 20;
```

Prefer:

```sql
SELECT *
FROM employees
ORDER BY id ASC
LIMIT 20 OFFSET 20;
```

because you need a defined ordering.

---

# 27. Real-world backend example

Imagine your frontend has:

> **Top Employees**

The backend might execute:

```sql
SELECT id, name, department, salary
FROM employees
ORDER BY salary DESC
LIMIT 10;
```

The database returns the top 10 rows.

Node.js/Express could then send them as JSON:

```text
Database
   ↓
SQL query
   ↓
MySQL
   ↓
10 rows
   ↓
Node.js
   ↓
REST API
   ↓
Frontend
```

This pattern is extremely common.

---

# 28. Interview perspective

### Beginner

**Q: What does `ORDER BY` do?**

It sorts rows in the result set.

---

### Beginner

**Q: What is the default order?**

`ASC`, ascending.

---

### Beginner

**Q: How do you sort highest salary first?**

```sql
ORDER BY salary DESC
```

---

### Intermediate

**Q: How do you find the top 5 highest-paid employees?**

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 5;
```

---

### Intermediate

**Q: Can you sort using multiple columns?**

Yes.

```sql
ORDER BY salary DESC, age ASC;
```

The first column has priority.

---

### Intermediate

**Q: Does `ORDER BY` modify the table?**

No. It only controls the ordering of the query result.

---

### Advanced

**Q: Why can `LIMIT` without `ORDER BY` be problematic?**

Because the database is not being asked for a particular ordering, so you should not rely on the returned row order for deterministic application behavior.

---

### Advanced

**Q: What is pagination?**

Returning a large result set in smaller chunks/pages using mechanisms such as `LIMIT` and `OFFSET`.

---

# 29. Practice Questions

Don't look for answers yet. **Solve these yourself.**

## Beginner — 3

### Q1

Display all employees from the **lowest salary to highest salary**.

---

### Q2

Display only:

```text
name
age
```

and sort employees from **oldest to youngest**.

---

### Q3

Display the **3 employees with the lowest salaries**.

---

# Intermediate — 3

### Q4

Display the **top 3 highest-paid Technology employees**.

Expected columns:

```text
name
department
salary
```

---

### Q5

Display all employees sorted by:

1. department alphabetically
2. within each department, salary from highest to lowest

---

### Q6

Display employees sorted by salary from highest to lowest, but when two employees have the same salary, display the **younger employee first**.

---

# Advanced — 2

### Q7

You need to display the **second-highest group of 3 employees by salary**.

In other words:

```text
skip top 3
return next 3
```

Write the query.

---

### Q8

Write a query for a backend API that displays **page 2**, where each page contains **2 employees**, sorted by `id` ascending.

Think carefully about:

```text
page size
page number
OFFSET
ORDER BY
LIMIT
```

---

# 30. Mini Quiz

Answer these without running SQL if possible.

### Q1

What is the difference between:

```sql
ORDER BY salary ASC
```

and

```sql
ORDER BY salary DESC
```

---

### Q2

What does this query mean?

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 2;
```

---

### Q3

Which is correct?

**A**

```sql
SELECT *
FROM employees
LIMIT 3
ORDER BY salary DESC;
```

**B**

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

---

### Q4

Does this modify the employee records?

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

Answer **Yes/No** and explain why.

---

### Q5

What does this mean?

```sql
LIMIT 4 OFFSET 8;
```

---

# 31. The most important mental model from Lesson 4

Remember this:

```text
WHERE
  ↓
Which rows do I want?

ORDER BY
  ↓
In what order do I want them?

LIMIT
  ↓
How many do I want?
```

For example:

```sql
SELECT name, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;
```

Think:

```text
employees
    ↓
keep Technology employees
    ↓
sort highest salary first
    ↓
take first 3
    ↓
show name + salary
```

---

# 32. Lesson 4 Summary

| Concept | Purpose | Example |
|---|---|---|
| `ORDER BY` | Sort result | `ORDER BY salary` |
| `ASC` | Low → high / A → Z | `ORDER BY salary ASC` |
| `DESC` | High → low / Z → A | `ORDER BY salary DESC` |
| Multiple sorting | Secondary ordering | `ORDER BY salary DESC, age ASC` |
| `LIMIT` | Restrict number of rows | `LIMIT 3` |
| `OFFSET` | Skip rows | `LIMIT 3 OFFSET 3` |
| Pagination | Return results in pages | `LIMIT 20 OFFSET 20` |

### Core syntax

```sql
SELECT columns
FROM employees
WHERE condition
ORDER BY column ASC/DESC
LIMIT number;
```

And remember:

```text
SELECT  → which columns?
WHERE   → which rows?
ORDER BY → what order?
LIMIT   → how many rows?
```

**Stop here for Lesson 4.** Solve the **8 practice questions + 5 quiz questions**. When you're ready for the next lesson, explicitly say **“Start Lesson 5”**.
