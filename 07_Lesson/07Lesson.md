# **Lesson 7: Subqueries + CASE**

Lessons 1–6 completed

Current lesson: 7

In the previous lessons, you learned how to retrieve, filter, modify, sort, aggregate and combine data from tables.

Now we'll learn two powerful SQL concepts:

1. **Subqueries** — queries inside other queries.
2. **CASE** — conditional logic inside SQL queries.

These concepts are especially useful when building backend APIs, reports, dashboards, analytics and business rules.

We'll use your existing `company` database and your actual `employee` table. We won't create or modify any tables for this lesson.

# **Part 1 — SUBQUERIES**

## **1. What is a subquery?**

### **Simple definition**

A subquery is a SQL query written inside another SQL query.

Think of it as asking the database a question, using the answer to solve another question.

For example, suppose you want to find employees earning more than the company's average salary.

You need two things:

1. Calculate the average salary.
2. Find employees whose salary is greater than that average.

You could execute two separate queries:

```sql
SELECT AVG(salary)
FROM employee;
```

Expected Output:

| AVG(salary) |
| ----------- |
| 110300.00   |

Then manually use that result:

```sql
SELECT *
FROM employee
WHERE salary > 110300;
```

Expected Output:

| id  | name   | salary |
| --- | ------ | ------ |
| 9   | Yogesh | 500000 |

But there's a problem: if the average salary changes tomorrow, you must calculate it again and update the second query.

A subquery solves this problem.

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Now MySQL calculates the average and uses the result automatically.

### **Technical definition**

A subquery is a nested SQL statement embedded within another SQL statement. It produces a result that the outer query uses as an input for filtering, comparison, expression evaluation, or as a temporary result set.

The query inside is called the **inner query** or **subquery**.

The query surrounding it is called the **outer query** or **main query**.

```
OUTER QUERY
    |
    |-- Uses result of inner query
    |
    └── INNER QUERY (SUBQUERY)
             |
             └── Produces a result
```

## **2. What happens when a subquery executes?**

Consider:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Understand the logical process:

**Step 1 — Inner query**

```sql
SELECT AVG(salary)
FROM employee;
```

Calculates the average of all non-NULL salary values.

Subquery result

# **110,300**

**Step 2 — Outer query**

```sql
SELECT *
FROM employee
WHERE salary > 110300;
```

Uses the calculated value to filter employees.

**Step 3 — Final result**

| name   | salary |
| ------ | ------ |
| Yogesh | 500000 |

This is a conceptual explanation of the logic. MySQL's optimizer may transform or optimize the actual execution plan rather than literally executing every subquery first.

**Important:** The main purpose of a subquery is to make one query depend on the result of another query.

## **3. Why are subqueries used?**

Suppose your application needs to answer these questions:

| Business requirement                                             | How a subquery helps                                        |
| ---------------------------------------------------------------- | ----------------------------------------------------------- |
| Find employees earning above average salary                      | Compare salary against a calculated average                 |
| Find the highest-paid employee                                   | Compare salary against the maximum salary                   |
| Find employees working in departments with more than 2 employees | Use department aggregation                                  |
| Find employees who have a profile                                | Check whether matching records exist                        |
| Find employees who earn more than their department average       | Calculate a separate average for each employee's department |

Without subqueries, you may need multiple queries, application-side calculations, or more complicated SQL.

Subqueries let the database perform these operations together.

## **4. When should you use subqueries?**

**Use them when:**

- You need to compare a value against an aggregate result.
- You need to filter records based on another query.
- You need to check whether related records exist.
- You need to calculate an intermediate result.
- You need to build a query whose result depends on another query.

**Don't automatically use them when:**

- A simple `JOIN` is clearer.
- The same calculation can be expressed more simply.
- A correlated subquery causes unnecessary repeated work on a large dataset.
- A CTE or another approach makes a complex query easier to maintain.

Subqueries are not inherently slow. Performance depends on the query, indexes, optimizer and data size.

# **5. Basic subquery syntax**

The general structure:

```sql
SELECT columns
FROM table_name
WHERE column_name operator (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

Let's break it down.

| Part           | Meaning                                           |
| -------------- | ------------------------------------------------- |
| Outer `SELECT` | Retrieves the final result                        |
| Outer `FROM`   | Specifies the main table                          |
| Outer `WHERE`  | Filters main-table records                        |
| `operator`     | Compares the outer value with the subquery result |
| Inner `SELECT` | Calculates or retrieves an intermediate result    |
| Inner `FROM`   | Specifies where the subquery gets its data        |
| Inner `WHERE`  | Optionally filters data inside the subquery       |

The parentheses `()` identify the nested query.

A subquery must return a result compatible with the operation in which it is used. For example, a scalar comparison expects one value, while `IN` can accept a list of values.

# **6. Scalar subquery — returns one value**

### **Definition**

A scalar subquery returns exactly one row containing exactly one column — one value.

Examples:

- Average salary
- Maximum salary
- Minimum salary
- Employee count
- Total salary

Let's practise.

### **Example 1: Find employees earning more than average salary**

```sql
SELECT
    id,
    name,
    salary
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Expected Output:

| id  | name   | salary |
| --- | ------ | ------ |
| 9   | Yogesh | 500000 |

### **Query breakdown**

Inner query:

```sql
SELECT AVG(salary)
FROM employee;
```

- `SELECT`: retrieve a result.
- `AVG(salary)`: calculate the average of non-NULL salary values.
- `FROM employee`: calculate using the employee table.

Outer query:

```sql
SELECT id, name, salary
FROM employee
WHERE salary > (...);
```

- `SELECT id, name, salary`: return these three columns.
- `FROM employee`: read employee records.
- `WHERE salary >`: keep employees earning more than the subquery result.

### **Example 2: Find employees earning the maximum salary**

```sql
SELECT
    id,
    name,
    salary
FROM employee
WHERE salary = (
    SELECT MAX(salary)
    FROM employee
);
```

Expected Output:

| id  | name   | salary |
| --- | ------ | ------ |
| 9   | Yogesh | 500000 |

Why use `=` instead of `>`?

Because we want the employee whose salary is exactly equal to the maximum salary.

This query also handles ties: if multiple employees share the maximum salary, it returns all of them.

### **Example 3: Find employees earning the minimum non-NULL salary**

```sql
SELECT
    id,
    name,
    salary
FROM employee
WHERE salary = (
    SELECT MIN(salary)
    FROM employee
);
```

Expected Output:

| id  | name | salary |
| --- | ---- | ------ |
| 10  | Smit | 50000  |

Remember: aggregate functions such as `MIN`, `MAX`, `AVG` and `SUM` generally ignore NULL inputs. `COUNT(*)` counts rows, while `COUNT(column)` ignores NULL values.

### **Example 4: Find employees earning more than Yogesh**

We can use a subquery to retrieve Yogesh's salary.

```sql
SELECT
    id,
    name,
    salary
FROM employee
WHERE salary > (
    SELECT salary
    FROM employee
    WHERE name = 'Yogesh'
);
```

Expected Output:

Empty result — no employee earns more than Yogesh.

The inner query returns `500000`. The outer query searches for salaries greater than that value.

**Important:** This example assumes the inner query returns one row. If multiple employees are named Yogesh, the scalar subquery can fail.

# **7. Multi-row subquery — returns multiple values**

A subquery does not always return one value.

Sometimes it returns a list of values.

For example, imagine we want employees who belong to departments with at least three employees.

First, find the departments that have at least three employees:

```sql
SELECT department
FROM employee
GROUP BY department
HAVING COUNT(*) >= 3;
```

Expected Output:

| department |
| ---------- |
| Technology |
| Senior     |

Now we want all employees belonging to those departments.

We could manually write:

```sql
SELECT *
FROM employee
WHERE department IN ('Technology', 'Senior');
```

But instead, we can put the first query inside the second query.

```sql
SELECT
    id,
    name,
    department,
    salary
FROM employee
WHERE department IN (
    SELECT department
    FROM employee
    GROUP BY department
    HAVING COUNT(*) >= 3
);
```

Expected Output:

| id  | name    | department | salary |
| --- | ------- | ---------- | ------ |
| 1   | Rahul   | Technology | 71500  |
| 3   | Amit    | Technology | 66000  |
| 4   | Neha    | Senior     | 75000  |
| 5   | Vikas   | Technology | 71500  |
| 6   | Arjun   | Technology | 71500  |
| 7   | Karan   | Technology | 71500  |
| 8   | Pooja   | Senior     | 66000  |
| 9   | Yogesh  | Senior     | 500000 |
| 11  | Pranjal | Senior     | NULL   |

Notice that the inner query returns two values:

```txt
Technology
Senior
```

The outer query checks whether each employee's department belongs to that list.

## **8. Important operators used with subqueries**

You already know comparison operators and `IN` from Lesson 2. Now we'll connect them to subqueries.

### **A.&#x20;**`IN`

Checks whether a value exists in a list returned by a subquery.

```sql
SELECT name, department
FROM employee
WHERE department IN (
    SELECT department
    FROM employee
    GROUP BY department
    HAVING COUNT(*) >= 3
);
```

Meaning:

> Return employees whose department is in the result of the inner query.

### **B.&#x20;**`NOT IN`

Checks whether a value does not exist in the returned list.

```sql
SELECT
    id,
    name,
    department
FROM employee
WHERE department NOT IN (
    SELECT department
    FROM employee
    WHERE department = 'Technology'
);
```

Expected Output:

| id  | name    | department |
| --- | ------- | ---------- |
| 2   | Priya   | HR         |
| 4   | Neha    | Senior     |
| 8   | Pooja   | Senior     |
| 9   | Yogesh  | Senior     |
| 10  | Smit    | HR         |
| 11  | Pranjal | Senior     |

This particular example is simple: the inner query returns Technology, and the outer query excludes that department.

**Important NULL warning:** `NOT IN` can produce unexpected results if the subquery returns NULL. A comparison against a list containing NULL may evaluate to UNKNOWN rather than TRUE. For anti-matching queries, `NOT EXISTS` is often safer.

### **C.&#x20;**`EXISTS`

`EXISTS` checks whether a subquery returns at least one row.

It does not need to return a meaningful column value. It checks whether matching rows exist.

Suppose you want employees who have a profile in `employee_profiles`.

```sql
SELECT
    e.id,
    e.name
FROM employee AS e
WHERE EXISTS (
    SELECT 1
    FROM employee_profiles AS p
    WHERE p.employee_id = e.id
);
```

Expected Output:

| id  | name  |
| --- | ----- |
| 1   | Rahul |
| 2   | Priya |
| 3   | Amit  |
| 4   | Neha  |
| 5   | Vikas |
| 6   | Arjun |
| 7   | Karan |
| 8   | Pooja |

Why `SELECT 1`?

Because `EXISTS` only cares whether at least one row exists. It doesn't need the actual email or city.

You could also write `SELECT *`, but `SELECT 1` communicates the intention clearly.

### **D.&#x20;**`NOT EXISTS`

Find employees who do not have a profile.

```sql
SELECT
    e.id,
    e.name
FROM employee AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM employee_profiles AS p
    WHERE p.employee_id = e.id
);
```

Expected Output:

| id  | name    |
| --- | ------- |
| 9   | Yogesh  |
| 10  | Smit    |
| 11  | Pranjal |

Compare this with your Lesson 6 solution:

```txt
LEFT JOIN
+
WHERE p.employee_id IS NULL
```

Both can solve this problem.

| Approach                | Purpose                                       |
| ----------------------- | --------------------------------------------- |
| `LEFT JOIN ... IS NULL` | Find unmatched rows                           |
| `NOT EXISTS`            | Find rows for which no matching record exists |

Both are useful. Don't assume one is always faster; check the execution plan when performance matters.

## **9. Correlated subquery**

So far, the subqueries we've used can be understood independently of each outer employee row.

Now let's learn a more advanced and important type.

### **Definition**

A correlated subquery is a subquery that refers to a column from the outer query.

Unlike a simple independent subquery, its result depends on the current row being considered by the outer query.

### **Example: Employees earning more than their department's average salary**

This is a realistic business requirement.

Suppose you want to identify employees whose salary is greater than the average salary of their own department.

We cannot simply calculate one company-wide average.

We need a separate average for each department.

```sql
SELECT
    e.id,
    e.name,
    e.department,
    e.salary
FROM employee AS e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employee AS e2
    WHERE e2.department = e.department
);
```

Expected Output:

| id  | name   | department | salary |
| --- | ------ | ---------- | ------ |
| 2   | Priya  | HR         | 60000  |
| 4   | Neha   | Senior     | 75000  |
| 5   | Vikas  | Technology | 71500  |
| 6   | Arjun  | Technology | 71500  |
| 7   | Karan  | Technology | 71500  |
| 9   | Yogesh | Senior     | 500000 |

Let's understand why.

### **Step 1: Outer query considers an employee**

Suppose the current employee is Rahul.

```txt
Rahul
Department = Technology
Salary = 71500
```

### **Step 2: Inner query uses Rahul's department**

```sql
SELECT AVG(e2.salary)
FROM employee AS e2
WHERE e2.department = 'Technology';
```

Technology salaries:

| Employee | Salary |
| -------- | ------ |
| Rahul    | 71500  |
| Amit     | 66000  |
| Vikas    | 71500  |
| Arjun    | 71500  |
| Karan    | 71500  |

Average:

$\frac{71500+66000+71500+71500+71500}{5}=70400$

Rahul's salary is 71500.

Comparison:

```txt
71500 > 70400
TRUE
```

Rahul is returned.

### **Step 3: The same logic applies to other employees**

The inner query uses the department of each current outer employee.

| Department | Average salary |
| ---------- | -------------- |
| Technology | 70400          |
| HR         | 55000          |
| Senior     | 213666.67      |

Employees with salary above their department's average are returned.

Notice that `Pranjal` has NULL salary, so it does not satisfy the comparison.

### **The important correlated condition**

```sql
WHERE e2.department = e.department
```

- `e2.department`: department from the inner query.
- `e.department`: department from the outer query.

The inner query depends on the outer query's current employee.

**How to recognize a correlated subquery:** Look for a reference inside the subquery to an alias defined in the outer query.

### **Does a correlated subquery always execute once per row?**

Not necessarily.

Conceptually, it is evaluated in relation to each outer row, but MySQL's optimizer can sometimes transform or optimize it. Don't assume the physical execution plan from the SQL's visual structure alone.

# **10. Subqueries in different SQL clauses**

A subquery doesn't have to appear only in `WHERE`.

It can also appear in `SELECT`, `FROM`, and other suitable locations.

Let's understand the important placements.

## **A. Subquery inside WHERE**

We've already used this extensively.

Example: Employees earning more than average salary.

```sql
SELECT name, salary
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Purpose: filter employees using an intermediate calculated value.

## **B. Subquery inside SELECT**

A subquery can produce an additional calculated column.

Example: Display each employee's salary along with the company-wide average salary.

```sql
SELECT
    name,
    salary,
    (
        SELECT AVG(salary)
        FROM employee
    ) AS company_average_salary
FROM employee;
```

Expected Output (first few rows):

| name  | salary | company_average_salary |
| ----- | ------ | ---------------------- |
| Rahul | 71500  | 110300                 |
| Priya | 60000  | 110300                 |
| Amit  | 66000  | 110300                 |
| Neha  | 75000  | 110300                 |
| Vikas | 71500  | 110300                 |

The same company average appears in every row.

Why?

Because the subquery calculates one company-wide value, independently of the current employee.

This is a scalar subquery in the `SELECT` list.

## **C. Subquery inside FROM — derived table**

This is important.

A subquery inside the `FROM` clause creates a temporary result set for the outer query.

This is called a **derived table** in MySQL.

### **Example: Calculate department-wise average salary, then filter departments**

```sql
SELECT
    department,
    average_salary
FROM (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employee
    GROUP BY department
) AS department_summary
WHERE average_salary > 70000;
```

Expected Output:

| department | average_salary |
| ---------- | -------------- |
| Senior     | 213666.67      |
| Technology | 70400.00       |

Let's break it down.

Inner query:

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employee
GROUP BY department;
```

Expected intermediate result:

| department | average_salary |
| ---------- | -------------- |
| HR         | 55000          |
| Senior     | 213666.67      |
| Technology | 70400          |

This result behaves like a temporary table.

The outer query:

```sql
SELECT department, average_salary
FROM (...)
WHERE average_salary > 70000;
```

filters the intermediate result.

### **Why is the alias necessary?**

```sql
) AS department_summary
```

In MySQL, a derived table must have a table alias.

Here:

```txt
department_summary
```

is the temporary result's name.

It is not a permanent table. It does not get saved in your database.

# **11. Scalar vs multi-row vs correlated subqueries**

Let's compare them.

| Type                | Result/behaviour           | Example                              |
| ------------------- | -------------------------- | ------------------------------------ |
| Scalar subquery     | One value                  | `SELECT AVG(salary)`                 |
| Multi-row subquery  | Multiple values            | `SELECT department ...`              |
| Correlated subquery | Depends on outer query row | Department average for each employee |
| Derived table       | Result set used in `FROM`  | Department summary                   |

Remember that these categories describe different characteristics. For example, a correlated subquery can itself return a scalar value.

## **12.&#x20;**`ANY`**&#x20;and&#x20;**`ALL`

These operators allow comparison with multiple values returned by a subquery.

They are useful to know, particularly for interviews.

### **A. ANY**

`ANY` means the comparison must be true for at least one value returned by the subquery.

Example:

```sql
SELECT
    name,
    salary
FROM employee
WHERE salary > ANY (
    SELECT salary
    FROM employee
    WHERE department = 'HR'
);
```

HR salaries:

```txt
60000
50000
```

The condition means:

> Salary must be greater than at least one of the HR salaries.

So a salary greater than 50000 satisfies this condition.

### **B. ALL**

`ALL` means the comparison must be true for every value returned by the subquery.

```sql
SELECT
    name,
    salary
FROM employee
WHERE salary > ALL (
    SELECT salary
    FROM employee
    WHERE department = 'HR'
);
```

Now the salary must be greater than both HR salaries:

```txt
60000
50000
```

So it must be greater than 60000.

**Difference:**

| Operator | Meaning of `salary > ...`                |
| -------- | ---------------------------------------- |
| `> ANY`  | Greater than at least one returned value |
| `> ALL`  | Greater than every returned value        |

Be aware that NULL values in the subquery result can affect comparisons. Learn to check whether your data can contain NULL before relying on `ANY` or `ALL`.

# **13. Common subquery errors**

These are important. Understand why the errors occur rather than just memorizing their corrections.

## **Error 1: Subquery returns more than one row**

Incorrect:

```sql
SELECT *
FROM employee
WHERE salary = (
    SELECT salary
    FROM employee
    WHERE department = 'Technology'
);
```

Why can it fail?

The inner query returns multiple salaries:

```txt
71500
66000
71500
71500
71500
```

But `=` expects one scalar value.

MySQL can report:

```txt
Error Code: 1242.
Subquery returns more than 1 row
```

Correct:

```sql
SELECT *
FROM employee
WHERE salary IN (
    SELECT salary
    FROM employee
    WHERE department = 'Technology'
);
```

Why?

`IN` supports multiple values.

## **Error 2: Subquery returns more than one column**

Incorrect:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT salary, age
    FROM employee
    WHERE id = 1
);
```

The comparison expects one value, but the inner query returns two columns.

Correct:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT salary
    FROM employee
    WHERE id = 1
);
```

## **Error 3: Missing parentheses**

Incorrect:

```sql
SELECT *
FROM employee
WHERE salary > SELECT AVG(salary) FROM employee;
```

Correct:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

A subquery in this expression needs parentheses.

## **Error 4: Confusing an alias**

Incorrect:

```sql
SELECT *
FROM (
    SELECT department, AVG(salary) AS average_salary
    FROM employee
    GROUP BY department
)
WHERE average_salary > 70000;
```

The derived table needs an alias in MySQL.

Correct:

```sql
SELECT *
FROM (
    SELECT department, AVG(salary) AS average_salary
    FROM employee
    GROUP BY department
) AS dept_summary
WHERE average_salary > 70000;
```

## **Error 5:&#x20;**`NOT IN`**&#x20;with NULL**

Suppose a subquery returns:

```txt
Technology
HR
NULL
```

Then:

```sql
WHERE department NOT IN (
    SELECT department
    FROM some_result
)
```

may not return the results you expect because comparisons involving NULL are UNKNOWN.

Use `NOT EXISTS` when you want to test the absence of a matching record, or explicitly exclude NULLs from the subquery where appropriate.

# **Part 2 — CASE**

Now let's learn the second major topic.

## **14. What is CASE?**

### **Simple definition**

`CASE` allows you to apply conditional logic inside a SQL query.

It works similarly to:

```txt
if
else if
else
```

in programming languages such as C++, JavaScript and Python.

For example, suppose your company wants to categorize employees based on salary:

| Salary         | Category      |
| -------------- | ------------- |
| 100000 or more | High          |
| 70000–99999.99 | Above Average |
| 50000–69999.99 | Moderate      |
| Below 50000    | Low           |

Instead of manually checking every employee, you can use CASE.

### **Technical definition**

`CASE` is a conditional expression in SQL that evaluates conditions in sequence and returns a value corresponding to the first matching condition. If no condition matches, it returns the `ELSE` value, or NULL if no `ELSE` is specified.

**Important:** In MySQL, CASE is an expression that returns a value. It is not the same as a procedural `IF` statement used in stored programs.

# **15. Why is CASE used?**

It helps you:

- Categorize data.
- Generate calculated columns.
- Apply business rules in queries.
- Create readable reports.
- Perform conditional aggregation.
- Control custom sorting.
- Transform values without changing the original stored data.

Real-world examples:

| Application         | CASE usage                       |
| ------------------- | -------------------------------- |
| Employee management | Categorize salary levels         |
| E-commerce          | Classify orders by value         |
| Banking             | Classify risk levels             |
| CRM                 | Categorize customers by activity |
| Trading analytics   | Categorize market risk           |
| Payment system      | Display payment status           |

# **16. CASE syntax**

There are two main forms.

## **A. Simple CASE**

Syntax:

```sql
CASE expression
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    WHEN value3 THEN result3
    ELSE default_result
END
```

This compares one expression against multiple values.

Example:

```sql
SELECT
    name,
    department,
    CASE department
        WHEN 'Technology' THEN 'Technical Team'
        WHEN 'HR' THEN 'Human Resources'
        WHEN 'Senior' THEN 'Senior Team'
        ELSE 'Other Team'
    END AS department_category
FROM employee;
```

Expected Output:

| name  | department | department_category |
| ----- | ---------- | ------------------- |
| Rahul | Technology | Technical Team      |
| Priya | HR         | Human Resources     |
| Amit  | Technology | Technical Team      |
| Neha  | Senior     | Senior Team         |
| Smit  | HR         | Human Resources     |

The output is a calculated column. It does not update the department stored in your table.

### **Breakdown**

```sql
CASE department
```

Start evaluating the department column.

```sql
WHEN 'Technology' THEN 'Technical Team'
```

If department equals Technology, return Technical Team.

```sql
WHEN 'HR' THEN 'Human Resources'
```

If department equals HR, return Human Resources.

```
ELSE 'Other Team'
```

If none of the conditions match, return Other Team.

```sql
END
```

Ends the CASE expression.

```sql
AS department_category
```

Gives the calculated result column an alias.

## **B. Searched CASE**

This is more flexible.

Syntax:

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    WHEN condition3 THEN result3
    ELSE default_result
END
```

Unlike simple CASE, each `WHEN` can contain a different condition or comparison.

This is the form you'll use frequently.

# **17. CASE with salary categories**

Let's classify employees by salary.

```sql
SELECT
    id,
    name,
    salary,
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Above Average'
        WHEN salary >= 50000 THEN 'Moderate'
        ELSE 'Low'
    END AS salary_category
FROM employee;
```

Expected Output:

| name    | salary | salary_category |
| ------- | ------ | --------------- |
| Rahul   | 71500  | Above Average   |
| Priya   | 60000  | Moderate        |
| Amit    | 66000  | Moderate        |
| Neha    | 75000  | Above Average   |
| Vikas   | 71500  | Above Average   |
| Arjun   | 71500  | Above Average   |
| Karan   | 71500  | Above Average   |
| Pooja   | 66000  | Moderate        |
| Yogesh  | 500000 | High            |
| Smit    | 50000  | Moderate        |
| Pranjal | NULL   | Not Provided    |

### **Why do we check NULL first?**

Consider:

```sql
WHEN salary IS NULL THEN 'Not Provided'
```

NULL represents a missing or unknown value.

It is not equal to zero.

If we didn't explicitly check NULL, the comparisons would not evaluate to TRUE, and the `ELSE` branch would classify Pranjal as Low.

That would be misleading.

**Important:** CASE evaluates its WHEN conditions in order. Once a condition matches, it returns that result and doesn't proceed to later conditions.

### **Why is condition order important?**

Suppose you wrote:

```sql
CASE
    WHEN salary >= 50000 THEN 'Moderate'
    WHEN salary >= 70000 THEN 'Above Average'
    ELSE 'Low'
END
```

For Rahul, salary is 71500.

The first condition is already TRUE:

```sql
71500 >= 50000
```

So Rahul gets:

```sql
Moderate
```

The second condition is never reached.

Therefore, place more specific or higher-threshold conditions first when categorizing ranges.

# **18. CASE with multiple conditions**

You can combine conditions using `AND` and `OR`, which you learned in Lesson 2.

Example:

> Categorize employees based on age and salary.

```sql
SELECT
    name,
    age,
    salary,
    CASE
        WHEN age >= 40 AND salary >= 100000 THEN 'Senior High Earner'
        WHEN age >= 30 AND salary >= 70000 THEN 'Experienced Employee'
        WHEN age < 30 AND salary >= 70000 THEN 'Young High Earner'
        ELSE 'Regular Employee'
    END AS employee_category
FROM employee;
```

Expected Output:

| name    | employee_category    |
| ------- | -------------------- |
| Rahul   | Young High Earner    |
| Priya   | Regular Employee     |
| Amit    | Regular Employee     |
| Neha    | Experienced Employee |
| Vikas   | Young High Earner    |
| Arjun   | Young High Earner    |
| Karan   | Young High Earner    |
| Pooja   | Regular Employee     |
| Yogesh  | Senior High Earner   |
| Smit    | Regular Employee     |
| Pranjal | Regular Employee     |

Notice that Pranjal has NULL salary. None of the salary comparisons is TRUE, so the `ELSE` branch applies.

If you want to treat missing salary separately, add:

```sql
WHEN salary IS NULL THEN 'Salary Not Available'
```

before the other salary-dependent conditions.

# **19. CASE with ORDER BY**

This is a powerful use case.

Normally, you sort alphabetically or numerically:

```sql
SELECT *
FROM employee
ORDER BY department ASC;
```

But sometimes the business wants a custom order.

For example:

```txt
1. Technology
2. HR
3. Senior
```

Use CASE:

```sql
SELECT
    name,
    department,
    salary
FROM employee
ORDER BY
    CASE
        WHEN department = 'Technology' THEN 1
        WHEN department = 'HR' THEN 2
        WHEN department = 'Senior' THEN 3
        ELSE 4
    END;
```

This produces a custom department order.

You can also sort by salary within each department priority:

```sql
SELECT
    name,
    department,
    salary
FROM employee
ORDER BY
    CASE
        WHEN department = 'Technology' THEN 1
        WHEN department = 'HR' THEN 2
        WHEN department = 'Senior' THEN 3
        ELSE 4
    END,
    salary DESC;
```

This combines CASE with Lesson 4.

# **20. CASE with aggregate functions**

This is one of the most useful professional SQL patterns.

Suppose the company wants to count:

- Employees earning at least 70000.
- Employees earning below 70000.
- Employees without a recorded salary.

You can use conditional aggregation.

```sql
SELECT
    COUNT(*) AS total_employees,

    SUM(
        CASE
            WHEN salary >= 70000 THEN 1
            ELSE 0
        END
    ) AS high_earners,

    SUM(
        CASE
            WHEN salary < 70000 THEN 1
            ELSE 0
        END
    ) AS lower_earners,

    SUM(
        CASE
            WHEN salary IS NULL THEN 1
            ELSE 0
        END
    ) AS missing_salary
FROM employee;
```

Expected Output:

| total_employees | high_earners | lower_earners | missing_salary |
| --------------- | ------------ | ------------- | -------------- |
| 11              | 6            | 4             | 1              |

### **How does this work?**

Consider:

```sql
CASE
    WHEN salary >= 70000 THEN 1
    ELSE 0
END
```

It converts each employee into a number:

```txt
Salary >= 70000 → 1
Otherwise       → 0
```

Then:

```sql
SUM(...)
```

adds all the ones and zeros.

For example:

```txt
Rahul    → 1
Priya    → 0
Amit     → 0
Neha     → 1
Vikas    → 1
Arjun    → 1
Karan    → 1
Pooja    → 0
Yogesh   → 1
Smit     → 0
Pranjal  → 0
```

Total:

```txt
6 high earners
```

This technique is called **conditional aggregation**.

It is widely used in dashboards and reports.

# **21. CASE with GROUP BY**

Suppose you want to group employees into salary categories and count how many employees belong to each category.

```sql
SELECT
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Above Average'
        WHEN salary >= 50000 THEN 'Moderate'
        ELSE 'Low'
    END AS salary_category,
    COUNT(*) AS employee_count
FROM employee
GROUP BY
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Above Average'
        WHEN salary >= 50000 THEN 'Moderate'
        ELSE 'Low'
    END;
```

Expected Output:

| salary_category | employee_count |
| --------------- | -------------- |
| High            | 1              |
| Above Average   | 5              |
| Moderate        | 4              |
| Not Provided    | 1              |

This combines:

```sql
CASE
  +
COUNT
  +
GROUP BY
```

We will later learn how CTEs can make longer queries like this easier to read.

# **22. CASE vs IF() in MySQL**

MySQL supports both `CASE` and `IF()`.

Example using CASE:

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 70000 THEN 'High'
        ELSE 'Low'
    END AS category
FROM employee;
```

Equivalent MySQL `IF()`:

```sql
SELECT
    name,
    salary,
    IF(salary >= 70000, 'High', 'Low') AS category
FROM employee;
```

Difference:

| CASE                           | IF()                                          |
| ------------------------------ | --------------------------------------------- |
| Standard SQL expression        | MySQL-specific function                       |
| Supports multiple conditions   | Handles one condition with true/false results |
| Works well for complex rules   | Convenient for simple conditions              |
| More portable across databases | Less portable                                 |

For professional SQL, become comfortable with `CASE`. It is more flexible and portable.

# **23. CASE vs IF vs WHERE**

These concepts are not interchangeable.

| Feature | Purpose                                          |
| ------- | ------------------------------------------------ |
| `WHERE` | Removes rows that don't satisfy a condition      |
| `CASE`  | Returns different values depending on conditions |
| `IF()`  | MySQL function that returns one of two values    |

Example:

### **WHERE**

```sql
SELECT *
FROM employee
WHERE salary >= 70000;
```

Returns only qualifying employees.

### **CASE**

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 70000 THEN 'High'
        ELSE 'Low'
    END AS category
FROM employee;
```

Returns all employees, adding a category.

**Remember:** WHERE filters records. CASE classifies or transforms values in the result.

# **24. Can CASE modify actual table data?**

Not by itself.

This query:

```sql
SELECT
    name,
    CASE
        WHEN salary >= 70000 THEN 'High'
        ELSE 'Low'
    END AS salary_category
FROM employee;
```

only produces a calculated output. It does not save `salary_category` in the table.

If you want to modify actual stored data, you would need an appropriate `UPDATE` statement.

For now, keep this distinction clear:

```sql
CASE inside SELECT → calculated output
CASE inside UPDATE → can determine values being stored
```

We'll use this distinction when you work with more complex business rules.

# **Part 3 — Combining Subqueries and CASE**

Now let's bring both concepts together.

## **25. CASE with a subquery**

Question:

> Classify employees as Above Company Average or Below Company Average based on the company's average salary.

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary IS NULL THEN 'Salary Not Provided'
        WHEN salary > (
            SELECT AVG(salary)
            FROM employee
        ) THEN 'Above Company Average'
        ELSE 'Below Company Average'
    END AS salary_status
FROM employee;
```

Expected Output:

| name    | salary | salary_status         |
| ------- | ------ | --------------------- |
| Rahul   | 71500  | Below Company Average |
| Priya   | 60000  | Below Company Average |
| Amit    | 66000  | Below Company Average |
| Neha    | 75000  | Below Company Average |
| Vikas   | 71500  | Below Company Average |
| Arjun   | 71500  | Below Company Average |
| Karan   | 71500  | Below Company Average |
| Pooja   | 66000  | Below Company Average |
| Yogesh  | 500000 | Above Company Average |
| Smit    | 50000  | Below Company Average |
| Pranjal | NULL   | Salary Not Provided   |

The subquery calculates the average, and CASE classifies every employee based on that value.

This is a useful example of combining two SQL concepts to implement a business rule.

# **Part 4 — Real-world backend usage**

## **26. Example: Employee management API**

Imagine you're building a Node.js backend.

Your frontend needs to show:

```json
{
  "id": 9,
  "name": "Yogesh",
  "salary": 500000,
  "salaryCategory": "High",
  "salaryStatus": "Above Company Average"
}
```

Instead of calculating every classification manually in JavaScript, SQL can return calculated fields.

Example:

```sql
SELECT
    id,
    name,
    salary,

    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Above Average'
        WHEN salary >= 50000 THEN 'Moderate'
        ELSE 'Low'
    END AS salary_category,

    CASE
        WHEN salary IS NULL THEN 'Unknown'
        WHEN salary > (
            SELECT AVG(salary)
            FROM employee
        ) THEN 'Above Company Average'
        ELSE 'Below Company Average'
    END AS salary_status

FROM employee;
```

Your Node.js backend receives the result and returns it as JSON.

### **When should the logic be in SQL vs Node.js?**

- Use SQL when the classification depends directly on database values and is useful for filtering, sorting, grouping or aggregation.
- Use Node.js when the logic belongs to application behaviour, depends on external services, or is easier to maintain in application code.
- Avoid duplicating the same business rule in several places without a clear reason.

# **Part 5 — Best practices**

## **27. Subquery best practices**

1. **Use meaningful aliases.**

   ```sql
   FROM employee AS e
   ```

2. **Use&#x20;**`EXISTS`**&#x20;when you only need to check whether a matching record exists.**

```sql
   WHERE EXISTS (...)
```

3. **Be careful with multi-row subqueries.**

   Use `IN` when the inner query can return multiple values and membership is what you want to test.

4. **Watch out for NULL with&#x20;**`NOT IN`**.**

   Consider `NOT EXISTS` for unmatched-record checks.

5. **Don't assume correlated subqueries are always slow or always fast.**

   Inspect the actual execution plan for performance-sensitive queries.

6. **Use derived tables with clear aliases.**

```sql
   FROM (...) AS department_summary
```

## **28. CASE best practices**

1. Put specific conditions before broad conditions.
2. Handle NULL explicitly when it has a different business meaning.
3. Give calculated columns meaningful aliases.
4. Use CASE for conditional output rather than unnecessarily duplicating application logic.
5. Use consistent result types in CASE branches.
6. Avoid deeply nested CASE expressions when simpler conditions are possible.

# **Part 6 — Interview perspective**

## **Beginner questions**

**Q1. What is a subquery?**

A SQL query nested inside another query. The outer query uses its result.

**Q2. What is a scalar subquery?**

A subquery that returns one row and one column.

**Q3. What is CASE?**

A conditional SQL expression that returns a value based on matching conditions.

**Q4. What is the difference between WHERE and CASE?**

WHERE filters rows. CASE produces conditional values.

## **Intermediate questions**

**Q5. What is a correlated subquery?**

A subquery that references a column from its outer query.

**Q6. Difference between IN and EXISTS?**

- IN tests whether a value belongs to a returned set.
- EXISTS checks whether the subquery returns at least one row.

They can often solve similar problems, but their NULL behaviour and execution plans can differ.

**Q7. What happens if a scalar subquery returns multiple rows?**

MySQL raises error 1242: `Subquery returns more than 1 row`.

**Q8. What is a derived table?**

A subquery in the FROM clause that acts as a temporary result set for the outer query.

## **Advanced questions**

**Q9. Difference between correlated and non-correlated subqueries?**

A non-correlated subquery doesn't refer to the outer query's columns. A correlated subquery does.

**Q10. Why is NOT EXISTS sometimes preferred over NOT IN?**

Because NULL values in the subquery result can make NOT IN comparisons evaluate to UNKNOWN.

**Q11. What is conditional aggregation?**

Combining CASE with aggregate functions such as SUM or COUNT to calculate conditional totals.

**Q12. Can CASE be used in ORDER BY?**

Yes. It allows custom sorting priorities.

# **Part 7 — Practice exercises**

Now it's your turn. Use your existing `employee` table. Do not create or modify any tables for these exercises.

**Do not look for ready-made answers online or ask me for the solutions before attempting them.** I'll review your queries and explain corrections.

## **Beginner — 3 questions**

**Q1. Employees earning above average**

Display:

- `id`
- `name`
- `salary`

Find employees whose salary is greater than the average salary of all employees.

Requirement: Use a scalar subquery.

**Q2. Highest-paid employee**

Display:

- `name`
- `department`
- `salary`

Find all employees earning the maximum salary.

Requirement: Use `MAX()` inside a subquery.

**Q3. Salary classification**

Display:

- `name`
- `salary`
- `salary_category`

Use CASE with these rules:

| Salary          | Category     |
| --------------- | ------------ |
| 100000 or above | High         |
| 70000–99999.99  | Medium       |
| Below 70000     | Low          |
| NULL            | Not Provided |

## **Intermediate — 3 questions**

**Q4. Employees belonging to departments with at least three employees**

Display:

- `name`
- `department`

Requirement:

- Subquery
- `IN`
- `GROUP BY`
- `HAVING`

**Q5. Employees earning above their department's average**

Display:

- `name`
- `department`
- `salary`

Requirement: Use a correlated subquery.

**Q6. Count employees by salary category**

Display:

- `salary_category`
- `employee_count`

Use CASE and GROUP BY to classify and count employees.

## **Advanced — 2 questions**

**Q7. Find employees who have no profile**

Display:

- `id`
- `name`

Requirement:

- Use `NOT EXISTS`.
- Use your existing `employee_profiles` table.
- Do not use JOIN for this question.

**Q8. Department salary analysis**

Find departments whose average salary is greater than the company's overall average salary.

Display:

- `department`
- `average_department_salary`

Requirements:

- Use a subquery to calculate the company average.
- Use a grouped department-wise average.
- Use `HAVING` to filter the groups.

# **Part 8 — Mini Quiz**

Answer these five questions in your own words.

**Q1.** What is the difference between a scalar subquery and a multi-row subquery?

**Q2.** What is the difference between `IN` and `EXISTS`?

**Q3.** What happens if this scalar subquery returns multiple rows?

```sql
SELECT *
FROM employee
WHERE salary = (
    SELECT salary
    FROM employee
    WHERE department = 'Technology'
);
```

**Q4.** Explain the difference between simple CASE and searched CASE.

**Q5.** What is wrong with the following CASE expression if we want salary categories in the correct order?

```sql
CASE
    WHEN salary >= 50000 THEN 'Moderate'
    WHEN salary >= 70000 THEN 'High'
    ELSE 'Low'
END
```

Explain what happens to an employee earning 75000.

# **Part 9 — Lesson 7 summary**

## **Subqueries**

| Concept             | Remember                                  |
| ------------------- | ----------------------------------------- |
| Subquery            | Query inside another query                |
| Scalar subquery     | Returns one value                         |
| Multi-row subquery  | Returns multiple values                   |
| Correlated subquery | Depends on the outer query                |
| Derived table       | Subquery inside FROM                      |
| `IN`                | Checks membership in a result set         |
| `NOT IN`            | Checks non-membership; watch for NULL     |
| `EXISTS`            | Checks whether matching rows exist        |
| `NOT EXISTS`        | Checks whether matching rows do not exist |
| `ANY`               | Comparison true for at least one value    |
| `ALL`               | Comparison true for every value           |

## **CASE**

| Concept                 | Remember                               |
| ----------------------- | -------------------------------------- |
| Simple CASE             | Compares one expression with values    |
| Searched CASE           | Evaluates separate conditions          |
| WHEN                    | Specifies a condition or value         |
| THEN                    | Specifies the result                   |
| ELSE                    | Default result                         |
| END                     | Ends CASE expression                   |
| Conditional aggregation | CASE combined with aggregate functions |

## **Important syntax to remember**

Scalar subquery:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

Multi-row subquery:

```sql
SELECT *
FROM employee
WHERE department IN (
    SELECT department
    FROM employee
    GROUP BY department
    HAVING COUNT(*) >= 3
);
```

Correlated subquery:

```sql
SELECT *
FROM employee AS e
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employee AS e2
    WHERE e2.department = e.department
);
```

EXISTS:

```sql
SELECT *
FROM employee AS e
WHERE EXISTS (
    SELECT 1
    FROM employee_profiles AS p
    WHERE p.employee_id = e.id
);
```

CASE:

```sql
SELECT
    name,
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 70000 THEN 'High'
        ELSE 'Low'
    END AS salary_category
FROM employee;
```

Conditional aggregation:

```sql
SELECT
    SUM(
        CASE
            WHEN salary >= 70000 THEN 1
            ELSE 0
        END
    ) AS high_earners
FROM employee;
```

## **Lesson 7 — Your task**

Awaiting your attempt

Complete the 8 practice exercises and answer the 5 mini-quiz questions. You can send your SQL queries in one message or in multiple parts.

I'll evaluate:

- Query correctness and expected output.
- Whether you chose the appropriate subquery type.
- Your use of CASE and NULL handling.
- Query readability and professional practices.
- Your understanding of WHY the queries work.

**We will not start Lesson 8 until you explicitly say "Start Lesson 8."**

