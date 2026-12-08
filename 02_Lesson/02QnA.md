# QnA

mini Quiz:

1. first Query outputs name and salary of all records from employees table. second, outputs name and salary of employees whose salary > 60000; it filters based on condition using where keyword
2. \= it check equality .. if true then output .. >= it greater than equal to .. it ex: salary >= 5000 .. it includes 5000 records as well as who is > than. 
3. IT is not give in string literal
4. Both works in same way.. 
5. B

Queries i performed:
```sql
/\* 
WHERE + condition
\*/

SELECT \*
FROM employees;

SELECT \*
FROM employees
WHERE department = 'IT';

SELECT \*
FROM employees
WHERE age = 24;

SELECT name, salary
FROM employees
WHERE department = 'IT';

SELECT \* 
FROM employees
WHERE id = 5;

SELECT \*
FROM employees
WHERE salary > 60000;

SELECT \*
FROM employees
WHERE age = 30;

SELECT name, salary
FROM employees
WHERE age = 30;

SELECT \*
FROM employees
WHERE age = 24;

SELECT \*
FROM employees
WHERE department = 'IT';

SELECT \*
FROM employees
WHERE salary > 60000;

SELECT \*
FROM employees
WHERE salary >= 60000;

SELECT \* 
FROM employees
WHERE age < 27;

SELECT \*
FROM employees
WHERE age <= 27;

SELECT \*
FROM employees
WHERE department != 'IT';

SELECT \*
FROM employees
WHERE department <> 'IT';

SELECT \*
FROM employees
WHERE department = 'IT'
AND salary > 60000;

SELECT \*
FROM employees
WHERE age >= 25
AND salary >= 60000;

SELECT \*
FROM employees
WHERE department = 'IT'
OR department = 'HR';

SELECT \*
FROM employees
WHERE (department = 'IT' OR department = 'HR')
AND salary > 60000;

SELECT \*
FROM employees
WHERE salary BETWEEN 50000 AND 70000;

SELECT \*
FROM employees
WHERE department IN ('IT', 'HR', 'Finance');

SELECT \*
FROM employees
WHERE department NOT IN ('IT', 'HR');

SELECT \*
FROM employees
WHERE name = 'Rahul';

SELECT \*
FROM employees
WHERE name = 'Vikas';

SELECT \* 
FROM employees
WHERE department = 'Finance';

SELECT \*
FROM employees
WHERE name LIKE 'A%';

SELECT \*
FROM employees
WHERE name LIKE '%a';

SELECT \*
FROM employees
WHERE name LIKE '%a%';

SELECT \* 
FROM employees
WHERE name LIKE '%ik%';

SELECT \*
FROM employees
WHERE name LIKE '\_mit';

SELECT \*
FROM employees
WHERE name LIKE 'A\_\_\_';

INSERT INTO employees
(name, age, salary)
VALUES
('Yogesh', 45, 500000);

INSERT INTO employees
(name, age, department)
VALUES
('Om', 23, 'HR');

SELECT \*
FROM employees
WHERE salary IS NULL;

SELECT \* 
FROM employees
WHERE department IS NOT NULL;

SELECT \*
FROM employees
WHERE salary is NOT NULL;

SELECT name, salary
FROM employees
WHERE department = 'IT';

SELECT name, salary
FROM employees
WHERE id = 6;

\-- practice

SELECT \*
FROM employees
WHERE age = 30;

SELECT name, department
FROM employees
WHERE department = 'IT';

SELECT \*
FROM employees
WHERE salary > 60000;

SELECT \*
FROM employees
WHERE department = 'IT'
AND salary > 55000;

SELECT \*
FROM employees
WHERE age BETWEEN 25 AND 30;

SELECT \*
FROM employees
WHERE department = 'HR'
OR department = 'Finance';

SELECT name, age, salary
FROM employees
WHERE department != 'HR'
AND salary >= 55000;

SELECT name, department
FROM employees
WHERE name Like 'A%'
OR name LIKE 'P%';
```

Excellent work. You understood the core idea of `WHERE` correctly, and your practice shows that you actually executed and experimented with the queries rather than just reading them.

## Mini Quiz Evaluation

### Q1 — Correct ✅

Your answer is correct.

You correctly identified:

```sql
SELECT name, salary
FROM employees;
```

→ returns `name` and `salary` for **all rows**.

Whereas:

```sql
SELECT name, salary
FROM employees
WHERE salary > 60000;
```

→ returns those columns only for rows satisfying the condition.

Your mental model is correct:

> **`SELECT` controls columns, `WHERE` filters rows.**

---

### Q2 — Correct ✅

Exactly right.

```sql
salary = 5000
```

checks whether salary equals `5000`.

```sql
salary >= 5000
```

means:

```text
salary = 5000
       OR
salary > 5000
```

So `5000` is included.

One small terminology improvement:

> `=` is the **equality comparison operator**, not an assignment operator in a `WHERE` condition.

---

### Q3 — Correct ✅

You correctly identified the problem.

Wrong:

```sql
WHERE department = IT;
```

`IT` is text, so it needs a string literal:

```sql
WHERE department = 'IT';
```

Remember:

```text
Numbers → 24
Text    → 'IT'
```

---

### Q4 — Correct ✅

Yes, for this particular case they produce the same logical result:

```sql
WHERE department = 'IT'
OR department = 'HR';
```

and:

```sql
WHERE department IN ('IT', 'HR');
```

The important distinction is **readability and scalability**.

If you have many values:

```sql
WHERE department IN ('IT', 'HR', 'Finance', 'Sales', 'Marketing');
```

is much cleaner than writing many `OR`s.

---

### Q5 — Correct ✅

**B** is correct:

```sql
WHERE salary IS NULL;
```

Not:

```sql
WHERE salary = NULL;
```

Excellent.

---

# Query Review

You've covered essentially every concept from Lesson 2.

## 1. Basic `WHERE` — Correct ✅

You successfully tested:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

```sql
SELECT *
FROM employees
WHERE age = 24;
```

```sql
SELECT *
FROM employees
WHERE salary > 60000;
```

```sql
SELECT *
FROM employees
WHERE age = 30;
```

All correct.

---

# 2. Comparison operators — Correct ✅

You tested all the major operators:

```sql
=
>
>=
<
<=
!=
<>
```

For example:

```sql
WHERE salary >= 60000;
```

and:

```sql
WHERE age <= 27;
```

Correct.

You also correctly tested:

```sql
WHERE department != 'IT';
```

and:

```sql
WHERE department <> 'IT';
```

Both are valid in MySQL.

---

# 3. `AND` — Correct ✅

This is correct:

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary > 60000;
```

You're correctly requiring **both conditions** to be true.

You also tested:

```sql
WHERE age >= 25
AND salary >= 60000;
```

Correct.

---

# 4. `OR` — Correct ✅

Correct:

```sql
WHERE department = 'IT'
OR department = 'HR';
```

And your parentheses example is particularly good:

```sql
SELECT *
FROM employees
WHERE (department = 'IT' OR department = 'HR')
AND salary > 60000;
```

This demonstrates that you've understood that parentheses can make complex Boolean logic explicit.

---

# 5. `BETWEEN` — Correct ✅

You correctly used:

```sql
WHERE salary BETWEEN 50000 AND 70000;
```

and later:

```sql
WHERE age BETWEEN 25 AND 30;
```

Remember:

```text
BETWEEN is inclusive
```

So:

```sql
BETWEEN 25 AND 30
```

includes:

```text
25 ✓
26 ✓
27 ✓
28 ✓
29 ✓
30 ✓
```

---

# 6. `IN` / `NOT IN` — Correct ✅

Correct:

```sql
WHERE department IN ('IT', 'HR', 'Finance');
```

and:

```sql
WHERE department NOT IN ('IT', 'HR');
```

Good.

---

# 7. Exact text matching — Correct ✅

You tested:

```sql
WHERE name = 'Rahul';
```

```sql
WHERE name = 'Vikas';
```

```sql
WHERE department = 'Finance';
```

All correct.

---

# 8. `LIKE` — Correct ✅

You experimented with several patterns:

```sql
WHERE name LIKE 'A%';
```

```sql
WHERE name LIKE '%a';
```

```sql
WHERE name LIKE '%a%';
```

```sql
WHERE name LIKE '%ik%';
```

These are all valid patterns.

Your understanding should now be:

```text
'A%'    → starts with A
'%a'    → ends with a
'%a%'   → contains a
'%ik%'  → contains ik
```

---

# 9. `_` wildcard — Correct ✅

You tested:

```sql
WHERE name LIKE '_mit';
```

and:

```sql
WHERE name LIKE 'A___';
```

Conceptually correct.

One small point: because you're writing these queries in a chat where Markdown escaping is involved, you wrote:

```sql
LIKE '\_mit'
```

and:

```sql
LIKE 'A\_\_\_'
```

If you are typing directly into MySQL, **normally use**:

```sql
SELECT *
FROM employees
WHERE name LIKE '_mit';
```

and:

```sql
SELECT *
FROM employees
WHERE name LIKE 'A___';
```

The `_` itself is the wildcard.

---

# 10. Your `NULL` experiment was especially good ✅

You didn't just read about NULL—you actually created NULL values.

You inserted:

```sql
INSERT INTO employees
(name, age, salary)
VALUES
('Yogesh', 45, 500000);
```

Since you didn't provide `department`, assuming the column allows NULL:

```text
Yogesh → department = NULL
```

You also inserted:

```sql
INSERT INTO employees
(name, age, department)
VALUES
('Om', 23, 'HR');
```

Since you didn't provide `salary`:

```text
Om → salary = NULL
```

That's a very good practical test.

Then:

```sql
SELECT *
FROM employees
WHERE salary IS NULL;
```

should find **Om**.

And:

```sql
SELECT *
FROM employees
WHERE salary IS NOT NULL;
```

should exclude Om.

Excellent way to understand NULL.

---

# 11. One thing to notice about your table

Your original table was:

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary DECIMAL(10,2)
);
```

Notice that none of these columns were declared:

```sql
NOT NULL
```

Therefore MySQL allows missing values for them.

That's why this works:

```sql
INSERT INTO employees
(name, age, salary)
VALUES
('Yogesh', 45, 500000);
```

The missing department becomes `NULL`.

We'll formally study `NOT NULL` and other constraints in **Lesson 8**.

---

# 12. Your Practice Answers

All 8 practice queries are correct. ✅

### Practice 1

```sql
SELECT *
FROM employees
WHERE age = 30;
```

✅ Correct.

---

### Practice 2

```sql
SELECT name, department
FROM employees
WHERE department = 'IT';
```

✅ Correct.

---

### Practice 3

```sql
SELECT *
FROM employees
WHERE salary > 60000;
```

✅ Correct.

---

### Practice 4

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary > 55000;
```

✅ Correct.

---

### Practice 5

```sql
SELECT *
FROM employees
WHERE age BETWEEN 25 AND 30;
```

✅ Correct.

---

### Practice 6

You wrote:

```sql
SELECT *
FROM employees
WHERE department = 'HR'
OR department = 'Finance';
```

✅ Correct.

You could also write:

```sql
SELECT *
FROM employees
WHERE department IN ('HR', 'Finance');
```

Both are appropriate here.

---

### Practice 7

```sql
SELECT name, age, salary
FROM employees
WHERE department != 'HR'
AND salary >= 55000;
```

✅ Correct.

---

### Practice 8

```sql
SELECT name, department
FROM employees
WHERE name LIKE 'A%'
OR name LIKE 'P%';
```

✅ Correct.

This is a good example combining:

```text
SELECT
WHERE
LIKE
OR
```

---

# One Important Correction to Keep in Mind

Your understanding is already good, but start thinking about SQL conditions in terms of **three possible logical states**, not just TRUE/FALSE:

```text
TRUE
FALSE
UNKNOWN
```

`NULL` is the reason the third state exists.

For example:

```sql
salary = NULL
```

doesn't become TRUE.

This will become important later when we discuss:

- `NULL`
- `NOT NULL`
- `NOT IN`
- joins
- constraints
- advanced SQL logic

You don't need to master three-valued logic yet, but remember that **NULL behaves differently from ordinary values**.

---

# Lesson 2 Result

**Score: 5/5 quiz + 8/8 practice queries**

### You now know:

```text
WHERE
   ↓
=
!=
<>
>
<
>=
<=
   ↓
AND
OR
   ↓
BETWEEN
IN
NOT IN
   ↓
LIKE
%
_
   ↓
IS NULL
IS NOT NULL
```

And the most important concept:

```text
SELECT → Which columns?
WHERE  → Which rows?
```

### Lesson 1 + Lesson 2 progress

```text
Lesson 1
INSERT + SELECT
       ↓
Lesson 2
WHERE + Filtering
       ↓
Lesson 3
UPDATE + DELETE
```

**Lesson 2 is successfully completed.**

I won't start Lesson 3 until you explicitly say **“Start Lesson 3”**.
