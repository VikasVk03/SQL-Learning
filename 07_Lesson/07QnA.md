# Q: check Lesson 7

```sql
USE company;

SELECT * FROM employee;

SELECT AVG(salary) AS AVG_SALARY
FROM employee;

SELECT * 
FROM employee
WHERE salary > 110300;

SELECT *
FROM employee
WHERE salary > (
	SELECT AVG(salary)
    FROM employee
);

SELECT * 
FROM employee
WHERE salary < (
	SELECT AVG(salary)
    FROM employee
);

SELECT 
	id,
    name,
    salary
FROM employee
WHERE salary = (
SELECT MAX(salary)
FROM employee
);

SELECT 
	id,
    name,
    salary
FROM employee
WHERE salary = (
	SELECT MIN(salary)
    FROM employee
);

SELECT salary
FROM employee
WHERE name = "Yogesh";

SELECT 
	id,
    name, 
    salary
FROM employee
WHERE salary > (
	SELECT salary
    FROM employee
    WHERE name = "Yogesh"
);

SELECT 
	department
FROM employee
GROUP BY department
HAVING COUNT(*) >= 3;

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
)
ORDER BY department ASC, name DESC;

SELECT 
	department
FROM employee
WHERE department = "Technology";

SELECT 
	id,
    name, 
    department
FROM employee
WHERE department NOT IN (
	SELECT 
		department
	FROM employee
    WHERE department = "Technology"
);


SELECT 
	id,
    name, 
    department
FROM employee
WHERE department NOT IN (
	SELECT 
		department
	FROM employee
    GROUP BY department
);

SELECT 1
FROM employee_profiles AS p
INNER JOIN employee AS e
ON e.id = p.employee_id; -- it returns 1 for existing profiles 

SELECT 
	e.id,
    e.name
FROM employee AS e
WHERE EXISTS (
	SELECT 1
    FROM employee_profiles AS p
    WHERE e.id = p.employee_id
);

SELECT 
	e.id,
    e.name
FROM employee AS e
WHERE NOT EXISTS (
	SELECT 1
    FROM employee_profiles AS p
    WHERE e.id = p.employee_id
);

SELECT AVG(salary)
FROM employee
WHERE department  = 'HR';

SELECT 
	e.id,
    e.name,
    e.department,
    e.salary
FROM employee AS e
WHERE salary > (
	SELECT AVG(e2.salary)
    FROM employee AS e2
    WHERE e2.department = e.department
);


SELECT 
	name,
    salary,
    (
		SELECT AVG(salary)
        FROM employee
	) AS company_average_salary
FROM employee;

SELECT 
	department,
    AVG(salary) AS average_salary
FROM employee 
GROUP BY department;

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
WHERE average_salary > (
SELECT AVG(salary)  -- here i used average_salary query executed but no output
FROM employee
WHERE department = 'HR'
);

SELECT
	name,
    salary,
    department
FROM employee
WHERE salary > ANY (
	SELECT 
		salary
	FROM employee
    WHERE department = 'HR'
);

SELECT 
	name,
    salary
FROM employee
WHERE salary > ALL (
	SELECT 
		salary
	FROM employee
    WHERE department = 'HR'
);

SELECT 
	name,
    department,
    CASE department
		WHEN 'Technology' THEN 'Technical Team'
        WHEN 'HR' THEN 'Human Resources'
        WHEN 'Senior' THEN 'Senior Team'
        ELSE 'Other team'
	END AS department_category
FROM employee;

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

SELECT 
	id,
    name,
    age,
    salary,
    CASE
		WHEN salary IS NULL THEN 'Salary Not Available'
		WHEN age >= 40 AND salary >= 100000 THEN 'Senior High Earner'
        WHEN age >= 30 AND salary >= 70000 THEN 'Experienced Employee'
        WHEN age <= 30 AND salary >= 70000 THEN 'Young High Earner'
        ELSE 'Regular Employee'
	END AS employee_category
FROM employee;

SELECT 
	name,
    department,
    salary
FROM employee
ORDER  BY 
	CASE 
		WHEN department = 'Technology' THEN 1
        WHEN department = 'HR' THEN 2
        WHEN department = 'Senior' THEN 3
        ELSE 4
	END;
    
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
salary ASC; -- by default it was sorting in desc so i use asc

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
    
SELECT 
	name, 
    salary,
    IF(salary >= 70000, 'High', 'Low') AS category
FROM employee;


SELECT 
	name,
    salary,
    CASE 
		WHEN salary > (
			SELECT AVG(salary)
            FROM employee
            ) THEN 'Above Company Average'
		ELSE 'Below Company Average'
	END AS salary_status
FROM employee;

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
        ELSE 'Below Comapany Average'
        END AS salary_status
	FROM employee;

-- practice question

SELECT 
	id,
    name,
    salary
FROM employee
WHERE salary > (
	SELECT AVG(salary)
    FROM employee
);

SELECT 
	name,
    department,
    salary
FROM employee
WHERE salary = (
	SELECT MAX(salary)
    FROM employee
);

SELECT 
	name,
    salary,
    CASE
		WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Medium'
        WHEN salary < 70000 THEN 'Low'
        ELSE 'Not Provided'
	END AS salary_category
FROM employee;

SELECT 
	name,
    department
FROM employee
WHERE department IN (
	SELECT 
		department
	FROM employee
    GROUP BY department
    HAVING COUNT(*) >= 3
);

SELECT
	CASE
		WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Medium'
        WHEN salary < 70000 THEN 'Low'
		ELSE 'Not match'
    END AS salary_category,
COUNT(*) AS employee_count
FROM employee
GROUP BY (
	CASE 
		WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN "High"
        WHEN salary >= 70000 THEN 'Medium'
        WHEN salary < 70000 THEN 'Low'
        ELSE 'No Match'
	END);
    
SELECT 
	e.id,
    e.name
FROM employee AS e
WHERE  NOT EXISTS (
	SELECT 1
	FROM employee_profiles AS p
    WHERE p.employee_id = e.id
);

SELECT 
	department,
    average_salary
FROM (
	SELECT 
		department,
        AVG(salary) AS average_salary
	FROM employee 
    GROUP BY department
    HAVING average_salary > (
    SELECT 
		AVG(salary)
	FROM employee
    )) AS department_summary;  -- i stucked here .. give me solution we will fill gap later
    
SELECT 
	department,
    average_salary
FROM (
	SELECT 
		department,
        AVG(salary) AS average_salary,
        AVG(salary) AS company_average
	FROM employee 
    GROUP BY department
    HAVING average_salary > company_average) AS department_summary;  -- i stucked here .. give me solution we will fill gap later
    
-- mini Quize

-- 1. Scalar subquery return only one scalar result for comparision or for performing operation, multi-row subquery return multiple row, and it is handle with IN, EXISITS or NOT EXSITS
-- 2. IN check for value belong to set of returned values from subquery, EXISTS only checks for whether single row exist for it or not
-- 3. give sub-query returns multiple values and as outer query it is assigned so it rises error we should use IN if want to compare with multi-values
-- 4. Simple case - does comparision on single value in expression while search case  can do with different conditions and multiple columns
-- 5. if employee salary is 71000 before checking for second condition it set its value 'Moderate', we should order condition checking in proper order.. first compare higher value then lower values
```

 # ChatGpt response

 Lesson 7 — Evaluation: Subqueries + CASE
I've reviewed your SQL queries and your five quiz answers. Overall, you've done a good job: you have practised scalar subqueries, multi-row subqueries, IN, EXISTS, NOT EXISTS, correlated subqueries, derived tables, ANY, ALL, and several practical uses of CASE.

More importantly, you're starting to combine concepts instead of treating every SQL command separately. That's an important step towards writing professional queries.

I'll evaluate your work in four areas:
1. Query correctness.
2. Understanding of the concepts.
3. Mistakes and improvements.
4. The advanced question where you got stuck.
I'll use the 11 rows in your current employee table as the reference.
1. Evaluation of your subqueries

Correct
 A. Scalar subqueries
Your queries for employees earning above and below the company average are correct:
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);


SELECT *
FROM employee
WHERE salary < (
    SELECT AVG(salary)
    FROM employee
);


Your average is ₹110,300, calculated from the 10 non-NULL salary values.

Expected Output — above average
id	name	salary
9	Yogesh	500000

Your queries for the maximum and minimum salaries are also correct:
SELECT id, name, salary
FROM employee
WHERE salary = (
    SELECT MAX(salary)
    FROM employee
);


One improvement: you can use MAX() and MIN() in subqueries to find employees with those values, as you've done. This also returns multiple employees if there's a tie.

Correct
 B. Comparing an employee's salary with Yogesh's salary
SELECT id, name, salary
FROM employee
WHERE salary > (
    SELECT salary
    FROM employee
    WHERE name = 'Yogesh'
);


Correct.

The inner query returns one salary, and the outer query compares every employee's salary against it.

One production-level consideration: names are not necessarily unique. If multiple employees can be named Yogesh, this scalar subquery could return multiple rows and cause error 1242. Using a unique employee ID is safer.

Correct
 C. IN with GROUP BY and HAVING
Your query:
SELECT id, name, department, salary
FROM employee
WHERE department IN (
    SELECT department
    FROM employee
    GROUP BY department
    HAVING COUNT(*) >= 3
);


Excellent combination of concepts from Lessons 2, 5 and 7.

The inner query identifies departments with at least three employees. The outer query retrieves employees belonging to those departments.

Based on your data:
Department	Employee count
Technology	5
Senior	4
HR	2

So the outer query returns employees from Technology and Senior.

Your additional ORDER BY query is also correct.

Correct
 D. EXISTS and NOT EXISTS
Your query:
SELECT e.id, e.name
FROM employee AS e
WHERE EXISTS (
    SELECT 1
    FROM employee_profiles AS p
    WHERE e.id = p.employee_id
);


And:
SELECT e.id, e.name
FROM employee AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM employee_profiles AS p
    WHERE e.id = p.employee_id
);


Both are correct.

You also understood why SELECT 1 is used inside EXISTS.

It does not mean that SQL is counting or returning the number 1 as the final output. EXISTS checks whether the subquery produces at least one row. The selected expression itself is irrelevant.

Your NOT EXISTS solution for Practice Q7 is exactly right.
2. Evaluation of correlated subqueries
Correct
Your query:
SELECT
    e.id,
    e.name,
    e.department,
    e.salary
FROM employee AS e
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employee AS e2
    WHERE e2.department = e.department
);


This is a correct correlated subquery.

The important part is:
WHERE e2.department = e.department


The inner query uses the department of the current employee from the outer query.

Let's calculate the actual averages from your data:
Department	Average salary
Technology	70400
HR	55000
Senior	213666.67

Notice something important: Pranjal has a NULL salary. AVG() ignores NULL salary values, but the employee still belongs to the Senior department.

Expected Output
id	name	department	salary
1	Rahul	Technology	71500
2	Priya	HR	60000
5	Vikas	Technology	71500
6	Arjun	Technology	71500
7	Karan	Technology	71500
9	Yogesh	Senior	500000

This is a particularly good query to understand because it combines table aliases, aggregation, comparison and correlation.
3. Evaluation of derived tables
Correct
Your derived-table query:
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


Correct.

You understand that a subquery in FROM creates an intermediate result set that the outer query can use.

Your second version, comparing the department average against the HR average, is also valid:
SELECT department, average_salary
FROM (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employee
    GROUP BY department
) AS department_summary
WHERE average_salary > (
    SELECT AVG(salary)
    FROM employee
    WHERE department = 'HR'
);


This returns Senior and Technology because their averages are greater than HR's average of 55000.

One detail: the comment saying that the query executed but gave no output may be because you were comparing it with a different expected result. The query itself is valid.
4. Evaluation of ANY and ALL
Correct
Your queries are correct:
WHERE salary > ANY (
    SELECT salary
    FROM employee
    WHERE department = 'HR'
);


This means salary must be greater than at least one HR salary.
WHERE salary > ALL (
    SELECT salary
    FROM employee
    WHERE department = 'HR'
);


This means salary must be greater than every HR salary.

Your HR salaries are 60000 and 50000.
- > ANY means greater than 50000 is sufficient.
- > ALL means greater than 60000 is required.
Remember that NULL values in a subquery can affect these comparisons.

5. Evaluation of CASE
A. Simple CASE
Correct
Your department classification is correct:
CASE department
    WHEN 'Technology' THEN 'Technical Team'
    WHEN 'HR' THEN 'Human Resources'
    WHEN 'Senior' THEN 'Senior Team'
    ELSE 'Other Team'
END


You correctly used simple CASE because you're comparing one expression (department) against different values.
B. Searched CASE for salary categories
Correct
Your salary classification is correct:
CASE
    WHEN salary IS NULL THEN 'Not Provided'
    WHEN salary >= 100000 THEN 'High'
    WHEN salary >= 70000 THEN 'Above Average'
    WHEN salary >= 50000 THEN 'Moderate'
    ELSE 'Low'
END


You handled NULL explicitly and put the salary thresholds in the correct order.
C. CASE with age and salary
Small improvement
Your query:
CASE
    WHEN salary IS NULL THEN 'Salary Not Available'
    WHEN age >= 40 AND salary >= 100000 THEN 'Senior High Earner'
    WHEN age >= 30 AND salary >= 70000 THEN 'Experienced Employee'
    WHEN age <= 30 AND salary >= 70000 THEN 'Young High Earner'
    ELSE 'Regular Employee'
END


Your logic is almost correct, but look at these two conditions:
WHEN age >= 30 AND salary >= 70000
WHEN age <= 30 AND salary >= 70000


Both include employees aged exactly 30.

Because CASE stops at the first matching condition, an employee aged 30 with a salary of 75000 will be classified as Experienced Employee.

If your intention is to classify employees aged 30 or older as experienced, and those younger than 30 as young, use:
WHEN age >= 30 AND salary >= 70000 THEN 'Experienced Employee'
WHEN age < 30 AND salary >= 70000 THEN 'Young High Earner'


This is a useful reminder: when designing ranges, check whether your boundaries overlap.
D. CASE with ORDER BY
Correct
Your custom department sorting is correct.
ORDER BY
    CASE
        WHEN department = 'Technology' THEN 1
        WHEN department = 'HR' THEN 2
        WHEN department = 'Senior' THEN 3
        ELSE 4
    END,
    salary ASC;


One correction to your comment:
By default it was sorting in DESC so I use ASC.

SQL's default sorting direction is ASC, not DESC. Writing ASC explicitly is perfectly fine and improves readability.
E. Conditional aggregation
Correct
Your use of SUM(CASE...) is correct.

Based on the current data, the expected output is:
total_employees	high_earners	lower_earners	missing_salary
11	6	4	1

Why does this work?

Each employee contributes either 1 or 0 to each category. SUM() adds those values.

This is a very useful pattern for reports and dashboards.
F. CASE with GROUP BY
Correct, with a readability improvement
Your Practice Q6 solution is logically correct. You used the same classification logic in SELECT and GROUP BY.

One thing to improve: keep the CASE expressions exactly consistent. That makes the query easier to maintain and prevents accidental differences in category definitions.

Your query could be written as:
SELECT
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category,
    COUNT(*) AS employee_count
FROM employee
GROUP BY
    CASE
        WHEN salary IS NULL THEN 'Not Provided'
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 70000 THEN 'Medium'
        ELSE 'Low'
    END;


Expected Output:
salary_category	employee_count
High	1
Medium	5
Low	4
Not Provided	1

You don't need WHEN salary < 70000 because after the NULL, High and Medium conditions, the remaining non-NULL salaries are Low.
G. CASE with a subquery
One NULL-handling improvement
Your final query correctly handles NULL:
CASE
    WHEN salary IS NULL THEN 'Unknown'
    WHEN salary > (
        SELECT AVG(salary)
        FROM employee
    ) THEN 'Above Company Average'
    ELSE 'Below Company Average'
END


Good.

However, in your earlier query, you didn't check for NULL. Pranjal would have been classified as Below Company Average, even though his salary is unknown.

You fixed that in your later version. That's exactly the kind of improvement I want you to learn to make independently.

6. Your two stuck queries — important learning point
This is the most important part of your evaluation.

You attempted to solve Practice Q8:
Find departments whose average salary is greater than the company's overall average salary.

Let's understand the requirement before writing SQL.

There are two different averages:
1. Department average: Average salary within one department.
2. Company average: Average salary across all employees.
They are not the same calculation.

For your data:
Department	Department average
Technology	70400
HR	55000
Senior	213666.67
Company average	110300

Only Senior has an average greater than the company average.
Your first attempt
SELECT
    department,
    average_salary
FROM (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employee
    GROUP BY department
    HAVING average_salary > (
        SELECT AVG(salary)
        FROM employee
    )
) AS department_summary;


This query is actually correct.

You were closer than you thought!

The inner query calculates each department's average. The subquery inside HAVING calculates the company average. Then HAVING keeps only departments whose average exceeds that company average.

You could simplify it slightly by using the aggregate expression directly:
SELECT
    department,
    AVG(salary) AS average_department_salary
FROM employee
GROUP BY department
HAVING AVG(salary) > (
    SELECT AVG(salary)
    FROM employee
);


This is my recommended solution.

Expected Output
department	average_department_salary
Senior	213666.67

Why does this work?
Let's break it down:
SELECT department, AVG(salary)
FROM employee
GROUP BY department


First, calculate the average salary for each department.
HAVING AVG(salary) > (...)


Next, filter the groups based on their average salary.
SELECT AVG(salary)
FROM employee


This inner query calculates the company-wide average, which is 110300.

The comparison becomes:
Department	Department average	Company average	Result
Technology	70400	110300	Excluded
HR	55000	110300	Excluded
Senior	213666.67	110300	Included

Your second attempt — why it is wrong
SELECT
    department,
    average_salary
FROM (
    SELECT
        department,
        AVG(salary) AS average_salary,
        AVG(salary) AS company_average
    FROM employee
    GROUP BY department
    HAVING average_salary > company_average
) AS department_summary;


The problem is here:
AVG(salary) AS company_average


You have calculated the average after grouping by department.

Therefore, average_salary and company_average are actually the same value for each department.

For example:
Technology average_salary = 70400
Technology company_average = 70400


So your comparison becomes:
70400 > 70400


Which is FALSE.

Remember this distinction:
- AVG(salary) after GROUP BY department calculates a department average.
- AVG(salary) without department grouping calculates the company-wide average.
To compare them, you need a separate query for the company-wide average. That's exactly what the scalar subquery does.
The important concept you just learned
DEPARTMENT LEVEL

GROUP BY department → one average per department


COMPANY LEVEL

Scalar subquery → one average for the entire company


COMPARISON

HAVING department_average > company_average



7. A few additional observations
These are smaller details, but they matter when you write SQL professionally.
A. Understand why your NOT IN query returns no rows
You wrote:
SELECT id, name, department
FROM employee
WHERE department NOT IN (
    SELECT department
    FROM employee
    GROUP BY department
);


This is not a syntax error.

The inner query returns every distinct department:
HR
Senior
Technology


The outer query asks:
Find employees whose department is not in this list.

But every employee has one of those departments, so no rows qualify.

If your intention was to find employees who don't belong to Technology, your earlier query was correct:
SELECT id, name, department
FROM employee
WHERE department NOT IN (
    SELECT department
    FROM employee
    WHERE department = 'Technology'
);


For this simple condition, you could also write:
SELECT id, name, department
FROM employee
WHERE department <> 'Technology';


One production warning: NOT IN can behave unexpectedly if the subquery returns NULL. NOT EXISTS is often safer for checking unmatched records.
B. Scalar subquery definition
Your quiz answer was almost perfect.

A scalar subquery returns exactly one column and at most one row.
- One row, one column: returns one value.
- Zero rows: returns NULL in a scalar expression.
- More than one row: generally raises error 1242.
C. EXISTS definition
You said EXISTS checks whether a single row exists.

More precisely, it checks whether at least one row exists. It doesn't matter whether the subquery produces one row or many rows.
D. Your CASE practice question
Your practice query:
CASE
    WHEN salary >= 100000 THEN 'High'
    WHEN salary >= 70000 THEN 'Medium'
    WHEN salary < 70000 THEN 'Low'
    ELSE 'Not Provided'
END


It produces the correct categories for your current data because NULL comparisons aren't TRUE, so NULL reaches ELSE.

Nevertheless, explicitly checking salary IS NULL first is clearer and safer when business rules change.

8. Mini quiz evaluation
Question	Evaluation	Feedback
Q1. Scalar vs multi-row	Correct	Good understanding
Q2. IN vs EXISTS	Correct	Understand the difference
Q3. Multiple rows in scalar subquery	Correct	Correctly identified error 1242
Q4. Simple vs searched CASE	Correct	Good distinction
Q5. CASE condition ordering	Correct	Correctly identified the overlapping condition problem

One refinement to Q4: searched CASE can use conditions involving multiple columns, but it doesn't have to. Even a single condition such as salary >= 70000 is sufficient.
9. Final assessment
Lesson 7 assessment
Overall understanding
Very good


Topic	Assessment
Scalar subqueries	Strong
Multi-row subqueries	Strong
IN / NOT IN	Good; NULL needs attention
EXISTS / NOT EXISTS	Strong
Correlated subqueries	Strong
Derived tables	Strong
ANY / ALL	Good
Simple CASE	Strong
Searched CASE	Strong
Conditional aggregation	Strong
Subquery + GROUP BY + HAVING	Good; one advanced concept to reinforce


Your biggest improvement area: distinguishing between an aggregate calculated for each group and an aggregate calculated across the entire table.

What I want you to take away from Lesson 7
You have now learned how to:
- Retrieve values using nested queries.
- Compare employees against company-wide and department-wide averages.
- Find matching and unmatched records using EXISTS and NOT EXISTS.
- Build intermediate result sets using derived tables.
- Categorize data using CASE.
- Perform conditional aggregation.
- Compare grouped results against an overall aggregate.
These are useful SQL skills for backend development, reporting and data-intensive applications.

Lesson 7 evaluation is complete. We will not start Lesson 8 until you explicitly say "Start Lesson 8".

Take your time practising the department-average comparison. It is the main conceptual gap worth revisiting.
