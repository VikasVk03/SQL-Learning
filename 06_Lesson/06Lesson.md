# Lesson 6 — JOINs

Excellent. You've now learned:

```text
Lesson 1 → INSERT / SELECT
Lesson 2 → WHERE
Lesson 3 → UPDATE / DELETE
Lesson 4 → ORDER BY / LIMIT
Lesson 5 → COUNT / SUM / AVG / GROUP BY
```

Now we reach one of the **most important SQL concepts for backend development**:

# `JOIN`

JOINs are fundamental because real production databases almost never keep all information in one table.

For example:

```text
employees
    ↓
employee information

employee_profiles
    ↓
email, city, experience, etc.
```

A JOIN allows SQL to combine related rows from those tables.

---

# 1. Why do we need JOINs?

Your current `employees` table contains:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 25 | Technology | 71500 |
| 2 | Priya | 28 | HR | 60000 |
| 3 | Amit | 24 | Technology | 66000 |
| ... | ... | ... | ... | ... |

Imagine we also need:

```text
email
city
experience
```

We could put everything into `employees`:

```text
employees
------------------------------------------------
id
name
age
department
salary
email
city
experience
...
```

But real applications usually split logically different information into separate tables.

For example:

```text
employees
-----------------------
id
name
age
department
salary


employee_profiles
-----------------------
employee_id
email
city
experience_years
```

Then we connect them using:

```text
employees.id
       ↓
employee_profiles.employee_id
```

This relationship is what a JOIN uses.

---

# 2. We need one additional table

You previously told me to use `employees` as the primary table and only introduce another table when genuinely necessary.

**JOIN genuinely requires multiple tables**, so we'll introduce exactly one additional table:

```text
employee_profiles
```

We will **not modify your `employees` table**.

---

# 3. Create `employee_profiles`

Run this in your `company` database:

```sql
USE company;

CREATE TABLE employee_profiles (
    profile_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_id INT NOT NULL,
    email VARCHAR(150),
    city VARCHAR(100),
    experience_years INT
);
```

Notice something important:

```sql
employee_id INT NOT NULL
```

This stores the `employees.id` value of the employee whose profile this is.

For example:

```text
employees
id = 1
name = Rahul

        ↓

employee_profiles
employee_id = 1
email = rahul@example.com
```

---

# 4. Insert profile data

Let's insert profiles for **some**, but not all, employees.

This is intentional.

It will allow us to understand the difference between:

```text
INNER JOIN
LEFT JOIN
```

Run:

```sql
INSERT INTO employee_profiles
(employee_id, email, city, experience_years)
VALUES
(1, 'rahul@example.com', 'Mumbai', 2),
(2, 'priya@example.com', 'Delhi', 4),
(3, 'amit@example.com', 'Pune', 1),
(4, 'neha@example.com', 'Bangalore', 6),
(5, 'vikas@example.com', 'Mumbai', 3),
(6, 'arjun@example.com', 'Hyderabad', 4),
(7, 'karan@example.com', 'Chennai', 5),
(8, 'pooja@example.com', 'Delhi', 7);
```

Notice:

```text
employees
1 Rahul     → profile exists
2 Priya     → profile exists
3 Amit      → profile exists
4 Neha      → profile exists
5 Vikas     → profile exists
6 Arjun     → profile exists
7 Karan     → profile exists
8 Pooja     → profile exists
9 Yogesh    → NO profile
10 Smit     → NO profile
11 Pranjal  → NO profile
```

This is deliberate.

---

# 5. Verify the second table

Run:

```sql
SELECT *
FROM employee_profiles;
```

Expected:

| profile_id | employee_id | email | city | experience_years |
|---:|---:|---|---|---:|
| 1 | 1 | rahul@example.com | Mumbai | 2 |
| 2 | 2 | priya@example.com | Delhi | 4 |
| 3 | 3 | amit@example.com | Pune | 1 |
| 4 | 4 | neha@example.com | Bangalore | 6 |
| 5 | 5 | vikas@example.com | Mumbai | 3 |
| 6 | 6 | arjun@example.com | Hyderabad | 4 |
| 7 | 7 | karan@example.com | Chennai | 5 |
| 8 | 8 | pooja@example.com | Delhi | 7 |

---

# 6. What is a JOIN?

### Simple definition

A JOIN combines rows from two or more tables based on a related column.

For example:

```text
employees.id
     =
employee_profiles.employee_id
```

Then SQL can produce:

| employee | salary | email | city |
|---|---:|---|---|
| Rahul | 71500 | rahul@example.com | Mumbai |
| Priya | 60000 | priya@example.com | Delhi |
| Amit | 66000 | amit@example.com | Pune |

---

# 7. The relationship

Our two tables are:

```text
employees
------------------
id       ←──────┐
name             │
age              │
department       │
salary           │
                 │
                 │
employee_profiles
------------------
profile_id       │
employee_id ─────┘
email
city
experience_years
```

The connection is:

```text
employees.id = employee_profiles.employee_id
```

This is called the **JOIN condition**.

---

# 8. First JOIN — `INNER JOIN`

The most common JOIN to learn first is:

```text
INNER JOIN
```

### Simple definition

`INNER JOIN` returns only rows where a matching record exists in **both tables**.

Think:

```text
employees        employee_profiles
    ○                  ○
       intersection
          ↓
       INNER JOIN
```

Only matching employees are returned.

---

# 9. Basic INNER JOIN syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.column = table2.column;
```

Our example:

```sql
SELECT
    employees.id,
    employees.name,
    employees.salary,
    employee_profiles.email,
    employee_profiles.city
FROM employees
INNER JOIN employee_profiles
    ON employees.id = employee_profiles.employee_id;
```

---

# 10. Query breakdown

Let's understand every part.

### `FROM employees`

```sql
FROM employees
```

Our primary table.

---

### `INNER JOIN employee_profiles`

```sql
INNER JOIN employee_profiles
```

Connect the second table.

---

### `ON`

```sql
ON employees.id = employee_profiles.employee_id
```

This tells MySQL **how the tables are related**.

It means:

```text
employees.id
       =
employee_profiles.employee_id
```

---

# 11. Expected INNER JOIN result

Because we created profiles for employees 1–8:

| id | name | salary | email | city |
|---:|---|---:|---|---|
| 1 | Rahul | 71500 | rahul@example.com | Mumbai |
| 2 | Priya | 60000 | priya@example.com | Delhi |
| 3 | Amit | 66000 | amit@example.com | Pune |
| 4 | Neha | 75000 | neha@example.com | Bangalore |
| 5 | Vikas | 71500 | vikas@example.com | Mumbai |
| 6 | Arjun | 71500 | arjun@example.com | Hyderabad |
| 7 | Karan | 71500 | karan@example.com | Chennai |
| 8 | Pooja | 66000 | pooja@example.com | Delhi |

What happened to:

```text
Yogesh
Smit
Pranjal
```

They aren't returned because they don't have matching profiles.

That's the key behavior of:

# `INNER JOIN = matching rows only`

---

# 12. `JOIN` vs `INNER JOIN`

In MySQL:

```sql
JOIN
```

is equivalent to:

```sql
INNER JOIN
```

So these are equivalent:

```sql
SELECT *
FROM employees
JOIN employee_profiles
    ON employees.id = employee_profiles.employee_id;
```

and:

```sql
SELECT *
FROM employees
INNER JOIN employee_profiles
    ON employees.id = employee_profiles.employee_id;
```

For readability, many developers explicitly write:

```sql
INNER JOIN
```

---

# 13. Table aliases

You already learned aliases in Lesson 1.

With JOINs, aliases become extremely useful.

Instead of:

```sql
employees.id
employee_profiles.employee_id
```

we can write:

```sql
e.id
p.employee_id
```

Example:

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id;
```

This is much cleaner.

### Meaning

```text
e → employees
p → employee_profiles
```

---

# 14. Why aliases matter in JOINs

Imagine two tables both contain:

```text
id
```

If you write:

```sql
SELECT id
```

MySQL may not know which `id` you mean.

Instead:

```sql
SELECT e.id
```

means:

> `id` from employees.

And:

```sql
SELECT p.profile_id
```

means:

> `profile_id` from employee_profiles.

Using aliases makes the source explicit.

---

# 15. `LEFT JOIN`

Now we introduce the second major JOIN.

### Simple definition

`LEFT JOIN` returns:

> **All rows from the left table + matching rows from the right table.**

If there is no match, columns from the right table become `NULL`.

Our query:

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employees AS e
LEFT JOIN employee_profiles AS p
    ON e.id = p.employee_id;
```

---

# 16. Why is it called `LEFT JOIN`?

Look at:

```sql
FROM employees AS e
LEFT JOIN employee_profiles AS p
```

The table on the **left** is:

```text
employees
```

LEFT JOIN says:

> Keep every row from `employees`.

Even if there is no profile.

---

# 17. Expected LEFT JOIN result

Now we get all 11 employees.

| id | name | salary | email | city |
|---:|---|---:|---|---|
| 1 | Rahul | 71500 | rahul@example.com | Mumbai |
| 2 | Priya | 60000 | priya@example.com | Delhi |
| 3 | Amit | 66000 | amit@example.com | Pune |
| 4 | Neha | 75000 | neha@example.com | Bangalore |
| 5 | Vikas | 71500 | vikas@example.com | Mumbai |
| 6 | Arjun | 71500 | arjun@example.com | Hyderabad |
| 7 | Karan | 71500 | karan@example.com | Chennai |
| 8 | Pooja | 66000 | pooja@example.com | Delhi |
| 9 | Yogesh | 500000 | NULL | NULL |
| 10 | Smit | NULL | NULL | NULL |
| 11 | Pranjal | 45000 | NULL | NULL |

Notice:

```text
Yogesh
Smit
Pranjal
```

are present.

But:

```text
email = NULL
city = NULL
```

because they have no matching profile.

---

# 18. INNER JOIN vs LEFT JOIN

This is one of the most important things to memorize.

### INNER JOIN

```text
Only matching rows
```

```text
employees ∩ profiles
```

Result:

```text
8 employees
```

---

### LEFT JOIN

```text
All employees
+
matching profiles where available
```

Result:

```text
11 employees
```

Mental model:

```text
INNER JOIN

employees      profiles
   \              /
    \            /
     \__________/
       matches
```

```text
LEFT JOIN

employees ───────────────→ keep ALL
             +
        matching profiles
```

---

# 19. Finding employees without profiles

This is a very useful real-world pattern.

Question:

> Which employees don't have an employee profile?

Use:

```sql
SELECT
    e.id,
    e.name
FROM employees AS e
LEFT JOIN employee_profiles AS p
    ON e.id = p.employee_id
WHERE p.employee_id IS NULL;
```

### Expected Output

| id | name |
|---:|---|
| 9 | Yogesh |
| 10 | Smit |
| 11 | Pranjal |

This pattern is extremely important:

```text
LEFT JOIN
+
WHERE right_table.column IS NULL
```

means:

> Find records in the left table that don't have a matching record in the right table.

---

# 20. Why does `WHERE p.employee_id IS NULL` work?

Remember the LEFT JOIN result:

| employee | profile |
|---|---|
| Rahul | profile |
| Priya | profile |
| ... | ... |
| Yogesh | NULL |
| Smit | NULL |
| Pranjal | NULL |

Then:

```sql
WHERE p.employee_id IS NULL
```

keeps only:

```text
Yogesh
Smit
Pranjal
```

This is called an **anti-join pattern**.

You don't need to memorize the term yet, but understand the pattern.

---

# 21. `RIGHT JOIN`

A RIGHT JOIN is the opposite perspective.

```sql
SELECT
    e.name,
    p.email,
    p.city
FROM employees AS e
RIGHT JOIN employee_profiles AS p
    ON e.id = p.employee_id;
```

This means:

> Keep every row from `employee_profiles`.

Our profile table currently has a matching employee for every row, so the result contains the 8 profiles.

---

# 22. LEFT JOIN vs RIGHT JOIN

Think:

```text
LEFT JOIN
```

→ keep everything from the table on the left.

```text
RIGHT JOIN
```

→ keep everything from the table on the right.

For example:

```sql
FROM employees e
LEFT JOIN employee_profiles p
```

means:

```text
KEEP ALL employees
```

while:

```sql
FROM employees e
RIGHT JOIN employee_profiles p
```

means:

```text
KEEP ALL profiles
```

---

# 23. Why developers often prefer LEFT JOIN

Although RIGHT JOIN is valid SQL, many developers prefer rewriting it as a LEFT JOIN.

Instead of:

```sql
FROM employees e
RIGHT JOIN employee_profiles p
    ON e.id = p.employee_id
```

you can swap the table order:

```sql
FROM employee_profiles p
LEFT JOIN employees e
    ON e.id = p.employee_id
```

Same logical idea, but LEFT JOIN tends to make query structure easier to read consistently.

You don't need to avoid RIGHT JOIN entirely; just understand that **LEFT JOIN is commonly preferred for readability**.

---

# 24. MySQL and `FULL OUTER JOIN`

You may hear about:

```text
FULL OUTER JOIN
```

Conceptually it means:

> Keep all rows from both tables, matching where possible.

However, **MySQL does not provide a native `FULL OUTER JOIN` syntax**.

Some databases such as PostgreSQL support it directly.

In MySQL, equivalent behavior can be constructed using combinations such as `LEFT JOIN`, `RIGHT JOIN`, and `UNION`.

We won't go deeply into that today.

---

# 25. JOIN with `WHERE`

You can filter joined results.

Question:

> Show Technology employees with their profile information.

```sql
SELECT
    e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
WHERE e.department = 'Technology';
```

### Expected Output

| name | department | salary | email | city |
|---|---|---:|---|---|
| Rahul | Technology | 71500 | rahul@example.com | Mumbai |
| Amit | Technology | 66000 | amit@example.com | Pune |
| Vikas | Technology | 71500 | vikas@example.com | Mumbai |
| Arjun | Technology | 71500 | arjun@example.com | Hyderabad |
| Karan | Technology | 71500 | karan@example.com | Chennai |

This combines:

```text
Lesson 2 → WHERE
Lesson 6 → JOIN
```

---

# 26. JOIN with `ORDER BY`

You can also use Lesson 4.

Question:

> Show employees with profiles, highest salary first.

```sql
SELECT
    e.name,
    e.salary,
    p.email,
    p.city
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
ORDER BY e.salary DESC;
```

---

# 27. JOIN with `LIMIT`

Top 3 highest-paid employees who have profiles:

```sql
SELECT
    e.name,
    e.salary,
    p.email
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
ORDER BY e.salary DESC
LIMIT 3;
```

### Expected Output

| name | salary | email |
|---|---:|---|
| Neha | 75000 | neha@example.com |
| Rahul | 71500 | rahul@example.com |
| Vikas | 71500 | vikas@example.com |

Because the four 71,500 employees are tied, exact ordering among them can be made deterministic:

```sql
ORDER BY e.salary DESC, e.id ASC
LIMIT 3;
```

Then:

| name | salary |
|---|---:|
| Neha | 75000 |
| Rahul | 71500 |
| Vikas | 71500 |

---

# 28. JOIN with `COUNT()`

Now we're combining Lesson 5 and Lesson 6.

Question:

> How many employees have a profile?

```sql
SELECT COUNT(*) AS employees_with_profiles
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id;
```

### Expected Output

| employees_with_profiles |
|---:|
| 8 |

Because 8 employees have profiles.

---

# 29. JOIN + `GROUP BY`

Here's where JOINs become really powerful.

Question:

> How many employees are in each city?

```sql
SELECT
    p.city,
    COUNT(*) AS employee_count
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
GROUP BY p.city;
```

Expected:

| city | employee_count |
|---|---:|
| Bangalore | 1 |
| Chennai | 1 |
| Delhi | 2 |
| Hyderabad | 1 |
| Mumbai | 2 |
| Pune | 1 |

Now we're combining:

```text
JOIN
+
GROUP BY
+
COUNT
```

This is very common in real backend reporting.

---

# 30. JOIN + `SUM()`

Question:

> What is the total salary by city?

```sql
SELECT
    p.city,
    SUM(e.salary) AS total_salary
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
GROUP BY p.city;
```

Expected:

| city | total_salary |
|---|---:|
| Bangalore | 75000 |
| Chennai | 71500 |
| Delhi | 126000 |
| Hyderabad | 71500 |
| Mumbai | 143000 |
| Pune | 66000 |

Notice:

```text
Delhi:
Priya   60000
Pooja   66000
------------
126000
```

And:

```text
Mumbai:
Rahul   71500
Vikas   71500
------------
143000
```

---

# 31. JOIN + `AVG()`

Question:

> What is the average salary by city?

```sql
SELECT
    p.city,
    AVG(e.salary) AS average_salary
FROM employees AS e
INNER JOIN employee_profiles AS p
    ON e.id = p.employee_id
GROUP BY p.city;
```

This uses:

```text
employees.salary
        ↓
JOIN
        ↓
employee_profiles.city
        ↓
GROUP BY city
        ↓
AVG(salary)
```

---

# 32. Important: Which table does a column come from?

In a JOIN query, be explicit.

Instead of:

```sql
SELECT name, email
```

prefer:

```sql
SELECT
    e.name,
    p.email
```

Instead of:

```sql
ORDER BY salary
```

prefer:

```sql
ORDER BY e.salary
```

This is especially important when both tables have similarly named columns.

Use:

```text
e.column
p.column
```

as a habit.

---

# 33. JOIN condition vs WHERE condition

This is a very important distinction.

Consider:

```sql
SELECT
    e.name,
    p.email
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE e.department = 'Technology';
```

There are two different jobs:

### `ON`

```sql
ON e.id = p.employee_id
```

Defines **how the tables are connected**.

### `WHERE`

```sql
WHERE e.department = 'Technology'
```

Defines **which joined rows you want**.

Mental model:

```text
ON
↓
How are these tables related?

WHERE
↓
Which resulting rows do I want?
```

---

# 34. A very important LEFT JOIN trap

Consider:

```sql
SELECT
    e.name,
    p.email
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE p.city = 'Mumbai';
```

A beginner might expect:

> All employees, with Mumbai profiles where available.

But that's not what this query does.

Because:

```sql
WHERE p.city = 'Mumbai'
```

removes rows where `p.city` is `NULL`.

So employees without profiles disappear.

In effect, the LEFT JOIN behaves much more like an INNER JOIN for this condition.

---

# 35. Filtering in `ON` instead

Suppose you want:

> Keep all employees, but only attach a Mumbai profile when one exists.

Use:

```sql
SELECT
    e.name,
    p.email,
    p.city
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
    AND p.city = 'Mumbai';
```

Now all employees remain.

This distinction is extremely important in production SQL.

Don't worry if this feels advanced; just remember:

```text
LEFT JOIN + WHERE on right table
```

can remove your unmatched rows.

---

# 36. JOIN execution mental model

For a simple INNER JOIN:

```sql
SELECT ...
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE e.department = 'Technology'
ORDER BY e.salary DESC
LIMIT 3;
```

Conceptually:

```text
employees
    +
employee_profiles
    ↓
match using ON
    ↓
joined rows
    ↓
WHERE
    ↓
Technology only
    ↓
ORDER BY
    ↓
highest salary
    ↓
LIMIT
    ↓
3 rows
```

This combines almost everything you've learned so far.

---

# 37. Real-world backend example

Imagine your backend API endpoint:

```text
GET /api/employees
```

The frontend needs:

```json
{
  "id": 1,
  "name": "Rahul",
  "salary": 71500,
  "email": "rahul@example.com",
  "city": "Mumbai"
}
```

The data is stored across:

```text
employees
+
employee_profiles
```

The backend can use:

```sql
SELECT
    e.id,
    e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id;
```

Then Node.js/PHP/etc. converts the result into JSON.

This is exactly why JOINs matter for backend developers.

---

# 38. JOIN types cheat sheet

| JOIN | What it returns |
|---|---|
| `INNER JOIN` | Only matching rows |
| `LEFT JOIN` | All left rows + matches |
| `RIGHT JOIN` | All right rows + matches |
| `FULL OUTER JOIN` | All rows from both sides; MySQL doesn't support it natively |

Visual:

```text
INNER JOIN

A ∩ B
```

```text
LEFT JOIN

A + matching B
```

```text
RIGHT JOIN

B + matching A
```

---

# 39. Most important difference

Given:

```text
employees = 11
profiles = 8
```

### INNER JOIN

```text
8 rows
```

because 8 employees have profiles.

### LEFT JOIN

```text
11 rows
```

because all employees are preserved.

This should be automatic in your mind.

---

# 40. Common mistakes

## Mistake 1 — Forgetting `ON`

❌

```sql
SELECT *
FROM employees e
INNER JOIN employee_profiles p;
```

For a normal JOIN, you need to specify how rows relate.

Correct:

```sql
SELECT *
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id;
```

---

## Mistake 2 — Joining the wrong columns

❌

```sql
ON e.id = p.profile_id
```

Our relationship is:

```text
e.id
 ↓
p.employee_id
```

So:

```sql
ON e.id = p.employee_id
```

---

## Mistake 3 — Forgetting table aliases

Instead of:

```sql
SELECT id, name
```

prefer:

```sql
SELECT e.id, e.name
```

when working with multiple tables.

---

## Mistake 4 — Using INNER JOIN when you need all employees

If you need employees who don't have profiles too:

❌

```sql
INNER JOIN
```

Use:

```sql
LEFT JOIN
```

---

## Mistake 5 — Accidentally filtering NULLs after LEFT JOIN

Be careful with:

```sql
LEFT JOIN ...
WHERE p.city = 'Mumbai'
```

because unmatched rows have:

```text
p.city = NULL
```

and will be removed.

---

# 41. Best practices

### 1. Use aliases

Good:

```sql
FROM employees AS e
LEFT JOIN employee_profiles AS p
```

---

### 2. Qualify columns

Good:

```sql
SELECT e.name, e.salary, p.email
```

rather than relying on ambiguous column names.

---

### 3. Use meaningful JOIN conditions

Good:

```sql
ON e.id = p.employee_id
```

---

### 4. Don't use `SELECT *` in production JOIN queries unnecessarily

Instead of:

```sql
SELECT *
```

prefer:

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    p.email,
    p.city
```

This makes the API contract clearer and avoids returning unnecessary data.

---

# 42. Interview Perspective

### Beginner

**Q: What is a JOIN?**

A JOIN combines related rows from multiple tables using a matching condition.

---

### Beginner

**Q: What is an INNER JOIN?**

Returns only rows with matches in both tables.

---

### Beginner

**Q: What is a LEFT JOIN?**

Returns all rows from the left table and matching rows from the right table. Unmatched right-side columns become `NULL`.

---

### Intermediate

**Q: Difference between INNER JOIN and LEFT JOIN?**

```text
INNER JOIN → only matches
LEFT JOIN  → all left rows + matches
```

---

### Intermediate

**Q: What is `ON` used for?**

It specifies the condition used to match rows between tables.

---

### Intermediate

**Q: Can JOINs be combined with GROUP BY?**

Yes.

```sql
SELECT p.city, COUNT(*)
FROM employees e
JOIN employee_profiles p
    ON e.id = p.employee_id
GROUP BY p.city;
```

---

### Advanced

**Q: How do you find employees who don't have profiles?**

```sql
SELECT e.id, e.name
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE p.employee_id IS NULL;
```

---

### Advanced

**Q: Why can adding a condition on the right table in WHERE change a LEFT JOIN's behavior?**

Because unmatched rows contain `NULL` for the right table, and a condition such as:

```sql
WHERE p.city = 'Mumbai'
```

filters those NULL rows out.

---

# 43. Practice Questions

**Important:** Execute the `CREATE TABLE` and `INSERT` statements first. Do not modify `employees`.

## Beginner — 3

### Q1

Display:

```text
employee name
email
```

for employees who have a profile.

Use `INNER JOIN`.

---

### Q2

Display:

```text
name
salary
city
```

for **all employees**, including employees who don't have profiles.

Use `LEFT JOIN`.

---

### Q3

Display:

```text
name
email
```

for employees who **do not have a profile**.

Hint:

```text
LEFT JOIN
+
IS NULL
```

---

# Intermediate — 3

### Q4

Display Technology employees with:

```text
name
salary
email
city
```

Sort by salary from highest to lowest.

---

### Q5

Find how many employees have profiles.

Expected column:

```text
employees_with_profiles
```

---

### Q6

Find the **total salary for each city** using the employee profile information.

Expected:

```text
city
total_salary
```

Sort highest total salary first.

---

# Advanced — 2

### Q7

Find the **average salary for each city**, but only include cities where the average salary is greater than `70000`.

Expected:

```text
city
average_salary
```

Hint:

```text
JOIN
GROUP BY
AVG()
HAVING
```

---

### Q8

Find the **highest-paid employee who has a profile**.

Return:

```text
name
salary
email
city
```

Hint:

```text
INNER JOIN
ORDER BY
LIMIT
```

---

# 44. Mini Quiz — 5 Questions

### Q1

What is the difference between:

```sql
INNER JOIN
```

and:

```sql
LEFT JOIN
```

?

---

### Q2

In this query:

```sql
SELECT *
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id;
```

What is the purpose of:

```sql
ON e.id = p.employee_id
```

?

---

### Q3

Suppose:

```text
employees = 11 rows
employee_profiles = 8 rows
```

and every profile belongs to a valid employee.

How many rows will this return?

```sql
SELECT *
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id;
```

And how many will this return?

```sql
SELECT *
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id;
```

---

### Q4

Why does this query find employees without profiles?

```sql
SELECT e.name
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE p.employee_id IS NULL;
```

Explain the logic in your own words.

---

### Q5

What is wrong with this query conceptually?

```sql
SELECT
    e.name,
    p.email
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE p.city = 'Mumbai';
```

If the requirement is:

> **"Show all employees, but only attach their Mumbai profile if they have one."**

Where should the `p.city = 'Mumbai'` condition go?

---

# 45. Lesson 6 Cheat Sheet

### INNER JOIN

```sql
SELECT ...
FROM employees e
INNER JOIN employee_profiles p
    ON e.id = p.employee_id;
```

**Only matching rows.**

---

### LEFT JOIN

```sql
SELECT ...
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id;
```

**All employees + matching profiles.**

---

### Find unmatched rows

```sql
SELECT ...
FROM employees e
LEFT JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE p.employee_id IS NULL;
```

**Employees without profiles.**

---

### JOIN + WHERE

```sql
SELECT ...
FROM employees e
JOIN employee_profiles p
    ON e.id = p.employee_id
WHERE e.department = 'Technology';
```

**Join first conceptually, then filter the result.**

---

### JOIN + GROUP BY

```sql
SELECT
    p.city,
    COUNT(*) AS employee_count
FROM employees e
JOIN employee_profiles p
    ON e.id = p.employee_id
GROUP BY p.city;
```

**Calculate statistics using data from both tables.**

---

# 46. The Mental Model You Should Remember

Think of JOIN as:

```text
TABLE A                         TABLE B
employees                       employee_profiles

id ─────────────────────────── employee_id
       "these two rows
        belong together"
                    ↓
                  JOIN
                    ↓
             combined result
```

And the four core concepts are:

```text
INNER JOIN
    ↓
only matching rows

LEFT JOIN
    ↓
everything from left + matches

ON
    ↓
how tables are related

WHERE
    ↓
which resulting rows you want
```

You've now moved from querying **one table** to querying **relational data across tables**, which is a major step toward professional SQL.

**Stop here for Lesson 6.** First create `employee_profiles`, insert the 8 profiles, then solve the **8 practice questions + 5 quiz questions**. Do not move to Lesson 7 until you explicitly say **“Start Lesson 7.”**
