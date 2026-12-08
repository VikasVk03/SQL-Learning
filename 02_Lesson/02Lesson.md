# Lesson 2 — `WHERE` + Filtering in SQL

In Lesson 1, you learned:

- `INSERT` → add rows
- `SELECT` → read data
- `SELECT name, salary` → choose **which columns**
- `FROM employees` → choose **which table**

Now we learn one of the most important SQL concepts:

> **`WHERE` decides which rows should be returned.**

We'll use **only the `employees` table** throughout this lesson.

---

# 1. Definition

## Simple definition

`WHERE` is used to **filter rows** based on a condition.

Suppose `employees` contains:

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

If you execute:

```sql
SELECT * 
FROM employees;
```

you get **all 8 rows**.

But if you want only IT employees:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | IT | 50000.00 |
| 3 | Amit | 24 | IT | 45000.00 |
| 5 | Vikas | 26 | IT | 55000.00 |
| 6 | Arjun | 27 | IT | 65000.00 |
| 7 | Karan | 29 | IT | 70000.00 |

### Technical definition

`WHERE` is a SQL clause that specifies a **Boolean/search condition** used to determine which rows qualify for a query.

Conceptually:

```text
Table
  ↓
Check WHERE condition for each row
  ↓
TRUE  → keep row
FALSE → discard row
```

---

# 2. What does `WHERE` actually do?

Consider:

```sql
SELECT *
FROM employees
WHERE age = 24;
```

MySQL examines the rows:

```text
Rahul → age 24 → TRUE  → return
Priya → age 28 → FALSE → ignore
Amit  → age 24 → TRUE  → return
Neha  → age 30 → FALSE → ignore
...
```

So:

```text
WHERE = row filter
```

This is an important distinction:

```sql
SELECT name, salary
FROM employees
WHERE department = 'IT';
```

There are two separate decisions:

### `SELECT`

Which **columns**?

```text
name
salary
```

### `WHERE`

Which **rows**?

```text
department = IT
```

Think:

```text
SELECT → columns
WHERE  → rows
```

---

# 3. Why do we use `WHERE`?

Real databases can contain:

```text
10 rows
1,000 rows
1 million rows
100 million rows
```

You usually don't want everything.

For example:

### Find one employee

```sql
SELECT *
FROM employees
WHERE id = 5;
```

### Find IT employees

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

### Find employees earning more than ₹60,000

```sql
SELECT *
FROM employees
WHERE salary > 60000;
```

### Find employees aged 30

```sql
SELECT *
FROM employees
WHERE age = 30;
```

Filtering is fundamental to practically every backend application.

---

# 4. Basic syntax

The standard pattern is:

```sql
SELECT columns
FROM table
WHERE condition;
```

Example:

```sql
SELECT name, salary
FROM employees
WHERE salary > 60000;
```

Let's break it down.

### `SELECT`

Tells MySQL which columns you want.

```sql
SELECT name, salary
```

### `FROM`

Specifies the table.

```sql
FROM employees
```

### `WHERE`

Starts the filtering condition.

```sql
WHERE salary > 60000
```

### `salary`

Column being checked.

### `>`

Comparison operator.

### `60000`

Value being compared.

---

# 5. Comparison operators

These are extremely important.

| Operator | Meaning |
|---|---|
| `=` | equal to |
| `!=` | not equal to |
| `<>` | not equal to |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal to |
| `<=` | less than or equal to |

Let's practice each using `employees`.

---

# 6. Equal to `=`

## Example 1 — employees aged 24

```sql
SELECT *
FROM employees
WHERE age = 24;
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | IT | 50000.00 |
| 3 | Amit | 24 | IT | 45000.00 |

The condition is:

```sql
age = 24
```

---

## Example 2 — IT employees

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Notice:

```sql
'IT'
```

is in **single quotes** because it is text.

Numbers don't require quotes:

```sql
WHERE age = 24
```

Text:

```sql
WHERE department = 'IT'
```

---

# 7. Greater than `>`

Find employees earning more than ₹60,000:

```sql
SELECT *
FROM employees
WHERE salary > 60000;
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 4 | Neha | 30 | Finance | 75000.00 |
| 6 | Arjun | 27 | IT | 65000.00 |
| 7 | Karan | 29 | IT | 70000.00 |
| 8 | Pooja | 30 | HR | 66000.00 |

Important:

```sql
> 60000
```

means **strictly greater than**.

So an employee earning exactly `60000` is NOT included.

---

# 8. Greater than or equal to `>=`

Now include ₹60,000:

```sql
SELECT *
FROM employees
WHERE salary >= 60000;
```

Expected Output:

| id | name | salary |
|---:|---|---:|
| 2 | Priya | 60000.00 |
| 4 | Neha | 75000.00 |
| 6 | Arjun | 65000.00 |
| 7 | Karan | 70000.00 |
| 8 | Pooja | 66000.00 |

Difference:

```sql
> 60000
```

means:

```text
60000 is excluded
```

while:

```sql
>= 60000
```

means:

```text
60000 is included
```

---

# 9. Less than `<`

Find employees younger than 27:

```sql
SELECT *
FROM employees
WHERE age < 27;
```

Expected Output:

| id | name | age |
|---:|---|---:|
| 1 | Rahul | 24 |
| 3 | Amit | 24 |
| 5 | Vikas | 26 |

`27` itself is excluded.

---

# 10. Less than or equal to `<=`

```sql
SELECT *
FROM employees
WHERE age <= 27;
```

Expected Output:

| id | name | age |
|---:|---|---:|
| 1 | Rahul | 24 |
| 3 | Amit | 24 |
| 5 | Vikas | 26 |
| 6 | Arjun | 27 |

Now age `27` is included.

---

# 11. Not equal `!=`

Find employees who are **not in IT**:

```sql
SELECT *
FROM employees
WHERE department != 'IT';
```

Expected Output:

| id | name | department |
|---:|---|---|
| 2 | Priya | HR |
| 4 | Neha | Finance |
| 8 | Pooja | HR |

MySQL also supports:

```sql
WHERE department <> 'IT';
```

Both mean:

```text
not equal
```

---

# 12. Combining conditions with `AND`

This is where filtering becomes much more powerful.

Suppose you want:

> Employees in IT **AND** salary greater than ₹60,000.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary > 60000;
```

Expected Output:

| id | name | department | salary |
|---:|---|---|---:|
| 6 | Arjun | IT | 65000.00 |
| 7 | Karan | IT | 70000.00 |

## Why?

Each row must satisfy **both** conditions.

```text
department = IT
        AND
salary > 60000
```

Think:

```text
Condition A = TRUE
Condition B = TRUE

TRUE AND TRUE = TRUE
```

If either one is false:

```text
TRUE AND FALSE = FALSE
FALSE AND TRUE = FALSE
FALSE AND FALSE = FALSE
```

---

# 13. Another `AND` example

Find employees:

> age >= 25 AND salary >= 60000

```sql
SELECT *
FROM employees
WHERE age >= 25
AND salary >= 60000;
```

Expected Output:

| id | name | age | salary |
|---:|---|---:|---:|
| 2 | Priya | 28 | 60000.00 |
| 4 | Neha | 30 | 75000.00 |
| 6 | Arjun | 27 | 65000.00 |
| 7 | Karan | 29 | 70000.00 |
| 8 | Pooja | 30 | 66000.00 |

---

# 14. Combining conditions with `OR`

`OR` means:

> At least one condition must be true.

Suppose you want employees from:

```text
IT OR HR
```

Use:

```sql
SELECT *
FROM employees
WHERE department = 'IT'
OR department = 'HR';
```

Expected Output:

| id | name | department |
|---:|---|---|
| 1 | Rahul | IT |
| 2 | Priya | HR |
| 3 | Amit | IT |
| 5 | Vikas | IT |
| 6 | Arjun | IT |
| 7 | Karan | IT |
| 8 | Pooja | HR |

---

# 15. `AND` vs `OR`

This is extremely important.

### `AND`

All conditions must be true.

```sql
WHERE age >= 25
AND salary >= 60000
```

### `OR`

At least one condition must be true.

```sql
WHERE department = 'IT'
OR department = 'HR'
```

Mental model:

```text
AND → BOTH
OR  → ANY
```

---

# 16. Using parentheses with `AND` and `OR`

Consider:

```sql
SELECT *
FROM employees
WHERE department = 'IT'
OR department = 'HR'
AND salary > 60000;
```

This can be confusing.

SQL operator precedence matters.

A safer and clearer approach is:

```sql
SELECT *
FROM employees
WHERE (department = 'IT' OR department = 'HR')
AND salary > 60000;
```

Now the intention is obvious:

```text
             IT
              OR
             HR
              ↓
      salary > 60000
```

Expected Output:

| id | name | department | salary |
|---:|---|---|---:|
| 6 | Arjun | IT | 65000.00 |
| 7 | Karan | IT | 70000.00 |
| 8 | Pooja | HR | 66000.00 |

**Best practice:** when mixing `AND` and `OR`, use parentheses to make your intended logic explicit.

---

# 17. `BETWEEN`

`BETWEEN` is useful when you want a range.

For example:

> Employees whose salary is between ₹50,000 and ₹70,000.

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 50000 AND 70000;
```

Expected Output:

| id | name | salary |
|---:|---|---:|
| 1 | Rahul | 50000.00 |
| 2 | Priya | 60000.00 |
| 5 | Vikas | 55000.00 |
| 6 | Arjun | 65000.00 |
| 7 | Karan | 70000.00 |
| 8 | Pooja | 66000.00 |

### Important

`BETWEEN` is **inclusive**.

That means:

```text
50000 included
70000 included
```

Equivalent logic:

```sql
WHERE salary >= 50000
AND salary <= 70000;
```

So:

```sql
BETWEEN 50000 AND 70000
```

means:

```text
>= 50000 AND <= 70000
```

---

# 18. `IN`

Suppose you want employees from:

```text
IT
HR
Finance
```

Instead of:

```sql
WHERE department = 'IT'
OR department = 'HR'
OR department = 'Finance'
```

you can use:

```sql
SELECT *
FROM employees
WHERE department IN ('IT', 'HR', 'Finance');
```

Expected Output:

All 8 employees in your current sample data.

`IN` essentially asks:

> Does this value belong to this list?

For example:

```text
department = IT
```

Check:

```text
IT ∈ {IT, HR, Finance}
```

Yes → return row.

---

# 19. `NOT IN`

The opposite:

```sql
SELECT *
FROM employees
WHERE department NOT IN ('IT', 'HR');
```

Expected Output:

| id | name | department |
|---:|---|---|
| 4 | Neha | Finance |

Meaning:

```text
department is neither IT nor HR
```

---

# 20. Text filtering

You can filter text exactly:

```sql
SELECT *
FROM employees
WHERE name = 'Rahul';
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 1 | Rahul | 24 | IT | 50000.00 |

Another:

```sql
SELECT *
FROM employees
WHERE department = 'Finance';
```

Expected Output:

| id | name | department |
|---:|---|---|
| 4 | Neha | Finance |

---

# 21. `LIKE` — pattern matching

Now we reach an extremely useful text-filtering operation.

Suppose you don't know the complete name but want names beginning with `A`.

```sql
SELECT *
FROM employees
WHERE name LIKE 'A%';
```

Expected Output:

| id | name |
|---:|---|
| 3 | Amit |
| 6 | Arjun |

Here:

```text
%
```

means:

> zero or more characters.

Therefore:

```sql
'A%'
```

means:

```text
A
A + anything
```

Examples:

```text
Amit
Arjun
Ankit
Ananya
```

would all match.

---

# 22. `LIKE` with `%`

### Starts with A

```sql
WHERE name LIKE 'A%'
```

### Ends with a

```sql
WHERE name LIKE '%a'
```

### Contains `i`

```sql
WHERE name LIKE '%i%'
```

### Contains `ar`

```sql
WHERE name LIKE '%ar%'
```

The `%` can represent zero or more characters.

---

# 23. `_` wildcard

There is another wildcard:

```text
_
```

It represents **exactly one character**.

Example:

```sql
SELECT *
FROM employees
WHERE name LIKE '_mit';
```

This means:

```text
one character + mit
```

So:

```text
Amit
```

matches.

But:

```text
Aarmit
```

doesn't match that exact four-character pattern.

Another example:

```sql
WHERE name LIKE 'A___'
```

means:

```text
A + exactly 3 characters
```

So `Amit` matches.

---

# 24. `LIKE` vs `=`

This distinction is important.

### Exact matching

```sql
WHERE name = 'Amit'
```

Means:

```text
name must equal Amit
```

### Pattern matching

```sql
WHERE name LIKE 'A%'
```

Means:

```text
name starts with A
```

So `LIKE` is more flexible.

---

# 25. `NULL` — very important

Now we need to understand something fundamental.

Suppose an employee has no salary value:

```text
salary = NULL
```

`NULL` does **not** mean:

```text
0
```

and does not mean:

```text
''
```

It means:

> the value is missing/unknown/not present.

You should **not** write:

```sql
WHERE salary = NULL;
```

That is incorrect for testing NULL.

Use:

```sql
WHERE salary IS NULL;
```

And:

```sql
WHERE salary IS NOT NULL;
```

### Example

```sql
SELECT *
FROM employees
WHERE salary IS NOT NULL;
```

This returns employees where salary has a value.

---

# 26. Why doesn't `= NULL` work?

This is a deeper SQL concept.

Normal comparison:

```sql
50000 = 50000
```

produces:

```text
TRUE
```

But SQL treats `NULL` as an unknown/missing value.

Therefore:

```sql
salary = NULL
```

doesn't mean "salary is missing."

Use the dedicated operators:

```sql
IS NULL
IS NOT NULL
```

Remember this rule:

> **Never use `= NULL` to test for NULL.**

---

# 27. Selecting specific columns with `WHERE`

You don't need to use:

```sql
SELECT *
```

You can combine filtering with specific columns.

Example:

```sql
SELECT name, salary
FROM employees
WHERE department = 'IT';
```

Expected Output:

| name | salary |
|---|---:|
| Rahul | 50000.00 |
| Amit | 45000.00 |
| Vikas | 55000.00 |
| Arjun | 65000.00 |
| Karan | 70000.00 |

This is a very common real-world pattern.

---

# 28. `WHERE` with the primary key

Because `id` uniquely identifies an employee, you can search for a specific employee:

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Expected Output:

| id | name | age | department | salary |
|---:|---|---:|---|---:|
| 6 | Arjun | 27 | IT | 65000.00 |

This pattern becomes extremely important when you learn `UPDATE` and `DELETE`.

For example:

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

We will learn `UPDATE` in **Lesson 3**.

---

# 29. Clause order

For the concepts we've learned so far, the basic order is:

```sql
SELECT
FROM
WHERE
```

Example:

```sql
SELECT name, salary
FROM employees
WHERE salary > 60000;
```

Don't write:

```sql
SELECT name, salary
WHERE salary > 60000
FROM employees;
```

The SQL clause order matters.

Later you'll learn:

```text
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT
```

Don't worry about those yet—we'll learn them step by step.

---

# 30. Word-by-word breakdown

Take this query:

```sql
SELECT name, salary
FROM employees
WHERE department = 'IT'
AND salary >= 60000;
```

### `SELECT`

Retrieve data.

### `name, salary`

Return these two columns.

### `FROM`

Specify the source table.

### `employees`

The table being queried.

### `WHERE`

Start filtering rows.

### `department`

Column being tested.

### `=`

Must equal.

### `'IT'`

Text value.

### `AND`

A second condition must also be true.

### `salary`

Salary column.

### `>=`

Greater than or equal to.

### `60000`

Numeric value.

So the entire query means:

> Return the name and salary of employees whose department is IT and whose salary is at least ₹60,000.

Expected Output:

| name | salary |
|---|---:|
| Arjun | 65000.00 |
| Karan | 70000.00 |

---

# 31. Real-world backend example

Imagine your frontend has:

```text
GET /employees?department=IT
```

Your Node.js backend might eventually execute a parameterized query such as:

```sql
SELECT id, name, age, department, salary
FROM employees
WHERE department = ?;
```

The application supplies:

```text
IT
```

to the parameter.

This is much safer than constructing SQL by directly concatenating user input.

For example, avoid patterns like:

```text
"... WHERE department = '" + userInput + "'"
```

because untrusted input can create SQL injection vulnerabilities.

We'll study production CRUD and parameterized queries much more deeply in Lesson 12.

---

# 32. Common mistakes

## Mistake 1 — forgetting quotes around text

Wrong:

```sql
SELECT *
FROM employees
WHERE department = IT;
```

Correct:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

---

## Mistake 2 — using quotes unnecessarily for numbers

This may work due to MySQL's type conversion:

```sql
WHERE age = '24';
```

But prefer:

```sql
WHERE age = 24;
```

because `age` is numeric.

Use:

```text
'Rahul' → text
24      → number
50000   → number
```

---

## Mistake 3 — using `= NULL`

Wrong:

```sql
WHERE salary = NULL;
```

Correct:

```sql
WHERE salary IS NULL;
```

---

## Mistake 4 — forgetting `WHERE`

This becomes especially dangerous with `UPDATE` and `DELETE`.

For example:

```sql
DELETE FROM employees;
```

means:

> delete all rows.

We will discuss this carefully in Lesson 3.

---

## Mistake 5 — using `AND` when you need `OR`

Suppose you want IT or HR.

Wrong:

```sql
WHERE department = 'IT'
AND department = 'HR';
```

A single row cannot normally have department equal to both values simultaneously.

Correct:

```sql
WHERE department = 'IT'
OR department = 'HR';
```

Or:

```sql
WHERE department IN ('IT', 'HR');
```

---

## Mistake 6 — misunderstanding `BETWEEN`

Remember:

```sql
BETWEEN 50000 AND 70000
```

includes both boundaries.

```text
50000 ✓
70000 ✓
```

---

# 33. Important comparison cheat sheet

| Requirement | Query |
|---|---|
| Equal | `WHERE age = 24` |
| Not equal | `WHERE age != 24` |
| Greater | `WHERE salary > 60000` |
| Greater/equal | `WHERE salary >= 60000` |
| Less | `WHERE age < 27` |
| Less/equal | `WHERE age <= 27` |
| Multiple conditions | `WHERE age > 25 AND salary > 50000` |
| Either condition | `WHERE department = 'IT' OR department = 'HR'` |
| Range | `WHERE salary BETWEEN 50000 AND 70000` |
| List | `WHERE department IN ('IT', 'HR')` |
| Exclude list | `WHERE department NOT IN ('IT', 'HR')` |
| Pattern | `WHERE name LIKE 'A%'` |
| NULL | `WHERE salary IS NULL` |
| Not NULL | `WHERE salary IS NOT NULL` |

---

# 34. Important mental model

Remember this:

```text
                    employees table
                          │
                          ▼
                     WHERE filter
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
            TRUE                    FALSE
              │                       │
              ▼                       ▼
        return row               discard row
```

And:

```text
SELECT → WHICH COLUMNS?
WHERE  → WHICH ROWS?
```

This distinction will be extremely important throughout SQL.

---

# 35. Practice — Don't look for answers yet

Use your existing `employees` table.

## Beginner — 1

Display all employees whose age is `30`.

---

## Beginner — 2

Display only:

```text
name
department
```

for employees working in `IT`.

---

## Beginner — 3

Display employees whose salary is greater than `60000`.

---

# Intermediate — 1

Display employees who:

```text
are in IT
AND
are earning more than 55000
```

---

# Intermediate — 2

Display employees whose age is between `25` and `30`, inclusive.

---

# Intermediate — 3

Display employees belonging to either:

```text
HR
Finance
```

Use `IN`.

---

# Advanced — 1

Display only:

```text
name
age
salary
```

for employees who:

```text
are NOT in HR
AND
salary >= 55000
```

---

# Advanced — 2

Display employees whose names:

- start with `A`, **OR**
- start with `P`

Try to solve it using `LIKE` and `OR`.

---

# 36. Mini Quiz

Answer these without executing them first.

### Q1

What is the difference between:

```sql
SELECT name, salary
FROM employees;
```

and:

```sql
SELECT name, salary
FROM employees
WHERE salary > 60000;
```

---

### Q2

What is the difference between:

```sql
=
```

and:

```sql
>=
```

---

### Q3

What is wrong with this query?

```sql
SELECT *
FROM employees
WHERE department = IT;
```

---

### Q4

What is the difference between:

```sql
WHERE department = 'IT'
OR department = 'HR'
```

and:

```sql
WHERE department IN ('IT', 'HR')
```

---

### Q5

How should you check whether salary is NULL?

A.

```sql
WHERE salary = NULL
```

B.

```sql
WHERE salary IS NULL
```

---

# 37. Lesson 2 Summary

You've now learned the foundation of SQL filtering.

### Core concept

```sql
SELECT ...
FROM employees
WHERE condition;
```

### Comparison operators

```text
=     equal
!=    not equal
<>    not equal
>     greater
<     less
>=    greater/equal
<=    less/equal
```

### Logical operators

```text
AND → all conditions
OR  → at least one condition
```

### Range

```sql
BETWEEN
```

Remember: **inclusive**.

### Multiple values

```sql
IN (...)
```

### Pattern matching

```sql
LIKE
```

with:

```text
% → zero or more characters
_ → exactly one character
```

### NULL

```sql
IS NULL
IS NOT NULL
```

Never:

```sql
= NULL
```

### Most important mental model

```text
SELECT → columns
WHERE  → rows
```

---

## Your task now

Run the **8 practice queries** on your `employees` table and answer the **5-question quiz**.

Send me your SQL queries + quiz answers. I'll check each one, explain any mistakes, and **only after you explicitly say `Start Lesson 3`** will we move to `UPDATE + DELETE`.