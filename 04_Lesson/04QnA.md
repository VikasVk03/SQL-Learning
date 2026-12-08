# QnA

min Quiz:

1. first query, result is sorted by salary in ascending order and second query result is sorted in descending order
2. display employees data having first 2 highest salary
3. B
4. No, given query only sorts row there is no modification
5. it gives 4 rows result by starting from 9 and skipping first 8.

todays query:
```sql
USE company;

SELECT \*
FROM employees
ORDER BY salary DESC;

SELECT \*
FROM employees
ORDER BY salary ASC;

SELECT \*
FROM employees
ORDER BY id DESC;

SELECT \*
FROM employees
ORDER BY id ASC;

SELECT name, age 
FROM employees
ORDER BY salary DESC;

SELECT \*
FROM employees
ORDER BY salary DESC;

SELECT \* 
FROM employees
ORDER BY name ASC;

SELECT \* 
FROM employees
ORDER BY name DESC;

SELECT name, age
FROM employees
ORDER BY age DESC;

SELECT name, age
FROM employees
ORDER BY age ASC;

SELECT \*
FROM employees
LIMIT 3;

SELECT \*
FROM employees
ORDER BY age DESC
LIMIT 5;

SELECT \*
FROM employees
ORDER BY salary DESC
LIMIT 3;

SELECT \* 
FROM employees
LIMIT 3;



USE company;

SELECT name, department, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;

SELECT \*
FROM employees
ORDER BY salary DESC, name ASC;

SELECT \*
FROM employees
ORDER BY salary DESC, age ASC;



SELECT \*
FROM employees
ORDER BY salary DESC
LIMIT 3, 3;

SELECT \*
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 3;

SELECT id, name, age, department, salary
FROM employees
ORDER BY id ASC
LIMIT 20 OFFSET 0;

\-- QUIZE

SELECT \*
FROM employees
ORDER BY age ASC;

SELECT name, age
FROM employees
ORDER BY age DESC;

SELECT \*
FROM employees
ORDER BY salary ASC
LIMIT 3;

SELECT name, department, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;

SELECT \* 
FROM employees
ORDER BY department ASC, salary DESC;

SELECT \*
FROM employees
ORDER BY salary DESC, age ASC;

SELECT \*
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 3;

SELECT \*
FROM employees
ORDER BY id ASC
LIMIT 2 OFFSET 2;

```
Excellent work. You have **completed Lesson 4 practice + quiz**. Your SQL syntax is generally correct, and you're clearly understanding how `ORDER BY`, `LIMIT`, and `OFFSET` work.

There are just a couple of important corrections.

# 1. Mini Quiz Evaluation

### Q1 — ✅ Correct

You said:

> first query is ascending, second is descending.

Correct.

```sql
ORDER BY salary ASC
```

→ lowest → highest

```sql
ORDER BY salary DESC
```

→ highest → lowest

---

### Q2 — ✅ Correct

You said:

> display employees data having first 2 highest salary

Correct.

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 2;
```

This means:

```text
sort highest → lowest
        ↓
take first 2
```

---

### Q3 — ✅ Correct

You selected **B**.

Correct:

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

---

### Q4 — ✅ Correct

You said:

> No, given query only sorts row there is no modification

Correct.

`ORDER BY` only affects the **result set**.

It does not modify the stored employee records.

---

### Q5 — ⚠️ Almost correct — important correction

You said:

> it gives 4 rows result by starting from 9 and skipping first 8.

The interpretation of `OFFSET 8` is correct:

```sql
LIMIT 4 OFFSET 8
```

means:

```text
Skip first 8 rows
Then return up to 4 rows
```

But your wording **"it gives 4 rows"** isn't necessarily true.

Your current table has only **9 rows**.

So:

```sql
LIMIT 4 OFFSET 8
```

means:

```text
Rows:
1  ← skip
2  ← skip
3  ← skip
4  ← skip
5  ← skip
6  ← skip
7  ← skip
8  ← skip
9  ← return
```

There is only **1 row remaining**.

Therefore your current table would return **only 1 row**, not 4.

### Very important rule

`LIMIT 4 OFFSET 8` means:

> **Return UP TO 4 rows after skipping 8.**

Not:

> Always return 4 rows.

So your understanding is **mostly correct**, but remember **"up to"**.

---

# 2. Your Practice/Quiz Queries

You wrote:

```sql
SELECT *
FROM employees
ORDER BY age ASC;
```

### ❌ Q1 needs correction

The question was:

> Display all employees from the lowest salary to highest salary.

You sorted by `age`, not salary.

Correct:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

---

### Q2 — ✅ Correct

```sql
SELECT name, age
FROM employees
ORDER BY age DESC;
```

Correct.

Oldest → youngest.

---

### Q3 — ✅ Correct

```sql
SELECT *
FROM employees
ORDER BY salary ASC
LIMIT 3;
```

Correct.

This gives the **3 lowest-paid employees**.

With your current data:

| name | salary |
|---|---:|
| Priya | 60000 |
| Amit | 66000 |
| Pooja | 66000 |

---

### Q4 — ✅ Correct

```sql
SELECT name, department, salary
FROM employees
WHERE department = 'Technology'
ORDER BY salary DESC
LIMIT 3;
```

Perfect combination of:

```text
WHERE
 ↓
ORDER BY
 ↓
LIMIT
```

---

### Q5 — ✅ Correct

```sql
SELECT *
FROM employees
ORDER BY department ASC, salary DESC;
```

Exactly right.

Meaning:

```text
1. department A → Z
2. inside each department → salary high → low
```

---

### Q6 — ✅ Correct

```sql
SELECT *
FROM employees
ORDER BY salary DESC, age ASC;
```

Correct.

Meaning:

```text
salary → highest first
          ↓
if same salary
          ↓
age → youngest first
```

This is a good example of **secondary sorting / tie-breaking**.

---

### Q7 — ✅ Correct

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 3;
```

Correct.

Meaning:

```text
Sort salary high → low
        ↓
skip first 3
        ↓
return next 3
```

---

### Q8 — ✅ Correct

```sql
SELECT *
FROM employees
ORDER BY id ASC
LIMIT 2 OFFSET 2;
```

Correct.

For page size `2`:

```text
Page 1 → OFFSET 0 → rows 1,2
Page 2 → OFFSET 2 → rows 3,4
Page 3 → OFFSET 4 → rows 5,6
```

Your query gets **page 2**.

---

# 3. Review of Your Other Queries

You also practiced several useful variations.

### Excellent

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

Highest salary first.

---

```sql
SELECT *
FROM employees
ORDER BY id DESC;
```

Newest/highest ID first.

---

```sql
SELECT *
FROM employees
ORDER BY name ASC;
```

Alphabetical order.

---

```sql
SELECT name, age
FROM employees
ORDER BY age DESC;
```

Oldest employees first.

---

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

Top 3 salaries.

---

```sql
SELECT *
FROM employees
ORDER BY salary DESC, name ASC;
```

Salary descending, then alphabetical name for equal salaries.

---

```sql
SELECT *
FROM employees
ORDER BY salary DESC, age ASC;
```

Salary descending, then youngest first for equal salaries.

---

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3, 3;
```

Correct MySQL syntax.

Equivalent to:

```sql
LIMIT 3 OFFSET 3;
```

---

# 4. One Important Observation

You wrote:

```sql
SELECT name, age 
FROM employees
ORDER BY salary DESC;
```

This is **completely valid**.

The database sorts using `salary`, even though `salary` isn't displayed.

For example:

```sql
SELECT name, age
FROM employees
ORDER BY salary DESC;
```

could produce:

| name | age |
|---|---:|
| Yogesh | 45 |
| Neha | 30 |
| Rahul | 25 |
| Vikas | 26 |
| Arjun | 27 |
| Karan | 29 |
| Amit | 24 |
| Pooja | 30 |
| Priya | 28 |

The sorting column doesn't have to appear in `SELECT`.

---

# 5. One Production-Level Point From Today's Lesson

You used:

```sql
SELECT *
FROM employees
LIMIT 3;
```

This is syntactically correct.

But don't interpret it as:

> "Give me the first 3 employees."

Without `ORDER BY`, SQL does not give you a reliable business-defined ordering.

If you mean:

### First 3 by ID

```sql
SELECT *
FROM employees
ORDER BY id ASC
LIMIT 3;
```

### Latest 3 by ID

```sql
SELECT *
FROM employees
ORDER BY id DESC
LIMIT 3;
```

### Highest-paid 3

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

The combination:

```text
ORDER BY + LIMIT
```

is much more meaningful for application logic.

---

# 6. Your Lesson 4 Score

| Area | Result |
|---|---|
| `ORDER BY` | ✅ Strong |
| `ASC/DESC` | ✅ Strong |
| Multiple-column sorting | ✅ Strong |
| `LIMIT` | ✅ Strong |
| `OFFSET` | ✅ Good |
| `WHERE + ORDER BY + LIMIT` | ✅ Strong |
| Pagination concept | ✅ Good |
| Quiz | **4.5/5** |
| Practice | **7/8 fully correct** |

The only real practice mistake was **Q1 using `age` instead of `salary`**, and the mini-quiz Q5 needed the **"up to 4 rows"** clarification.

You are ready for **Lesson 5 — `COUNT`, `SUM`, `AVG` + `GROUP BY`** whenever you explicitly say:

**`Start Lesson 5`**
