# QnA

quiz:

1. first query set column salary to 70000 for all rows. second query set salary to 70000 only for row id = 6;
2. B
3. this query will remove/delete all row containing name = 'Rahul'
4. first query delete row id = 6 and second query deletes all table data.. or delete whole table including table structure.
5. B is correct because it first retrieve correct row data that is to be updated .. then it updates and it is verified. whether changes is applied or not.

today's queries:

```sql
USE company;

SELECT \* FROM employees;

UPDATE employees
SET salary = 70000
WHERE id = 6;

SELECT \* FROM employees
WHERE id = 6;

UPDATE employees
SET salary = 75000
WHERE id = 6;

SELECT \* FROM employees
WHERE id = 6;

SELECT \* FROM employees
WHERE id = 1;

UPDATE employees
SET salary = 55000
WHERE id = 1;

SELECT \* FROM employees
WHERE id = 1;

UPDATE employees
SET department = 'Finance'
WHERE id = 1;

SELECT \* FROM employees
WHERE id = 1;

UPDATE employees
SET 
&#x9;age = 25,
    salary = 58000,
    department = 'IT'
WHERE id = 1;

SELECT \* FROM employees
WHERE id = 1;

SELECT \*
FROM employees
WHERE department = 'IT';

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET salary = 60000
WHERE department = 'IT';

SET SQL\_SAFE\_UPDATES = 1;

SELECT \*
FROM employees
WHERE department = 'IT';

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET salary = 65000
WHERE department = 'IT'
AND age > 25;

SET SQL\_SAFE\_UPDATES = 1;

SELECT \* 
FROM employees
WHERE department = 'IT';

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET department = 'Technology'
WHERE department IN ('IT');

SET SQL\_SAFE\_UPDATES = 1;

SELECT \* 
FROM employees
WHERE department = 'Technology';

SELECT \* 
FROM employees
WHERE age BETWEEN 30 AND 45;

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET department = 'Senior'
WHERE age BETWEEN 30 AND 45;

SET SQL\_SAFE\_UPDATES = 1;

SELECT \* 
FROM employees
WHERE age BETWEEN 30 AND 45;

SELECT \*
FROM employees
WHERE id = 1;

UPDATE employees
SET salary = salary + 5000
WHERE id = 1;

SELECT \* 
FROM employees
WHERE id = 1;

SELECT \*
FROM employees
WHERE department = 'Technology';

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET salary = salary \* 1.10
WHERE department = 'Technology';

SET SQL\_SAFE\_UPDATES = 1;

SELECT \* 
FROM employees
WHERE department = 'Technology';

SELECT \*
FROM employees
WHERE name = 'Om';

SET SQL\_SAFE\_UPDATES = 0;

UPDATE employees
SET salary = 40000
WHERE name = 'Om';

SET SQL\_SAFE\_UPDATES = 1;

SELECT \* 
FROM employees
WHERE name = 'Om';

DELETE FROM employees
WHERE id = 10;

SELECT \* FROM employees;

SELECT \* 
FROM employees
WHERE name = 'Om';

SELECT \* 
FROM employees
WHERE department = 'HR'
AND age < 25;

```

Very good work. You have not only answered the quiz correctly, but you also experimented with **single-row updates, multi-row updates, arithmetic updates, NULL values, `SQL_SAFE_UPDATES`, and DELETE**. That's exactly the kind of practice I want.

## Mini Quiz Evaluation

### Q1 — Correct ✅

You said:

> First query sets salary to 70000 for all rows. Second sets salary to 70000 only for row id = 6.

Exactly.

```sql
UPDATE employees
SET salary = 70000;
```

→ potentially affects **every row**.

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

→ affects only the row matching `id = 6`.

---

### Q2 — Correct ✅

**B** is correct.

```sql
DELETE FROM employees;
```

means:

> Delete all rows, but keep the `employees` table itself.

The table structure remains.

---

### Q3 — Mostly correct ⚠️

You said:

> this query will remove/delete all row containing name = 'Rahul'

That's correct **if multiple rows have `name = 'Rahul'`**.

The important point is:

```sql
DELETE FROM employees
WHERE name = 'Rahul';
```

doesn't mean "delete one Rahul."

It means:

> Delete **every row satisfying `name = 'Rahul'`**.

For deleting exactly one known employee, a primary key is safer:

```sql
DELETE FROM employees
WHERE id = 1;
```

assuming `id = 1` is Rahul.

---

### Q4 — Partially correct ⚠️

You correctly understood the major difference, but there's an important correction.

```sql
DELETE FROM employees
WHERE id = 6;
```

→ deletes one matching row.

```sql
DROP TABLE employees;
```

→ deletes the **entire table itself**, including its structure and data.

So `DROP TABLE` isn't merely:

> "delete all table data"

It's more accurately:

> **Remove the table/database object itself.**

After `DELETE`:

```text
employees table       ✓
columns               ✓
table structure       ✓
rows                  ✗
```

After `DROP TABLE`:

```text
employees table       ✗
columns               ✗
table structure       ✗
rows                  ✗
```

---

### Q5 — Correct ✅

Excellent explanation.

The workflow:

```sql
SELECT → UPDATE → SELECT
```

lets you:

1. Identify the intended row.
2. Perform the modification.
3. Verify the result.

This is a very useful database-development habit.

---

# Your SQL Practice Review

## 1. Single-row UPDATE — Correct ✅

```sql
UPDATE employees
SET salary = 70000
WHERE id = 6;
```

Then you verified it:

```sql
SELECT *
FROM employees
WHERE id = 6;
```

Excellent.

You then changed it again to:

```sql
UPDATE employees
SET salary = 75000
WHERE id = 6;
```

That's also correct.

---

# 2. Updating Rahul — Correct ✅

You first checked:

```sql
SELECT *
FROM employees
WHERE id = 1;
```

Then:

```sql
UPDATE employees
SET salary = 55000
WHERE id = 1;
```

Then verified.

Excellent workflow.

---

# 3. Updating text — Correct ✅

```sql
UPDATE employees
SET department = 'Finance'
WHERE id = 1;
```

Correct.

You then changed multiple values:

```sql
UPDATE employees
SET 
    age = 25,
    salary = 58000,
    department = 'IT'
WHERE id = 1;
```

Also completely correct.

This demonstrates that you understand:

```text
SET
 ├── column = value
 ├── column = value
 └── column = value
```

with commas between assignments.

---

# 4. Updating multiple rows — Correct ✅

You first previewed:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Then:

```sql
UPDATE employees
SET salary = 60000
WHERE department = 'IT';
```

Correct.

You used:

```sql
SET SQL_SAFE_UPDATES = 0;
```

because MySQL Workbench's safe-update mode can prevent updates/deletes when the condition doesn't use a key in the way Workbench expects.

Then you restored:

```sql
SET SQL_SAFE_UPDATES = 1;
```

That's fine for your learning environment.

### One important distinction

`SQL_SAFE_UPDATES` is a **client/session safety mechanism**, not something you should think of as a replacement for writing a precise `WHERE` clause.

Even with:

```sql
SET SQL_SAFE_UPDATES = 1;
```

you should still carefully inspect the target rows.

Your real protection is:

```sql
SELECT ...
WHERE ...
```

before:

```sql
UPDATE ...
WHERE ...
```

---

# 5. `AND` update — Correct ✅

You wrote:

```sql
UPDATE employees
SET salary = 65000
WHERE department = 'IT'
AND age > 25;
```

Correct.

This means:

```text
department = IT
        AND
age > 25
```

Both conditions must be satisfied.

---

# 6. `IN` update — Correct ✅

You wrote:

```sql
UPDATE employees
SET department = 'Technology'
WHERE department IN ('IT');
```

Technically correct.

However, because there is only one value:

```sql
IN ('IT')
```

is equivalent to:

```sql
WHERE department = 'IT'
```

`IN` becomes more useful with multiple values:

```sql
WHERE department IN ('IT', 'HR', 'Finance');
```

Good experiment.

---

# 7. `BETWEEN` UPDATE — Correct ✅

You previewed:

```sql
SELECT *
FROM employees
WHERE age BETWEEN 30 AND 45;
```

Then:

```sql
UPDATE employees
SET department = 'Senior'
WHERE age BETWEEN 30 AND 45;
```

Correct.

And you verified afterward.

Again, excellent workflow:

```text
SELECT target
     ↓
UPDATE target
     ↓
SELECT target
```

---

# 8. Arithmetic UPDATE — Correct ✅

This is one of the most important queries you practiced:

```sql
UPDATE employees
SET salary = salary + 5000
WHERE id = 1;
```

This means:

```text
new salary = current salary + 5000
```

It does **not** mean:

```text
new salary = 5000
```

Good.

---

# 9. Percentage update — Correct ✅

You wrote:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department = 'Technology';
```

Correct.

This increases salary by 10%.

For example:

```text
50000 × 1.10 = 55000
60000 × 1.10 = 66000
75000 × 1.10 = 82500
```

This is a very useful pattern in real database operations.

---

# 10. Your NULL experiment — Correct ✅

You searched for Om:

```sql
SELECT *
FROM employees
WHERE name = 'Om';
```

Then:

```sql
UPDATE employees
SET salary = 40000
WHERE name = 'Om';
```

Correct.

Because Om previously had `salary = NULL`, you effectively tested:

```text
NULL → 40000
```

Good.

One production note:

Using:

```sql
WHERE name = 'Om'
```

is okay for this exercise, but in a real application you'd generally use a unique identifier such as:

```sql
WHERE id = 10
```

when you know the employee ID.

---

# 11. DELETE — Correct ✅

You wrote:

```sql
DELETE FROM employees
WHERE id = 10;
```

Correct.

You then checked:

```sql
SELECT * FROM employees;
```

and:

```sql
SELECT *
FROM employees
WHERE name = 'Om';
```

That's good verification.

If Om was `id = 10`, the second SELECT should return:

```text
Empty set
```

---

# One Important Thing You Didn't Actually Execute

Your final query:

```sql
SELECT *
FROM employees
WHERE department = 'HR'
AND age < 25;
```

is a **SELECT preview**, not a DELETE.

That's completely fine, and actually a good habit.

If your intention was eventually to delete those employees, the safe workflow would be:

```sql
SELECT *
FROM employees
WHERE department = 'HR'
AND age < 25;
```

Then, after verifying:

```sql
DELETE FROM employees
WHERE department = 'HR'
AND age < 25;
```

You didn't accidentally delete them—which is good.

---

# Your Current SQL Skill Level

You've now demonstrated:

| Concept | Result |
|---|---|
| Basic UPDATE | ✅ |
| UPDATE one row | ✅ |
| UPDATE multiple rows | ✅ |
| UPDATE multiple columns | ✅ |
| UPDATE using `AND` | ✅ |
| UPDATE using `IN` | ✅ |
| UPDATE using `BETWEEN` | ✅ |
| Arithmetic UPDATE | ✅ |
| Percentage UPDATE | ✅ |
| NULL → value | ✅ |
| DELETE with primary key | ✅ |
| SELECT before modification | ✅ |
| SELECT after modification | ✅ |
| `SQL_SAFE_UPDATES` | ✅ |

That's a strong completion of Lesson 3.

---

# One Concept I Want You to Remember

You now have four fundamental data operations:

```text
                 SQL
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
      INSERT              SELECT
        ↓                   ↓
    ADD DATA             READ DATA
        │                   │
        └─────────┬─────────┘
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
      UPDATE              DELETE
        ↓                   ↓
   CHANGE DATA          REMOVE DATA
```

And `WHERE` determines the target rows for `UPDATE` and `DELETE`.

```text
WHERE
  ↓
Which rows?
  ↓
UPDATE → change them
DELETE → remove them
SELECT → show them
```

That is the foundation of CRUD:

```text
C → Create → INSERT
R → Read   → SELECT
U → Update → UPDATE
D → Delete → DELETE
```

You have now learned the four CRUD operations at the SQL level.

## Lesson 3: Completed ✅

You can move to **Lesson 4 — `ORDER BY` + `LIMIT`** whenever you're ready by saying:

**`Start Lesson 4`**.
