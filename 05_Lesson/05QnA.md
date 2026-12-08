# QnA

Quiz: 

1. first, counts all rows and second counts all excluding null values .. if total employee are 9 but one have null in salary column than count(salary) outputs 8.
2. B
3. B
4. fist give average of all row in salary columns .. second find avg and group department wise.
5. given query gives department having highest employee count

USE company;

```sql
SELECT * 
FROM employees;

SELECT COUNT(*)
FROM employees;

SELECT COUNT(*) AS total_employees
FROM employees;

SELECT COUNT(*) AS total
FROM employees;

SELECT COUNT(name) 
FROM employees;

SELECT COUNT(*)
FROM employees
WHERE department = 'Technology';

SELECT SUM(salary) 
FROM employees;

SELECT SUM(salary) AS total_salary
FROM employees;

SELECT SUM(salary) 
FROM employees
WHERE department = 'Technology';

SELECT SUM(salary) AS tech_salary
FROM employees
WHERE department = 'Technology';

SELECT AVG(salary)
FROM employees;

select * from employees;

INSERT INTO employees
( name, age, department)
VALUES
('Smit', 24, 'HR');


SELECT SUM(salary)
FROM employees;

INSERT INTO employees
(name, department, salary)
VALUES
('Pranjal', 'Finance', 45000);


SELECT AVG(age) AS avg_age
FROM employees;

SELECT AVG(salary) AS avg_salary
FROM employees;

SELECT 
	COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees;
    
SELECT 
	COUNT(*),
    SUM(salary),
    AVG(salary)
FROM employees;

SELECT 
	department,
    COUNT(*)
FROM employees
GROUP BY department;

SELECT 
	department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;

SELECT 
	department,
    AVG(age) AS avg_age
FROM employees
GROUP BY department;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
WHERE age > 25
GROUP BY department;


SELECT 
	department,
    COUNT(*)
FROM employees
WHERE salary > 70000
GROUP BY department;

SELECT 
	department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC
LIMIT 1;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 3;

SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department
HAVING COUNT(*) >= 2;


-- Explain me why i can not put name it is error
SELECT 
	name,
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department
HAVING COUNT(*) >= 2;


-- practice questions
SELECT COUNT(*) AS total_employees
FROM employees;

SELECT SUM(salary) AS total_salary
FROM employees;

SELECT AVG(salary) AS average_salary
FROM employees;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department;

SELECT 
	department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;

SELECT 
	department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
ORDER BY AVG(salary) DESC;

SELECT 
	department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 3;

SELECT 
	department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY SUM(salary);

SELECT 
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY SUM(salary) DESC
LIMIT 1;

```

Excellent work. **Lesson 5 is completed successfully.** Your quiz answers are correct, and your SQL practice is strong.

There is one particularly important concept in your code that deserves a deeper explanation: **why `name` causes an error with `GROUP BY department`**.

Also, your data has now changed because you inserted **Smit** and **Pranjal**, so let's account for that.

---

# 1. Mini Quiz Evaluation

## Q1 — ✅ Correct

You said:

> first counts all rows and second counts all excluding null values

Exactly.

If:

```text
employees = 9
salary NULL = 1
```

then:

```sql
COUNT(*)
```

→ `9`

while:

```sql
COUNT(salary)
```

→ `8`

Important rule:

```text
COUNT(*)       → counts rows
COUNT(column)  → counts non-NULL values
```

---

## Q2 — ✅ Correct

You answered **B**.

Correct:

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

returns **one result for each department**.

---

## Q3 — ✅ Correct

You answered **B**.

Correct:

```sql
HAVING COUNT(*) >= 3
```

`COUNT()` is an aggregate, so it belongs in `HAVING`, not `WHERE`.

---

## Q4 — ✅ Correct

You understood the key distinction:

```sql
SELECT AVG(salary)
FROM employees;
```

→ one overall average.

While:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

→ one average **per department**.

---

## Q5 — ✅ Correct

You said:

> department having highest employee count

Exactly.

```sql
SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY employee_count DESC
LIMIT 1;
```

means:

```text
group by department
      ↓
count employees in each
      ↓
highest count first
      ↓
take 1
```

---

# 2. Your Practice — Excellent

Your practice answers are essentially correct.

### Q1 ✅

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

### Q2 ✅

```sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

### Q3 ✅

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

### Q4 ✅

```sql
SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

### Q5 ✅

```sql
SELECT 
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

### Q6 ✅

```sql
SELECT 
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
ORDER BY AVG(salary) DESC;
```

Correct.

A slightly cleaner production version is:

```sql
SELECT 
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
ORDER BY average_salary DESC;
```

Because you already created:

```sql
AVG(salary) AS average_salary
```

so you can use the alias in `ORDER BY`.

---

### Q7 ✅

```sql
SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 3;
```

Correct.

---

### Q8 — Final query ✅

You first wrote:

```sql
ORDER BY SUM(salary);
```

That gives **lowest → highest**.

But then you correctly wrote:

```sql
SELECT 
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY SUM(salary) DESC
LIMIT 1;
```

This correctly finds the department with the **highest total salary**.

Even cleaner:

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

# 3. Now Your Important Question: Why Can't You Put `name`?

You wrote:

```sql
SELECT 
    name,
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department
HAVING COUNT(*) >= 2;
```

And MySQL gives an error.

This is a **very important SQL concept**.

Let's understand it intuitively.

---

# 4. What does `GROUP BY department` actually do?

Suppose after:

```sql
WHERE salary > 65000
```

you have something like:

| name | department | salary |
|---|---|---:|
| Rahul | Technology | 71500 |
| Amit | Technology | 66000 |
| Vikas | Technology | 71500 |
| Arjun | Technology | 71500 |
| Karan | Technology | 71500 |
| Neha | Senior | 75000 |
| Pooja | Senior | 66000 |
| Yogesh | Senior | 500000 |

Now execute:

```sql
GROUP BY department
```

SQL creates groups:

```text
Technology
├── Rahul
├── Amit
├── Vikas
├── Arjun
└── Karan

Senior
├── Neha
├── Pooja
└── Yogesh
```

Now your query says:

```sql
SELECT name, department, COUNT(*)
```

The problem is:

### What `name` should SQL return for Technology?

There are **five names**:

```text
Rahul
Amit
Vikas
Arjun
Karan
```

Which one should SQL choose?

```text
Rahul?  ❓
Amit?   ❓
Vikas?  ❓
Arjun?  ❓
Karan?  ❓
```

There is no logically correct single answer.

That's why SQL rejects it when strict grouping rules such as MySQL's `ONLY_FULL_GROUP_BY` are enabled.

---

# 5. The Golden Rule

When using `GROUP BY`, every column in `SELECT` generally needs to be one of these:

### Option 1 — It is in `GROUP BY`

```sql
SELECT department
FROM employees
GROUP BY department;
```

Here:

```text
department → grouped
```

---

### Option 2 — It is aggregated

For example:

```sql
SELECT 
    department,
    COUNT(*),
    AVG(salary)
FROM employees
GROUP BY department;
```

Here:

```text
department → GROUP BY
COUNT(*)   → aggregate
AVG()      → aggregate
```

Everything has a defined meaning.

---

# 6. Why `COUNT(*)` works but `name` doesn't

Look at:

```sql
SELECT 
    department,
    COUNT(*)
FROM employees
GROUP BY department;
```

For Technology:

```text
Technology
├── Rahul
├── Amit
├── Vikas
├── Arjun
└── Karan
```

`COUNT(*)` can simply say:

```text
5
```

There is exactly one answer.

But:

```sql
SELECT name
```

has multiple possible answers.

That's the fundamental difference.

---

# 7. What if we put `name` in `GROUP BY`?

You could write:

```sql
SELECT 
    name,
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department, name;
```

Now SQL is happy because both:

```text
department
name
```

are grouping columns.

But something important changes.

Instead of:

```text
Technology → 5
Senior     → 3
```

you'll effectively get groups like:

```text
Technology + Rahul → 1
Technology + Amit  → 1
Technology + Vikas → 1
Technology + Arjun → 1
Technology + Karan → 1
Senior + Neha      → 1
...
```

Why?

Because you changed the grouping level.

You are no longer asking:

> "How many employees are in each department?"

You're asking:

> "How many rows exist for each employee within each department?"

Since each employee is unique, it's usually `1`.

---

# 8. Think About the Level of Your Question

This is a very useful professional SQL concept.

### Question:

> How many employees are in each department?

Your grouping level is:

```text
department
```

So:

```sql
GROUP BY department
```

---

### Question:

> How many employees are there for each department and age?

Now your grouping level is:

```text
department + age
```

So:

```sql
GROUP BY department, age
```

---

### Question:

> How many rows exist for each employee?

Then:

```sql
GROUP BY name
```

---

Your `GROUP BY` should match the **level of detail you want in the result**.

---

# 9. What if I actually want the names?

Good question.

Suppose you want:

> Show each department and all employee names belonging to it.

You can't simply do:

```sql
SELECT department, name
FROM employees
GROUP BY department;
```

because there can be many names per department.

One approach in MySQL is an aggregate function called `GROUP_CONCAT()`:

```sql
SELECT
    department,
    GROUP_CONCAT(name) AS employees
FROM employees
GROUP BY department;
```

Conceptually:

| department | employees |
|---|---|
| HR | Priya, Smit |
| Senior | Neha, Pooja, Yogesh |
| Technology | Rahul, Amit, Vikas, Arjun, Karan |
| Finance | Pranjal |

`GROUP_CONCAT()` is itself an aggregation technique: multiple values become one result.

**Don't worry about mastering `GROUP_CONCAT()` yet**; I'm mentioning it so you understand that SQL isn't saying "names can never be selected with grouping." The issue is that multiple names need to be **combined somehow** if you're producing one row per department.

---

# 10. Your New Data Changed the Results

You inserted:

```sql
INSERT INTO employees
(name, age, department)
VALUES
('Smit', 24, 'HR');
```

Smit has:

```text
salary = NULL
```

Then:

```sql
INSERT INTO employees
(name, department, salary)
VALUES
('Pranjal', 'Finance', 45000);
```

So your table now has **11 employees**.

Your departments are now approximately:

```text
Technology → 5
Senior     → 3
HR         → 2
Finance    → 1
```

Therefore:

```sql
SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

should give:

| department | employee_count |
|---|---:|
| Finance | 1 |
| HR | 2 |
| Senior | 3 |
| Technology | 5 |

---

# 11. Your `COUNT(salary)` Now Becomes Very Interesting

Because Smit has:

```text
salary = NULL
```

Run:

```sql
SELECT COUNT(*) AS total_rows
FROM employees;
```

Expected:

```text
11
```

But:

```sql
SELECT COUNT(salary) AS employees_with_salary
FROM employees;
```

Expected:

```text
10
```

because Smit's `salary` is `NULL`.

This is an excellent real example of the difference we discussed.

---

# 12. `SUM()` and `AVG()` Also Ignore Smit's NULL Salary

Consider:

```sql
SELECT
    COUNT(*) AS total_employees,
    COUNT(salary) AS employees_with_salary,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees;
```

The conceptual result is:

```text
total_employees       → 11
employees_with_salary → 10
total_salary          → salaries of 10 employees
average_salary        → total salary / 10
```

Smit is still counted by:

```sql
COUNT(*)
```

but his NULL salary isn't included in:

```sql
COUNT(salary)
SUM(salary)
AVG(salary)
```

This is **very important in real production reporting**.

---

# 13. Another Important Detail From Your Query

You wrote:

```sql
SELECT 
    department,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 65000
GROUP BY department
HAVING COUNT(*) >= 2;
```

This is a very good query.

The execution logic is:

```text
employees
   ↓
WHERE salary > 65000
   ↓
remove employees with salary <= 65000
   ↓
GROUP BY department
   ↓
count each department
   ↓
HAVING COUNT(*) >= 2
   ↓
keep departments with 2+ employees
```

This demonstrates that you understand the difference between:

```text
WHERE
```

and:

```text
HAVING
```

which is one of the most important concepts in SQL.

---

# 14. Your Lesson 5 Performance

| Topic | Result |
|---|---|
| `COUNT(*)` | ✅ Excellent |
| `COUNT(column)` | ✅ Excellent |
| `SUM()` | ✅ Excellent |
| `AVG()` | ✅ Excellent |
| `GROUP BY` | ✅ Excellent |
| `WHERE + GROUP BY` | ✅ Excellent |
| `HAVING` | ✅ Excellent |
| `GROUP BY + ORDER BY` | ✅ Excellent |
| `GROUP BY + LIMIT` | ✅ Excellent |
| `NULL` with aggregates | ✅ Good |
| Understanding grouping error | 🔥 Important concept learned |

### Lesson 5: **Completed**

Your biggest takeaway should be:

```text
GROUP BY department
        ↓
one result row per department
        ↓
every SELECT expression must make sense
at the department level
```

So:

```sql
SELECT department, COUNT(*)
```

✅ Makes sense.

```sql
SELECT department, AVG(salary)
```

✅ Makes sense.

```sql
SELECT department, name
```

❌ Doesn't make sense if a department contains multiple names.

---

### Your next lesson

When you're ready, say:

**\`Start Lesson 6\`**

Lesson 6 will be **JOINs**. This is where we'll introduce a second table **only because JOINs genuinely require multiple related tables**, and I'll create the complete table/data for you before we query it.
