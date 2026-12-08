# lesson 6: evaluate this

employee table: image attached

whole performed query :

```sql
SELECT * FROM employee;

CREATE TABLE employee_profiles (
profile_id INT AUTO_INCREMENT PRIMARY KEY,
employee_id INT NOT NULL,
email VARCHAR(150),
city VARCHAR(100),
experience_years INT
);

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

SELECT * FROM employee_profiles;
SELECT * FROM employee;

-- INNER JOIN

SELECT
	employee.id,
    employee.name,
    employee.salary,
    employee_profiles.email,
    employee_profiles.city
FROM employee
INNER JOIN employee_profiles
ON employee.id = employee_profiles.employee_id;

SELECT
	employee.id,
    employee.name,
    employee.department,
    employee_profiles.email,
    employee_profiles.city,
    employee_profiles.experience_years
FROM employee
INNER JOIN employee_profiles
ON employee.id = employee_profiles.employee_id;

SELECT
	employee_profiles.profile_id,
    employee.name,
    employee_profiles.email,
    employee_profiles.city,
    employee_profiles.experience_years,
    employee.age,
    employee.department,
    employee.salary
FROM employee_profiles
INNER JOIN employee
ON employee_profiles.employee_id = employee.id;


SELECT
	e1.profile_id,
    e2.name,
    e1.email,
    e1.city,
    e1.experience_years,
    e2.age,
    e2.department,
    e2.salary
FROM employee_profiles AS e1
INNER JOIN employee AS e2
ON e1.employee_id = e2.id;

SELECT *
FROM employee
INNER JOIN employee_profiles
ON employee.id = employee_profiles.employee_id;

SELECT
	e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.profile_id;

SELECT
	e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id;

SELECT * FROM employee_profiles;

SELECT
	e.profile_id,
    p.name,
    p.department,
    e.experience_years,
    e.city
FROM employee_profiles AS e
LEFT JOIN employee AS p
ON e.employee_id = p.id;

SELECT
	e.id,
    e.name
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE p.employee_id IS NULL;

SELECT
	e.id,
	e.name,
    p.email,
    p.city
FROM employee AS e
RIGHT JOIN employee_profiles AS p
ON e.id = p.employee_id;


SELECT
	p.profile_id,
	e.id,
    e.name,
    p.email,
    e.department,
    p.city,
    p.experience_years
FROM employee_profiles AS p
RIGHT JOIN employee AS e
ON p.employee_id = e.id;

SELECT
	e.name,
    COUNT(e.name) AS employee_count,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
WHERE e.department = 'Technology'
GROUP BY name;  -- i found that if i don't write ON condition it beahves differently and give lots repetated data.. so i used group by and count know how many

SELECT
	e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE e.department = 'Technology';

SELECT
	e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
ORDER BY e.salary DESC;

SELECT
	e.id,
	e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
ORDER BY e.salary DESC
LIMIT 3;

SELECT
	e.id,
	e.name,
    e.department,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
ORDER BY e.salary DESC
LIMIT 3 OFFSET 1;

SELECT
	COUNT(*) AS employee_with_profiles
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id;

SELECT
	p.city,
    COUNT(*) AS employee_count
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
GROUP BY p.city;

SELECT
	p.city,
    SUM(e.salary) AS total_salary,
    COUNT(*) AS employee_count
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
GROUP BY p.city;

SELECT
	p.city,
    AVG(e.salary) AS average_salary,
    COUNT(*) AS employee_count
FROM employee AS e
INNER JOIN employee_profiles as p
ON e.id = p.employee_id
GROUP BY p.city;

SELECT
	e.name,
    e.department,
    p.email
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE e.department = "Technology";

SELECT
	e.name,
    p.email,
    p.city
FROM employee e
LEFT JOIN employee_profiles p
ON e.id = p.employee_id
WHERE p.city = "Mumbai";

-- PRACTICE QUESTIONS
SELECT
	e.name,
    p.email
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE p.employee_id IS NOT NULL;

SELECT
	e.name,
    e.salary,
    p.city
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id;

SELECT
	e.name,
    p.email
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE p.employee_id IS NULL;

SELECT
	e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE e.department = 'Technology'
ORDER BY e.salary DESC;

SELECT
	COUNT(*) AS employee_with_profiles
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id;

SELECT
	p.city,
    SUM(e.salary) AS total_salary
FROM employee_profiles AS p
INNER JOIN employee AS e
ON p.employee_id = e.id
GROUP BY p.city
ORDER BY total_salary DESC;

SELECT
	p.city,
    AVG(e.salary) AS average_salary
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
GROUP BY p.city
HAVING average_salary > 70000;

SELECT
	e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
ORDER BY e.salary DESC
LIMIT 1;

-- MINI QUIZE ANS
-- 1. INNER JOIN - return matching row from both tables, LEFT JOIN - all rows from left table and matching row from right table
-- 2. ON - is condition which how both tables are related
-- 3. first query -> 8 as inner join returns only matching rows from both tables, second query -> 11 as left join returns all rows from left table + matching rows from right table
-- 4. left join is used for employee and employee_profiles, so all rows are returns from employee table even if e.id = p. employee_id is null, therefore p.employee_id used for finding employee without profiles
-- 5. i think query is giving perfect output .. guide me if i m wrong
i performed all query and answered all question .. now evaluate it ant then we move to next lesson 7: Subqueries + `CASE`  .. do not move to lesson 7 until i say
```

chatgpt response:

I've reviewed your attached employee table, your SQL queries, all eight practice answers, and your five quiz answers.

Overall: You have understood the core JOIN concepts very well. You successfully practised INNER JOIN, LEFT JOIN, RIGHT JOIN, aliases, filtering, sorting, aggregation, and finding unmatched records.

However, there are three important issues I want you to understand before we consider Lesson 6 complete:

1. You used the wrong JOIN condition in one query.
2. You tried to fix a missing ON condition using GROUP BY, which does not solve the actual problem.
3. Your answer to Mini Quiz Q5 is incorrect.
   Let's review everything.
4. Your current employee table
   I inspected the attached screenshot.

Your table is named employee (singular), and contains 11 records:

| id  | name    | age | department | salary |
| --- | ------- | --- | ---------- | ------ |
| 1   | Rahul   | 25  | Technology | 71500  |
| 2   | Priya   | 28  | HR         | 60000  |
| 3   | Amit    | 24  | Technology | 66000  |
| 4   | Neha    | 30  | Senior     | 75000  |
| 5   | Vikas   | 26  | Technology | 71500  |
| 6   | Arjun   | 27  | Technology | 71500  |
| 7   | Karan   | 29  | Technology | 71500  |
| 8   | Pooja   | 30  | Senior     | 66000  |
| 9   | Yogesh  | 45  | Senior     | 500000 |
| 10  | Smit    | 27  | HR         | 50000  |
| 11  | Pranjal | 26  | Senior     | NULL   |

Your employee_profiles table has 8 records, corresponding to employee IDs 1–8.

This is a good dataset for learning JOINs because three employees have no profile.

Dataset setup — correct 2. Evaluation of your JOIN queries
A. Creating the profile table — Correct

```sql
CREATE TABLE employee_profiles (
    profile_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_id INT NOT NULL,
    email VARCHAR(150),
    city VARCHAR(100),
    experience_years INT
);
```

Your table structure is valid.

You correctly created:

- profile_id as the primary key.
- employee_id to connect the two tables.
- email, city, and experience_years as profile attributes.
  Your eight INSERT records are also correct.

One professional database-design observation:

Your employee_id is currently NOT NULL, but it is not declared as a foreign key or unique column.

That means MySQL does not enforce that every employee_id must refer to an existing employee. It also allows multiple profiles for the same employee.

If the intended relationship is exactly one profile per employee, a stronger design would be:

```sql
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);

ALTER TABLE employee_profiles
ADD CONSTRAINT uq_employee_profile
UNIQUE (employee_id);
```

This is a design improvement, not a requirement for your JOIN queries. We'll study foreign keys properly in Lesson 8.
B. Your INNER JOIN queries — Correct
You wrote:

```sql
SELECT
    employee.id,
    employee.name,
    employee.salary,
    employee_profiles.email,
    employee_profiles.city
FROM employee
INNER JOIN employee_profiles
ON employee.id = employee_profiles.employee_id;
```

Correct
Your JOIN condition is correct:

```sql
ON employee.id = employee_profiles.employee_id
```

You also correctly reversed the table order:

```sql
FROM employee_profiles
INNER JOIN employee
ON employee_profiles.employee_id = employee.id;
```

Both queries establish the same relationship.

You also correctly used aliases:

```sql
SELECT
    e1.profile_id,
    e2.name,
    e1.email,
    e1.city,
    e1.experience_years,
    e2.age,
    e2.department,
    e2.salary
FROM employee_profiles AS e1
INNER JOIN employee AS e2
ON e1.employee_id = e2.id;
```

This is valid.

One recommendation: Use aliases that describe their tables.

Prefer:

```sql
FROM employee AS e
INNER JOIN employee_profiles AS p
```

rather than e1 and e2, especially as queries become larger.
C. One incorrect JOIN condition — Important
You wrote:

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.profile_id;
```

Incorrect condition
You used:

```sql
ON e.id = p.profile_id
```

But the actual relationship is:

```txt
employee.id
     ↓
employee_profiles.employee_id
```

The correct query is:

```sql
SELECT
    e.id,
    e.name,
    e.salary,
    p.email,
    p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id;
```

Why did your incorrect query possibly return results?
Look at the current data:

employee.id profile_id employee_id
1 1 1
2 2 2
3 3 3
4 4 4
5 5 5

Currently, profile_id and employee_id happen to contain the same numbers.

Therefore, your incorrect condition can appear to work!

But imagine we later insert a profile for employee 11:
profile_id employee_id
9 11

Now the distinction becomes clear:
employee.id = 11

profile_id = 9
employee_id = 11

The correct JOIN matches employee 11 using employee_id.

The incorrect JOIN would try to match employee 11 with profile_id = 11.

Golden rule: Join using the columns that represent the actual relationship, not columns that happen to contain similar values. 3. Your LEFT JOIN queries — Correct
You wrote:
SELECT
e.id,
e.name,
e.salary,
p.email,
p.city
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id;

Correct
You correctly understood that all employees must be returned, even if they don't have profiles.

Your reverse-direction LEFT JOIN is also valid:
SELECT
e.profile_id,
p.name,
p.department,
e.experience_years,
e.city
FROM employee_profiles AS e
LEFT JOIN employee AS p
ON e.employee_id = p.id;

The aliases are a little confusing because e represents profiles and p represents employees, but the SQL is logically correct.
Finding employees without profiles — Correct
Your query:
SELECT
e.id,
e.name
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE p.employee_id IS NULL;

Correct
Expected Output:
id name
9 Yogesh
10 Smit
11 Pranjal

This is a very useful SQL pattern.

Remember:
LEFT JOIN
...
WHERE right_table.column IS NULL

It identifies records in the left table that have no matching record in the right table. 4. Your RIGHT JOIN queries — Correct
First:
SELECT
e.id,
e.name,
p.email,
p.city
FROM employee AS e
RIGHT JOIN employee_profiles AS p
ON e.id = p.employee_id;

Correct. It preserves all rows from employee_profiles.

Second:
SELECT
p.profile_id,
e.id,
e.name,
p.email,
e.department,
p.city,
p.experience_years
FROM employee_profiles AS p
RIGHT JOIN employee AS e
ON p.employee_id = e.id;

Also correct. It preserves all rows from employee.

Notice how changing the order of tables changes which table is preserved by a RIGHT JOIN. 5. Your missing ON condition — Most important learning opportunity
You wrote:
SELECT
e.name,
COUNT(e.name) AS employee_count,
e.department,
e.salary,
p.email,
p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
WHERE e.department = 'Technology'
GROUP BY name;

You observed that without ON, you received repeated data.

Your observation is correct, but the way you tried to fix it is not.
Incorrect JOIN logic
What happens when you omit ON?
Consider:
SELECT \*
FROM employee
INNER JOIN employee_profiles;

When there is no matching condition, MySQL produces a Cartesian product in this form of JOIN.

You have:
employee = 11 rows
employee_profiles = 8 rows

Therefore:
\[
11 \times 8 = 88 \text{ rows}
\]

Every employee is paired with every profile.

For example:
employee.name profile.email
Rahul rahul@example.com
Rahul priya@example.com
Rahul amit@example.com
Rahul neha@example.com
Rahul vikas@example.com
Rahul arjun@example.com
Rahul karan@example.com
Rahul pooja@example.com
Priya rahul@example.com
Priya priya@example.com
... ...

Rahul appears eight times because there are eight profile records.
Why GROUP BY doesn't fix it
You added:
GROUP BY name

This groups the repeated Rahul rows together, but it does not establish the correct relationship.

You might get a count of eight for Rahul, but that means Rahul was paired with eight profiles — not that Rahul has eight profiles.

Also, your query selects several non-aggregated columns without grouping them. With MySQL's ONLY_FULL_GROUP_BY enabled, this can produce an error.
Correct query
You don't need GROUP BY here.
SELECT
e.name,
e.department,
e.salary,
p.email,
p.city
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE e.department = 'Technology';

This correctly returns the five Technology employees with their respective profiles.

Remember this permanently:

- ON establishes the relationship between tables.
- WHERE filters rows.
- GROUP BY groups rows for aggregation.
  These three clauses have different responsibilities. Never use GROUP BY to compensate for a missing JOIN condition.

6. JOIN combined with other SQL concepts
   Your queries in this section are very good.
   Your query Evaluation
   INNER JOIN + WHERE Technology Correct
   INNER JOIN + ORDER BY salary DESC Correct
   INNER JOIN + LIMIT 3 Correct
   INNER JOIN + LIMIT 3 OFFSET 1 Correct
   JOIN + COUNT(\*) Correct
   JOIN + GROUP BY city + COUNT Correct
   JOIN + GROUP BY city + SUM Correct
   JOIN + GROUP BY city + AVG Correct

A small improvement:

You wrote:
SELECT
COUNT(\*) AS employee_with_profiles
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id;

Correct result:
employee_with_profiles
8

The INNER JOIN already guarantees that a matching profile exists. You don't need an additional WHERE p.employee_id IS NOT NULL. 7. Evaluation of all eight practice questions
Question Your solution Evaluation
Q1: Employee name and email for employees with profiles INNER JOIN Correct
Q2: All employees, including those without profiles LEFT JOIN Correct
Q3: Employees without profiles LEFT JOIN + IS NULL Correct
Q4: Technology employees with profile information, sorted by salary LEFT JOIN + WHERE + ORDER BY Correct
Q5: Count employees with profiles INNER JOIN + COUNT Correct
Q6: Total salary by city JOIN + SUM + GROUP BY + ORDER BY Correct
Q7: Average salary by city above 70000 JOIN + AVG + GROUP BY + HAVING Correct
Q8: Highest-paid employee with a profile INNER JOIN + ORDER BY + LIMIT Correct

Your Q7:
SELECT
p.city,
AVG(e.salary) AS average_salary
FROM employee AS e
INNER JOIN employee_profiles AS p
ON e.id = p.employee_id
GROUP BY p.city
HAVING average_salary > 70000;

is valid in MySQL. Using the aggregate alias in HAVING is supported.

Expected Output:
city average_salary
Bangalore 75000
Mumbai 71500

Your Q8 correctly returns Neha as the highest-paid employee who has a profile. 8. Mini Quiz evaluation
Q1 — Difference between INNER JOIN and LEFT JOIN
Correct
Your explanation is accurate.

- INNER JOIN: matching rows only.
- LEFT JOIN: all left-side rows plus matching right-side rows.
  Q2 — Purpose of ON
  Correct
  You correctly explained that ON specifies how the two tables are related.
  Q3 — Number of rows
  Correct
  Given 11 employees and 8 matching profiles:
  Query Expected rows
  INNER JOIN 8
  LEFT JOIN 11

Correct.
Q4 — Finding employees without profiles
Correct, with a small clarification
You wrote that e.id = p.employee_id is NULL for employees without profiles.

More precisely:

- e.id still contains the employee's ID.
- When no profile matches, MySQL fills the right-table columns (p.\*) with NULL.
- Therefore, p.employee_id IS NULL identifies employees without profiles.
  Your overall understanding is correct.
  Q5 — LEFT JOIN with WHERE
  Incorrect
  You wrote:
  I think query is giving perfect output.

Let's revisit the query:
SELECT
e.name,
p.email,
p.city
FROM employee e
LEFT JOIN employee_profiles p
ON e.id = p.employee_id
WHERE p.city = 'Mumbai';

This query returns only employees whose profile city is Mumbai.

Expected result:
name email city
Rahul rahul@example.com Mumbai
Vikas vikas@example.com Mumbai

Why?

Because unmatched employees have p.city = NULL, and:
WHERE p.city = 'Mumbai'

removes those rows.

But the actual requirement was:
Show all employees, but only attach their Mumbai profile if they have one.

The correct query is:
SELECT
e.name,
p.email,
p.city
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
AND p.city = 'Mumbai';

Now the result is:
name email city
Rahul rahul@example.com Mumbai
Priya NULL NULL
Amit NULL NULL
Neha NULL NULL
Vikas vikas@example.com Mumbai
Arjun NULL NULL
Karan NULL NULL
Pooja NULL NULL
Yogesh NULL NULL
Smit NULL NULL
Pranjal NULL NULL

Notice the difference:
Condition in WHERE:
Filter the final rows.

Condition in ON:
Control which right-table rows can match,
while LEFT JOIN preserves all left-table rows.

This distinction is especially important when writing reports and APIs.

9. Final assessment
   Lesson 6 — JOINs
   Strong performance

8 / 8
Practice questions — all eight solutions are correct

Concept Assessment
INNER JOIN Excellent
LEFT JOIN Excellent
RIGHT JOIN Good
JOIN aliases Good
JOIN + WHERE Excellent
JOIN + ORDER BY / LIMIT Excellent
JOIN + GROUP BY Excellent
JOIN + aggregate functions Excellent
Finding unmatched rows Excellent
ON vs WHERE Needs reinforcement
Correct JOIN keys Needs reinforcement

Three rules I want you to retain
Rule 1 — Always identify the relationship.
ON e.id = p.employee_id

Do not assume two columns are related just because their values currently look identical.

Rule 2 — Don't confuse ON and WHERE.
ON → How should records match?
WHERE → Which rows should remain?

Rule 3 — Don't use GROUP BY to hide duplicate rows caused by an incorrect JOIN.

Fix the JOIN condition instead.

Lesson 6 status
Completed with corrections
You've successfully practised the main JOIN operations and combined them with the SQL concepts from Lessons 1–5.

We will not start Lesson 7 yet. As requested, I'll wait until you explicitly say:

Start Lesson 7

The next lesson will cover Subqueries + CASE, using your employee table as the primary practice table.
