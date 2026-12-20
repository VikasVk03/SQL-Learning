# CHECK LESSON 8

```sql
USE company;

SHOW CREATE TABLE employee;

SELECT 
    p.employee_id, COUNT(*) AS profile_count
FROM
    employee_profiles AS p
GROUP BY p.employee_id
HAVING COUNT(*) > 1;

SELECT 
    p.profile_id, p.employee_id
FROM
    employee_profiles AS p
        LEFT JOIN
    employee AS e ON p.employee_id = e.id
WHERE
    e.id IS NULL;

SELECT 
    p.profile_id, p.employee_id
FROM
    employee AS e
        LEFT JOIN
    employee_profiles AS p ON e.id = p.employee_id
WHERE
    e.id IS NULL;


CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    salary DECIMAL(10 , 2 )
);

INSERT INTO employee_test
(age, salary)
VALUES
(25, 50000);  -- GIVE error

INSERT INTO employee_test
(name, age, salary)
VALUES
('Rahul', 25, 50000);

INSERT INTO employee_test
(name)
VALUES
(NULL);

INSERT INTO employee_test
(name)
VALUES
("");

SELECT 
    *
FROM
    employee_test;

DROP TABLE employee_test;

CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);

INSERT INTO employee_test
(name, email)
VALUES
('Rahul', 'rahul@example.com');

INSERT INTO employee_test
(name, email)
VALUES
('Priya', 'rahul@example.com');

DROP TABLE employee_test;

CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO employee_test 
(id, name)
VALUES
(1, 'RAHUL');

INSERT INTO employee_test
(id, name)
VALUES
(1, "PRIYA");

DROP TABLE employee_test;

CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    status VARCHAR(20) DEFAULT 'Active'
);

INSERT INTO employee_test
(name)
VALUES
('Rahul');

INSERT INTO employee_test
(name, status)
VALUES
('Priya', NULL);

SELECT 
    *
FROM
    employee_test;

DROP TABLE employee_test;

CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT CHECK (age >= 18),
    salary DECIMAL(10 , 2 ) CHECK (salary >= 0)
);

INSERT INTO employee_test
(name, age, salary)
VALUES
('Rahul', 25, 50000);

INSERT INTO employee_test
(name, age, salary)
VALUES
('Amit', 15, 50000);

SHOW CREATE TABLE employee;
SHOW CREATE TABLE employee_profiles;

SELECT 
    p.profile_id, p.employee_id, p.email
FROM
    employee_profiles AS p
        LEFT JOIN
    employee AS e ON p.employee_id = e.id
WHERE
    e.id IS NULL;

SELECT 
    p.profile_id AS child_table,
    p.employee_id AS foreign_key,
    e.id AS parent_table
FROM
    employee AS e
        LEFT JOIN
    employee_profiles AS p ON e.id = p.employee_id
WHERE
    p.employee_id IS NULL;

SELECT 
    employee_id, COUNT(*) AS profile_count
FROM
    employee_profiles
GROUP BY employee_id
HAVING COUNT(*) >= 1;

ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);

ALTER TABLE employee_profiles
ADD CONSTRAINT uq_employee_profiles
UNIQUE (employee_id);

ALTER TABLE employee
MODIFY name VARCHAR(100) NOT NULL;

SELECT * FROM employee;

ALTER TABLE employee
MODIFY department VARCHAR(100) NOT NULL FIRST;

ALTER TABLE employee
MODIFY department VARCHAR(100) NOT NULL AFTER age;

ALTER TABLE employee
ADD CONSTRAINT uq_employee_email
UNIQUE (email);  -- not executed as no email column

ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);

ALTER TABLE employee_profiles
DROP FOREIGN KEY fk_employee_profiles;

ALTER TABLE employee_profiles
DROP INDEX uq_employee_profiles;

ALTER TABLE employee
DROP CHECK chk_employee_salary;

SHOW ENGINE INNODB STATUS;

-- exercise

-- 1. primary key - it is given to column that uniquely idetifies the column in table, unique is give to column that required to remove or avoid duplication, not null is given when we do not want value should be absent
-- 2. 
ALTER TABLE employee
ADD CONSTRAINT chk_salary
CHECK (salary >= 0);
-- 3. first query gives error for inserting null value, second query does not give error and '' is inserted in row.
-- 4. 
SELECT 
	employee_id,
    COUNT(*) AS employee_count
FROM employee_profiles
GROUP BY employee_id
HAVING employee_count > 0;
-- 5. 
SELECT e.*, p.*
FROM employee AS e
LEFT JOIN employee_profiles AS p
ON e.id = p.employee_id
WHERE p.employee_id IS NULL;
-- 6. 
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profiles
FOREIGN KEY (employee_id)
REFERENCES employee(id);
-- 7. first query, does not specify what to do when parent row is deleted what happen to child row which can result into orphan record, second query specify on deleting parent row also delete child row.
-- 8. we will apply UNIQUE constraint for employee_id and it will referenced with foreign key pointing to employee table primary key. 

-- mini quize
-- 1. UNIQUE allows multiple NULL values as it is not treated as ordinary value for uniqueness.
-- 2. foreign key establishes relation with another table's primary key .. one table contains only one primary key that uniquely identifies table, but any table can contain multiple foreign key for forming relations
-- 3. NO we cannot insert new record employee_id = 10 if it does not have existing  parent record row. 
-- 4. ON DELETE CASECADE - if parent recorded is deleted then child record is also deleted, and ON DELETE SET NULL - it set child row record to NULL if parent row record is deleted
-- 5. yes employee_profiles can contain duplicates as FOREIGN KEY does not enforce uniqueness by default, it only forms relation with primary key of another table, we have add UNIQUE CONSTRAINT for that

```

# CHATGPT response

Excellent work. You've covered almost all the important concepts in Lesson 8, and I can see that you're not just copying queries—you are experimenting with constraints, deliberately triggering errors, and checking how MySQL behaves.

Your understanding is improving. Let's evaluate your work carefully, especially the mistakes that are important in real database development.
Lesson 8 — Practical evaluation
Your performance
Conceptual understanding
Very good

SQL syntax and execution
Good

Database relationship design
Good

Error diagnosis
Needs practice


1. Evaluate your daily queries
A. Checking duplicate employee profiles
You initially wrote:
SELECT
    p.employee_id,
    COUNT(*) AS profile_count
FROM employee_profiles AS p
GROUP BY p.employee_id
HAVING COUNT(*) > 1;


Correct
This correctly identifies employees with more than one profile.

But later, you wrote:
SELECT
    employee_id,
    COUNT(*) AS profile_count
FROM employee_profiles
GROUP BY employee_id
HAVING COUNT(*) >= 1;


Incorrect condition for this task
Why?

Every existing employee_id group has at least one record. Therefore, this query returns practically every employee represented in the profile table.

Remember:
- COUNT(*) > 1 → duplicate groups.
- COUNT(*) = 1 → exactly one profile.
- COUNT(*) >= 1 → one or more profiles.
B. Finding orphan profiles
Your query:
SELECT
    p.profile_id,
    p.employee_id,
    p.email
FROM employee_profiles AS p
LEFT JOIN employee AS e
    ON p.employee_id = e.id
WHERE e.id IS NULL;


Correct
Excellent use of LEFT JOIN.

You also tried the reverse:
SELECT
    p.profile_id,
    p.employee_id
FROM employee AS e
LEFT JOIN employee_profiles AS p
    ON e.id = p.employee_id
WHERE e.id IS NULL;


Incorrect
The problem is that employee is the left table. A LEFT JOIN preserves all its rows, so e.id will not become NULL for an existing employee.

To find employees without profiles, check the right table:
SELECT
    e.id,
    e.name
FROM employee AS e
LEFT JOIN employee_profiles AS p
    ON e.id = p.employee_id
WHERE p.employee_id IS NULL;


You later wrote this correctly. Good correction!

Remember this rule:
- Finding child records without parents → child LEFT JOIN parent, filter parent key IS NULL.
- Finding parents without children → parent LEFT JOIN child, filter child key IS NULL.
2. Your constraint experiments
Experiment	Result
NOT NULL without providing name	Correctly tested
Inserting NULL into NOT NULL	Correctly tested
Inserting empty string	Correctly understood
Duplicate UNIQUE email	Correctly tested
Duplicate PRIMARY KEY	Correctly tested
DEFAULT value	Correctly tested
Explicit NULL with DEFAULT	Correctly understood
CHECK age >= 18	Correctly tested
You understood an important distinction:
name VARCHAR(100) NOT NULL


allows an empty string:
INSERT INTO employee_test (name)
VALUES ('');


But it rejects:
INSERT INTO employee_test (name)
VALUES (NULL);


Also, your understanding of DEFAULT is correct: explicitly inserting NULL does not cause the DEFAULT value to be applied.

One detail to remember: your CHECK constraint on age allows NULL unless you also specify NOT NULL.
3. Your ALTER TABLE operations
You performed:
ALTER TABLE employee
MODIFY name VARCHAR(100) NOT NULL;


Correct syntax.

You then performed:
ALTER TABLE employee
MODIFY department VARCHAR(100) NOT NULL FIRST;


And:
ALTER TABLE employee
MODIFY department VARCHAR(100) NOT NULL AFTER age;


Both are valid MySQL syntax. The second operation changes the column's position again, placing it after age.

Remember that MODIFY changes a column definition. It is not merely a way to move a column.

Professional observation: Before modifying an existing column to NOT NULL, check for existing NULL values. Otherwise, the alteration can fail.
SELECT *
FROM employee
WHERE name IS NULL;


4. Important mistake: Foreign key constraint names
You first executed:
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);


Then you attempted to add another foreign key with the same name:
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);


The second statement should fail because the constraint name already exists.

Later, you attempted:
ALTER TABLE employee_profiles
DROP FOREIGN KEY fk_employee_profiles;


But the original constraint name was:
fk_employee_profile


Notice the difference:
- fk_employee_profile
- fk_employee_profiles
The second has an additional s.

MySQL requires the exact constraint name.

To inspect your actual foreign keys, run:
SELECT
    CONSTRAINT_NAME,
    TABLE_NAME,
    COLUMN_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'company'
AND TABLE_NAME = 'employee_profiles'
AND REFERENCED_TABLE_NAME IS NOT NULL;


This is a useful professional-level query because it lets you inspect relationships through MySQL metadata.

Also, you added:
ALTER TABLE employee_profiles
ADD CONSTRAINT uq_employee_profiles
UNIQUE (employee_id);


This is correct for enforcing at most one profile per employee.

Your earlier observation about foreign keys was exactly right: a foreign key alone does not prevent multiple child rows from referencing the same parent.
5. Exercise evaluation
Exercise	Evaluation	Feedback
Q1. PK, UNIQUE, NOT NULL	Correct	Good definitions
Q2. CHECK salary	Correct	Valid SQL
Q3. NULL vs empty string	Correct	Excellent
Q4. Find duplicate profiles	Incorrect	Use HAVING COUNT(*) > 1, not > 0
Q5. Find employees without profiles	Correct	Correct LEFT JOIN logic
Q6. Add foreign key	Correct	Correct syntax, but avoid adding it twice
Q7. CASCADE vs default behavior	Partially correct	Important correction below
Q8. One profile per employee	Correct	UNIQUE + FOREIGN KEY
Important correction to Q7
You wrote that without specifying an action, deleting a parent could result in an orphan record.

That's not correct.

With MySQL InnoDB, when you omit ON DELETE, the default restrictive behavior prevents deleting a parent row if matching child records exist.

For example:
FOREIGN KEY (employee_id)
REFERENCES employee(id)


This does not permit deletion that would leave an invalid child reference.

Compare:
FOREIGN KEY (employee_id)
REFERENCES employee(id)


The parent deletion is restricted if dependent records exist.
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE CASCADE


The parent deletion also deletes matching child records.

This distinction is particularly important in production systems.
6. Mini quiz evaluation
Question Result Explanation
Q1. UNIQUE and NULL	Correct	MySQL permits multiple NULLs in a UNIQUE column.
Q2. PK vs FK	Correct	Good explanation of identity versus relationship.
Q3. Nonexistent parent	Correct	FK rejects the insertion.
Q4. CASCADE vs SET NULL	Correct	Correct distinction.
Q5. Multiple profiles	Correct	UNIQUE is required to prevent duplicates.
One refinement for Q2: a table can contain multiple foreign key constraints, and a foreign key may reference a suitable UNIQUE key as well as a primary key.
7. Final verification on your actual database
You have attempted to add the foreign key and UNIQUE constraint. Before we consider the practical database work complete, I want you to verify what actually exists now.

Run these queries:
USE company;

SHOW CREATE TABLE employee_profiles;

SHOW INDEX FROM employee_profiles;

SELECT
    employee_id,
    COUNT(*) AS profile_count
FROM employee_profiles
GROUP BY employee_id
HAVING COUNT(*) > 1;


What we're checking:

1. SHOW CREATE TABLE — whether both constraints are present.
2. SHOW INDEX — whether the UNIQUE index exists.
3. Duplicate query — whether the data satisfies the one-profile-per-employee rule.

If both constraints were successfully added, you should see:

- fk_employee_profile referencing employee(id).
- A UNIQUE index on employee_id.
- No duplicate employee IDs in the profile table.
Do not try adding the constraints again if they already exist.
Final assessment
You have understood the major concepts of Lesson 8. Your strongest work was testing constraints directly in MySQL and understanding why a foreign key and UNIQUE constraint solve different problems.

The areas to improve are:

- Reading LEFT JOIN results carefully.
- Understanding default foreign-key deletion behavior.
- Managing constraint names accurately.
- Writing precise HAVING conditions.
Lesson 8 is practically complete, subject to the final database verification above.

We will stay on Lesson 8 until you are satisfied. I won't start Lesson 9 unless you explicitly command:

Start Lesson 9.
