# **Lesson 8: Constraints + Foreign Keys**

Starting Lesson 8

&#x20;Database design and data integrity

In Lessons 1–7, you learned how to insert, retrieve, filter, modify, delete, sort, aggregate and combine data.

Now we're going to learn something equally important:

**How do we prevent incorrect data from entering a database in the first place?**

Imagine you're building an employee management application.

You have two tables:

1. `employee` — stores employee information.
2. `employee_profiles` — stores additional employee information.

What happens if someone tries to:

- Insert an employee without a name?
- Insert two employees with the same email?
- Insert a profile for an employee who doesn't exist?
- Insert a negative salary?
- Delete an employee who still has related profile records?

SQL constraints help protect your database from these situations.

We'll use your existing `employee` and `employee_profiles` tables throughout this lesson.

# **Part 1 — Understanding constraints**

## **1. What is a constraint?**

### **Simple definition**

A constraint is a rule applied to a database table or column to control what data can be stored.

For example:

- An employee must have a name.
- An employee ID must be unique.
- An employee's salary cannot be negative.
- An employee profile must belong to an existing employee.

### **Technical definition**

A constraint is a database-level integrity rule enforced by the database management system to maintain the validity, consistency and reliability of stored data.

### **Why do we need constraints?**

Imagine your application has a registration form.

Your frontend validates:

```sql
Name: Rahul
Email: rahul@example.com
```

But what if someone bypasses your frontend and directly sends a request to your backend?

Or what if another developer writes a backend API that accidentally inserts duplicate data?

Frontend validation alone cannot protect your database.

You can validate in:

1. Frontend.
2. Backend.
3. Database.

The database should enforce the rules that must always remain true, regardless of which application or user accesses it.

**Three layers of validation**

**Frontend validation**

Improves user experience and catches simple mistakes.

**Backend validation**

Checks business rules and validates incoming requests.

**Database constraints**

Enforces data integrity even when requests come from different applications.

# **Part 2 — Types of SQL constraints**

The important constraints we'll learn are:

| Constraint    | Purpose                                  |
| ------------- | ---------------------------------------- |
| `NOT NULL`    | Prevents NULL values                     |
| `UNIQUE`      | Prevents duplicate values                |
| `PRIMARY KEY` | Uniquely identifies each row             |
| `FOREIGN KEY` | Enforces relationships between tables    |
| `CHECK`       | Enforces a condition on values           |
| `DEFAULT`     | Supplies a value when one isn't provided |

Let's understand each one.

## **2. NOT NULL constraint**

### **Definition**

`NOT NULL` ensures that a column cannot store a NULL value.

Remember from Lesson 2:

NULL means missing or unknown information. It is not the same as zero or an empty string.

### **Syntax**

```sql
CREATE TABLE table_name (
    column_name datatype NOT NULL
);
```

### **Example**

Imagine a new employee must always have a name.

```sql
CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    salary DECIMAL(10,2)
);
```

Now try:

```sql
INSERT INTO employee_test (age, salary)
VALUES (25, 50000);
```

Rejected

MySQL rejects this insertion because `name` is mandatory and you haven't supplied a value.

Correct:

```sql
INSERT INTO employee_test (name, age, salary)
VALUES ('Rahul', 25, 50000);
```

### **Important distinction**

These are different:

```sql
INSERT INTO employee_test (name)
VALUES (NULL);
```

```sql
INSERT INTO employee_test (name)
VALUES ('');
```

The first attempts to insert NULL and is rejected.

The second inserts an empty string. `NOT NULL` does not prevent empty strings.

If you want to prevent blank names as well, you need additional validation, potentially a `CHECK` constraint.

### **When to use NOT NULL**

Use it when the value is mandatory for a valid record.

Examples:

- Employee name
- Product name
- Order creation date
- Customer ID
- Payment status

Don't use it blindly for fields that may legitimately be unknown.

## **3. UNIQUE constraint**

### **Definition**

`UNIQUE` prevents duplicate values in a column or combination of columns.

Example: Two employees should not share the same company email address.

### **Syntax**

```sql
CREATE TABLE table_name (
    column_name DataType UNIQUE
);
```

### **Example**

```sql
CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);
```

Insert the first employee:

```sql
INSERT INTO employee_test (name, email)
VALUES ('Rahul', 'rahul@example.com');
```

Insert another employee with the same email:

```sql
INSERT INTO employee_test (name, email)
VALUES ('Priya', 'rahul@example.com');
```

Rejected

MySQL rejects the duplicate email because of the UNIQUE constraint.

### **Can UNIQUE allow NULL?**

In MySQL, a UNIQUE index generally allows multiple NULL values because NULL is not treated as an ordinary equal value for uniqueness.

For example, a UNIQUE email column can contain:

| id  | name  | email              |
| --- | ----- | ------------------ |
| 1   | Rahul | rahul\@example.com |
| 2   | Priya | priya\@example.com |
| 3   | Amit  | NULL               |
| 4   | Neha  | NULL               |

This is allowed.

If you want every employee to have a unique email, combine:

```sql
email VARCHAR(150) NOT NULL UNIQUE
```

### **UNIQUE on multiple columns**

This is important.

Suppose you have a table that records which employee is assigned to which project.

You might want to prevent the same employee from being assigned to the same project twice, but allow different employees to work on the same project.

You can use a composite UNIQUE constraint:

```sql
UNIQUE (employee_id, project_id)
```

This means the combination must be unique.

| employee_id | project_id | Allowed?                   |
| ----------- | ---------- | -------------------------- |
| 1           | 101        | Yes                        |
| 1           | 102        | Yes                        |
| 2           | 101        | Yes                        |
| 1           | 101        | No — duplicate combination |

We'll revisit composite keys when we work with more complex relationships.

## **4. PRIMARY KEY constraint**

### **Definition**

A primary key uniquely identifies every row in a table.

Think of it as the permanent identity of a database record.

For your employee table:

| id  | name  |
| --- | ----- |
| 1   | Rahul |
| 2   | Priya |
| 3   | Amit  |

The `id` identifies each employee.

### **Syntax**

```sql
CREATE TABLE employee_test (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

With automatic ID generation:

```sql
CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```

### **Primary key rules**

A primary key:

1. Must be unique.
2. Cannot contain NULL.
3. A table can have only one primary key constraint.
4. Can consist of one column or multiple columns.
5. Is used to identify a particular row.

### **Example**

```sql
INSERT INTO employee_test (id, name)
VALUES (1, 'Rahul');
```

Now try:

```sql
INSERT INTO employee_test (id, name)
VALUES (1, 'Priya');
```

Rejected because ID 1 already exists.

### **PRIMARY KEY vs UNIQUE**

| Feature          | PRIMARY KEY             | UNIQUE                                    |
| ---------------- | ----------------------- | ----------------------------------------- |
| Duplicate values | Not allowed             | Not allowed                               |
| NULL values      | Not allowed             | Multiple NULLs generally allowed in MySQL |
| Number per table | One constraint          | Multiple allowed                          |
| Main purpose     | Identify each row       | Enforce uniqueness                        |
| Index            | Creates a primary index | Creates a unique index                    |

### **Important: Primary key vs AUTO_INCREMENT**

These are not the same thing.

```sql
id INT PRIMARY KEY
```

Defines uniqueness and row identity.

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

Does that and also lets MySQL generate an ID automatically when you omit it.

`AUTO_INCREMENT` is a MySQL feature, not a general SQL-standard requirement.

# **Part 3 — DEFAULT constraint**

## **5. What is DEFAULT?**

### **Simple definition**

`DEFAULT` supplies a predefined value when an INSERT statement does not provide a value for that column.

Imagine every new employee should automatically receive the status `Active`.

Instead of passing that value from every backend request, the database can provide it.

### **Syntax**

```sql
column_name datatype DEFAULT value
```

### **Example**

```sql
CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    status VARCHAR(20) DEFAULT 'Active'
);
```

Insert without status:

```sql
INSERT INTO employee_test (name)
VALUES ('Rahul');
```

Expected Output:

| id  | name  | status |
| --- | ----- | ------ |
| 1   | Rahul | Active |

MySQL supplies `Active`.

### **What if you explicitly insert NULL?**

```sql
INSERT INTO employee_test (name, status)
VALUES ('Priya', NULL);
```

If `status` is nullable, the explicit NULL is stored. The DEFAULT is not applied just because you supplied NULL.

**Important difference:**

- Omit the column → DEFAULT can apply.
- Explicitly provide NULL → NULL is inserted if permitted.

### **Real-world uses**

| Column      | Possible default  |
| ----------- | ----------------- |
| status      | Active            |
| is_verified | 0                 |
| created_at  | CURRENT_TIMESTAMP |
| retry_count | 0                 |
| quantity    | 0                 |

For timestamps:

```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

MySQL-specific date/time defaults can be useful for automatically recording creation time.

# **Part 4 — CHECK constraint**

## **6. What is CHECK?**

### **Simple definition**

`CHECK` ensures that a value satisfies a condition before MySQL accepts the row.

For example:

- Age cannot be negative.
- Salary cannot be negative.
- Quantity must be greater than zero.
- Discount percentage must be between 0 and 100.

### **Syntax**

```sql
CHECK (condition)
```

### **Example**

```sql
CREATE TABLE employee_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT CHECK (age >= 18),
    salary DECIMAL(10,2) CHECK (salary >= 0)
);
```

Try:

```sql
INSERT INTO employee_test (name, age, salary)
VALUES ('Rahul', 25, 50000);
```

Accepted.

Try:

```sql
INSERT INTO employee_test (name, age, salary)
VALUES ('Amit', 15, 50000);
```

Rejected because:

```sql
CHECK (age >= 18)
```

is not satisfied.

### **Multiple conditions**

```sql
CHECK (salary >= 0 AND salary <= 1000000)
```

You can also use a range:

```sql
CHECK (age BETWEEN 18 AND 65)
```

### **Important MySQL version detail**

Older MySQL versions parsed CHECK constraints but did not enforce them. MySQL began enforcing CHECK constraints in version 8.0.16.

So when working with MySQL, be aware of the server version.

### **What happens with NULL?**

This is an important detail.

```sql
age INT CHECK (age >= 18)
```

A NULL age can pass the CHECK because the expression evaluates to UNKNOWN rather than FALSE.

If age must always exist and be at least 18, use:

```sql
age INT NOT NULL CHECK (age >= 18)
```

This combines two rules.

# **Part 5 — FOREIGN KEY**

This is the most important topic in Lesson 8.

## **7. What is a foreign key?**

### **Simple definition**

A foreign key connects two tables by ensuring that a value in one table refers to an existing row in another table.

Let's use your existing tables.

`employee`:

| id  | name  | department |
| --- | ----- | ---------- |
| 1   | Rahul | Technology |
| 2   | Priya | HR         |
| 3   | Amit  | Technology |
| 4   | Neha  | Senior     |

`employee_profiles`:

| profile_id | employee_id | email              | city      |
| ---------- | ----------- | ------------------ | --------- |
| 1          | 1           | rahul\@example.com | Mumbai    |
| 2          | 2           | priya\@example.com | Delhi     |
| 3          | 3           | amit\@example.com  | Pune      |
| 4          | 4           | neha\@example.com  | Bangalore |

Notice:

- `employee.id` identifies an employee.
- `employee_profiles.employee_id` tells us which employee owns the profile.

The relationship is:

**Relationship between your tables**

**employee**

Parent table

id (PRIMARY KEY)

name

department

salary

**employee_profiles**

Child table

profile_id (PRIMARY KEY)

employee_id (FOREIGN KEY)

email

city

employee_profiles.employee_id references employee.id

### **Technical definition**

A foreign key is a constraint that enforces referential integrity by requiring values in a child table's referencing column(s) to match an eligible key in a parent table, subject to NULL and referential-action rules.

### **What problem does it solve?**

Without a foreign key, you could insert:

```sql
INSERT INTO employee_profiles
(employee_id, email, city, experience_years)
VALUES
(999, 'unknown@example.com', 'Mumbai', 3);
```

But employee ID 999 might not exist in the `employee` table.

You would have a profile that belongs to nobody.

This is called an **orphan record**.

An *orphan record* in SQL is a row in a child table whose foreign key points to a primary key that no longer exists (or never existed) in the parent table. This breaks referential integrity and usually happens when foreign key constraints are missing or temporarily disabled during deletes and imports. 

How to Find Orphan Records

You can identify orphaned rows using either a LEFT JOIN or a NOT EXISTS subquery.

1. Using LEFT JOIN (Most common)

```sql
SELECT c.*
FROM child_table c
LEFT JOIN parent_table p ON c.parent_id = p.id
WHERE p.id IS NULL 
  AND c.parent_id IS NOT NULL;
```

Use code with caution.
Note: Checking c.parent_id IS NOT NULL prevents rows with intentionally unassigned (NULL) foreign keys from being misidentified as orphans.

1. Using NOT EXISTS (Often faster on large tables)

```sql
SELECT c.*
FROM child_table c
WHERE c.parent_id IS NOT NULL
  AND NOT EXISTS (
      SELECT 1 
      FROM parent_table p 
      WHERE p.id = c.parent_id
  );
```

Use code with caution.

How to Clean Up Orphan Records

Once you verify the records aren't needed, you can delete them using NOT EXISTS:

```sql
DELETE FROM child_table
WHERE parent_id IS NOT NULL
  AND NOT EXISTS (
      SELECT 1 
      FROM parent_table p 
      WHERE p.id = child_table.parent_id
  );
```

Use code with caution.
(Alternatively, if the records are still valuable, you can assign them to a placeholder parent record or set their foreign key to NULL if your schema allows it).

How to Prevent Them

• Enforce Foreign Key Constraints. Define explicit FOREIGN KEY relationships in your schema so the database blocks any deletion or update that would leave child rows stranded. 
• Use Cascading Rules. Add ON DELETE CASCADE to automatically delete child records when a parent is deleted, or ON DELETE SET NULL to clear the reference safely.
• Disallow NULL Foreign Keys (Optional). Add a NOT NULL constraint to the foreign key column if every child row must always belong to a parent.

A foreign key prevents this kind of invalid relationship.

## **8. Foreign key syntax**

```sql
CREATE TABLE child_table (
    child_id INT PRIMARY KEY,
    parent_id INT,

    CONSTRAINT fk_name
    FOREIGN KEY (parent_id)
    REFERENCES parent_table(parent_id)
);
```

Let's understand every part:

| Keyword       | Meaning                                    |
| ------------- | ------------------------------------------ |
| `CONSTRAINT`  | Declares a named constraint                |
| `fk_name`     | Name assigned to the constraint            |
| `FOREIGN KEY` | Identifies the referencing column          |
| `(parent_id)` | Column in the child table                  |
| `REFERENCES`  | Identifies the referenced table and column |

Example:

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
```

This says:

> Every non-NULL employee_id in employee_profiles must match an existing employee.id.

# **Part 6 — Create a foreign key in your existing database**

Now we'll apply this to your real practice tables.

Before modifying anything, we must inspect the current structure.

**Don't run ALTER TABLE yet. First execute these queries.**

### **Step 1: Inspect your tables**

```sql
USE company;

SHOW CREATE TABLE employee;

SHOW CREATE TABLE employee_profiles;

```

Why?

We need to check:

- Is `employee.id` a PRIMARY KEY or UNIQUE?
- Is `employee_profiles.employee_id` the same data type as `employee.id`?
- Are both tables using InnoDB?
- Does a foreign key already exist?

For a foreign key in MySQL, the referenced column must be appropriately indexed, usually as a PRIMARY KEY or UNIQUE key. The referencing and referenced column definitions must also be compatible.

### **Step 2: Check for orphan records**

Execute:

```sql
SELECT
    p.profile_id,
    p.employee_id,
    p.email
FROM employee_profiles AS p
LEFT JOIN employee AS e
    ON p.employee_id = e.id
WHERE e.id IS NULL;
```

What does this query do?

- `LEFT JOIN` retains every profile.
- Matching employee records are attached.
- `WHERE e.id IS NULL` identifies profiles without a matching employee.

Expected Output if your data is valid:

No rows returned

### **Step 3: Check for duplicate employee profiles**

Remember the earlier observation: your current design allows multiple profiles for the same employee.

Run:

```sql
SELECT
    employee_id,
    COUNT(*) AS profile_count
FROM employee_profiles
GROUP BY employee_id
HAVING COUNT(*) > 1;
```

Expected Output if every employee has at most one profile:

No rows returned

### **Step 4: Add the foreign key**

If the structure and validation queries are satisfactory, and the referenced ID is a primary or unique key, you can add:

```sql
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);
```

Now MySQL enforces the relationship.

### **Step 5: Add UNIQUE to enforce one profile per employee**

If your intended business rule is exactly one profile per employee, add:

```sql
ALTER TABLE employee_profiles
ADD CONSTRAINT uq_employee_profile
UNIQUE (employee_id);
```

This is an additional rule.

Understand the distinction:

- Foreign key: the employee must exist.
- UNIQUE: an employee can have at most one profile.

Together, they enforce the intended one-to-one relationship from the profile side.

**One-to-one clarification:** This design permits an employee to have no profile or one profile. It does not force every employee to have a profile. Requiring every employee to have a profile is a separate business requirement.

# **Part 7 — Relationship types**

You learned JOINs in Lesson 6. Now let's connect JOINs with database relationships.

There are three common relationship types.

## **9. One-to-one relationship**

One employee has at most one profile.

```sql
Employee 1  ─────  Profile 1
Employee 2  ─────  Profile 2
Employee 3  ─────  Profile 3
```

Example: One employee record and one employee profile.

To enforce it:

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id),

UNIQUE (employee_id)
```

## **10. One-to-many relationship**

One customer can have many orders.

```sql
Customer 1 ───── Order 101
            ├──── Order 102
            └──── Order 103
```

The foreign key belongs in the child table:

```sql
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_amount DECIMAL(10,2),

    CONSTRAINT fk_order_customer
    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

Notice that `customer_id` is not UNIQUE.

One customer can appear in multiple orders.

## **11. Many-to-many relationship**

Many students can enrol in many courses.

```sql
Student 1 ─── Course A
          └── Course B

Student 2 ─── Course A
          └── Course C
```

We use a junction table (also called a bridge or associative table).

Example:

```sql
CREATE TABLE student_courses (
    student_id INT NOT NULL,
    course_id INT NOT NULL,

    PRIMARY KEY (student_id, course_id)
);
```

In a complete design, both columns would reference their respective parent tables using foreign keys.

The composite primary key prevents the same student-course combination from being inserted twice.

We won't build those additional tables in your practice database today. The important thing is understanding why a junction table is needed.

# **Part 8 — Referential actions**

## **12. What happens when a parent row is deleted or updated?**

Imagine:

`employee` contains:

| id  | name  |
| --- | ----- |
| 1   | Rahul |
| 2   | Priya |

`employee_profiles` contains:

| profile_id | employee_id |
| ---------- | ----------- |
| 1          | 1           |
| 2          | 2           |

Now suppose someone tries:

```sql
DELETE FROM employee
WHERE id = 1;
```

What should MySQL do with Rahul's profile?

There are different policies.

### **A. RESTRICT**

Prevents deleting the parent while matching child rows exist.

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE RESTRICT
```

This protects the child record.

In MySQL InnoDB, RESTRICT is the default behavior when no delete action is specified.

### **B. CASCADE**

Deleting the parent also deletes its matching child records.

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE CASCADE
```

For example:

```sql
Delete employee ID 1
       ↓
Delete profile belonging to employee ID 1
```

Use this only when deleting the parent should genuinely delete its dependent data.

### **C. SET NULL**

Deleting the parent sets the child foreign key to NULL.

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE SET NULL
```

For this to work, `employee_id` must permit NULL.

Your current `employee_profiles.employee_id` is `NOT NULL`, so you cannot use this action without changing that design.

### **D. NO ACTION**

In MySQL InnoDB, `NO ACTION` behaves like `RESTRICT`: the operation is rejected if it would violate referential integrity.

### **Comparison**

| Action    | What happens when parent is deleted?          |
| --------- | --------------------------------------------- |
| RESTRICT  | Reject deletion if child records exist        |
| CASCADE   | Delete matching child records                 |
| SET NULL  | Set child foreign key to NULL                 |
| NO ACTION | Same practical behavior as RESTRICT in InnoDB |

### **What about ON UPDATE?**

You can also control what happens when the referenced parent key changes.

Example:

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON UPDATE CASCADE
```

If the parent ID changes, MySQL updates the matching child foreign key values.

In most applications, primary IDs are stable and aren't changed. Nevertheless, you should understand this behavior.

**My recommendation for your employee database:** Start with the default restrictive behavior. Don't use CASCADE simply because it is convenient. Employee records and profiles may need to be retained for historical or audit purposes.

# **Part 9 — ALTER TABLE and constraints**

## **13. Adding and removing constraints**

You already learned `ALTER TABLE` is used to change table structure.

Let's connect it to constraints.

### **Add NOT NULL**

```sql
ALTER TABLE employee
MODIFY name VARCHAR(100) NOT NULL;
```

Before doing this on an existing table, ensure there are no NULL names.

---
In SQL, `MODIFY` is a sub-command used inside an ALTER TABLE statement to change the definition of an existing column without deleting the column or losing its existing data.
Think of ALTER TABLE as opening the blueprint of your table, and MODIFY as editing the settings of one specific column.

What MODIFY Can Do

You use MODIFY when you want to keep the column's name the same, but change its rules or format:

- **Change the data type**: e.g., changing a column from INT (whole numbers) to DECIMAL(10,2) (numbers with decimals).
- **Change the size/length**: e.g., expanding VARCHAR(50) to VARCHAR(100) so it can hold longer text.
- **Add or remove constraints**: e.g., adding NOT NULL (so the field cannot be left blank) or setting a DEFAULT value.
- **Change column position (MySQL)**: You can append FIRST or AFTER column_name to reorder where the column sits in the table.

Basic Syntax

```sql
ALTER TABLE table_name
MODIFY column_name new_data_type [new_constraints];
```

Use code with caution.

Key Rules to Remember

- **You must restate the full definition**: Even if you only want to add NOT NULL to a column, you still have to write its data type (VARCHAR(100)) again. MODIFY replaces the old column definition with the new one you provide.
- **Database support**: MODIFY is standard in MySQL, MariaDB, and Oracle. Other databases like PostgreSQL and SQL Server use ALTER COLUMN instead to do the exact same job.
Would you like to see more examples of MODIFY (like setting a DEFAULT value or reordering columns), or how MODIFY compares to ADD and DROP?

Here are practical examples of MODIFY for setting defaults, changing data types, and reordering columns.
(Note: Reordering columns directly inside ALTER TABLE is a feature specific to MySQL and MariaDB.)

1. Reordering Columns (FIRST and AFTER)

You can move an existing column to the very beginning of a table or place it right after another specific column.

- **Move to the first position**:

```sql
ALTER TABLE employee
MODIFY name VARCHAR(100) NOT NULL FIRST;
```

- **Move after a specific column**:

```sql
ALTER TABLE employee
MODIFY name VARCHAR(100) NOT NULL AFTER emp_id;
```

`Important catch: When using MODIFY to reorder a column, you must still include its full data type and constraints (VARCHAR(100) NOT NULL). If you leave them out, the query will fail or wipe out your existing constraints.`

2. Other Common MODIFY Examples

- **Adding a DEFAULT value**:
If no value is provided during an INSERT, the database automatically fills in 'Pending'.

```sql
ALTER TABLE employee
MODIFY status VARCHAR(20) NOT NULL DEFAULT 'Pending';
```


- **Changing a data type (e.g., whole numbers to decimals)**:
Useful when upgrading a salary column from INT to support cents/paise.

```sql
ALTER TABLE employee
MODIFY salary DECIMAL(10, 2) NOT NULL;
```

- **Removing a NOT NULL constraint (making a column optional)**:
Simply omit NOT NULL when rewriting the column's definition.

```sql
ALTER TABLE employee
MODIFY middle_name VARCHAR(50);
```

What if you aren't using MySQL/MariaDB?

Databases like PostgreSQL, SQL Server, and Oracle do not allow direct column reordering with MODIFY. In those systems, developers either:

1. Specify the desired column order in their SELECT query (e.g., SELECT emp_id, name, salary FROM employee;), which is considered best practice.
2. Create a brand-new table with the columns in the desired order, copy the data over, and rename the table.
Would you like to see how ADD and DROP work inside ALTER TABLE, or how to combine multiple MODIFY changes into a single query?


---

### **Add UNIQUE**

```sql
ALTER TABLE employee
ADD CONSTRAINT uq_employee_email
UNIQUE (email);
```

This requires an `email` column to exist and existing data not to violate uniqueness. Your current employee table doesn't have an email column, so don't execute this query on it.

### **Add CHECK**

```sql
ALTER TABLE employee
ADD CONSTRAINT chk_employee_salary
CHECK (salary >= 0);
```

### **Add FOREIGN KEY**

```sql
ALTER TABLE employee_profiles
ADD CONSTRAINT fk_employee_profile
FOREIGN KEY (employee_id)
REFERENCES employee(id);
```

### **Drop a constraint**

For a foreign key:

```sql
ALTER TABLE employee_profiles
DROP FOREIGN KEY fk_employee_profile;
```

For a UNIQUE index/constraint in MySQL:

```sql
ALTER TABLE employee_profiles
DROP INDEX uq_employee_profile;
```

For a CHECK constraint:

```sql
ALTER TABLE employee
DROP CHECK chk_employee_salary;
```

**Important:** Dropping a constraint removes the database rule. It does not automatically delete the rows that previously satisfied that rule.

# **Part 10 — Common mistakes**

## **14. Mistakes you should avoid**

| Mistake                                 | Why it is wrong                                 | Correction                             |
| --------------------------------------- | ----------------------------------------------- | -------------------------------------- |
| Creating FK without checking parent key | Referenced column must be appropriately indexed | Use PK or UNIQUE                       |
| Using incompatible column types         | FK columns must be compatible                   | Match definitions                      |
| Adding FK when orphan records exist     | Existing records violate the relationship       | Find and resolve orphans first         |
| Adding UNIQUE when duplicates exist     | Existing data violates uniqueness               | Check duplicates first                 |
| Using SET NULL on NOT NULL column       | NULL cannot be stored                           | Allow NULL or choose another action    |
| Using CASCADE blindly                   | Parent deletion may remove important data       | Choose actions based on business rules |
| Assuming UNIQUE means NOT NULL          | UNIQUE can permit multiple NULL values          | Combine with NOT NULL if required      |
| Assuming CHECK handles NULL             | UNKNOWN doesn't violate a CHECK                 | Combine with NOT NULL if required      |

### **A useful diagnostic query**

When adding a foreign key fails, inspect:

```sql
SHOW ENGINE INNODB STATUS;
```

The latest foreign key error section can provide more information about why a constraint failed.

# **Part 11 — Best practices and real-world usage**

## **15. Industry practices**

### **1. Use primary keys for record identity**

For example:

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

Use a stable identifier rather than relying on names or other editable values.

### **2. Use NOT NULL for mandatory data**

Don't allow missing values for fields that are essential to a valid record.

### **3. Use UNIQUE for actual uniqueness requirements**

Examples:

- Company email.
- Username.
- Invoice number.
- External transaction reference.

Don't add UNIQUE simply because a value looks different in your sample data. It must be a genuine business rule.

### **4. Use foreign keys to maintain relationships**

If an order must belong to a customer, enforce that relationship in the database.

### **5. Indexing matters**

MySQL creates an index for a primary key and for a UNIQUE constraint. Foreign-key columns also need suitable indexes; InnoDB creates a supporting index when necessary.

Indexes can improve lookups, but they also add storage and write overhead. We'll study indexes properly in Lesson 10.

### **6. Do not rely only on frontend or backend validation**

Database constraints provide a final layer of protection.

### **7. Think about deletion carefully**

In real systems, you may need to preserve:

- Orders.
- Invoices.
- Payment history.
- Employee audit records.
- Customer transaction history.

Therefore, `ON DELETE CASCADE` isn't always the right choice.

# **Part 12 — Interview perspective**

## **Beginner questions**

**Q1. What is a constraint?**

A rule applied to a table or column to enforce data integrity.

**Q2. What is the difference between PRIMARY KEY and UNIQUE?**

Both prevent duplicates. A primary key cannot contain NULL, and only one primary key constraint exists per table. Multiple UNIQUE constraints are allowed.

**Q3. What is NOT NULL?**

It prevents NULL values in a column.

**Q4. What is DEFAULT?**

It supplies a value when an INSERT statement omits that column.

## **Intermediate questions**

**Q5. What is a foreign key?**

A constraint that ensures a child-table reference points to an existing eligible parent key.

**Q6. What is referential integrity?**

The consistency of relationships between related database records.

**Q7. Can a foreign key contain NULL?**

Yes, if the referencing column permits NULL and no other constraint prohibits it.

**Q8. What is the difference between CASCADE and RESTRICT?**

CASCADE propagates the parent deletion or update to related child records, whereas RESTRICT prevents an operation that would violate the relationship.

## **Advanced questions**

**Q9. Can two tables have a many-to-many relationship directly?**

Typically, we model it using a junction table with foreign keys referencing both parent tables.

**Q10. Why do we use UNIQUE with a foreign key to enforce one-to-one relationships?**

A foreign key alone allows multiple child rows to reference the same parent. UNIQUE prevents that.

**Q11. What happens when you insert a child record referencing a nonexistent parent?**

The foreign key rejects the operation.

**Q12. What is an orphan record?**

A child record whose reference does not point to an existing parent record.

# **Part 13 — Practical exercises**

Use your existing `employee` and `employee_profiles` tables. Do not create replacement tables for these exercises.

## **Before starting: inspect your actual schema**

Execute:

```sql
SHOW CREATE TABLE employee;
SHOW CREATE TABLE employee_profiles;
```

We'll use these results when adding constraints.

## **Beginner — 3 exercises**

**Q1.** Explain the difference between:

- `PRIMARY KEY`
- `UNIQUE`
- `NOT NULL`

Give one practical example for each.

**Q2.** Your employee table has a salary column.

Write an `ALTER TABLE` query to add a CHECK constraint ensuring that salary cannot be negative.

**Q3.** Explain what happens in these two INSERT statements if `name` is defined as `NOT NULL`:

```sql
INSERT INTO employee_test (name)
VALUES (NULL);
```

```sql
INSERT INTO employee_test (name)
VALUES ('');
```

## **Intermediate — 3 exercises**

**Q4.** Check whether `employee_profiles` contains duplicate `employee_id` values.

Write the SQL query.

**Q5.** Find all employee profiles whose `employee_id` does not exist in the `employee` table.

Write the query using LEFT JOIN.

**Q6.** Write an ALTER TABLE statement to add a foreign key named `fk_employee_profile` from:

```sql
employee_profiles.employee_id
```

to:

```sql
employee.id
```

Don't execute it until we've checked your table structure and data.

## **Advanced — 2 exercises**

**Q7.** Explain the difference between these two definitions:

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
```

and:

```sql
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE CASCADE
```

Use a realistic example.

**Q8.** Your company wants exactly one profile per employee, but an employee is allowed to exist without a profile.

What constraints would you apply to `employee_profiles.employee_id`?

Explain why each is needed.

# **Part 14 — Mini quiz**

Answer in your own words.

**Q1.** Can a UNIQUE column contain multiple NULL values in MySQL? Explain.

**Q2.** What is the difference between a foreign key and a primary key?

**Q3.** If employee ID 10 does not exist in the parent table, can you insert a profile with `employee_id = 10` when a foreign key is enforced?

**Q4.** What is the difference between `ON DELETE CASCADE` and `ON DELETE SET NULL`?

**Q5.** If `employee_profiles.employee_id` has a foreign key but no UNIQUE constraint, can two profiles refer to the same employee? Why?

# **Part 15 — Lesson 8 summary**

| Concept        | Remember                                                |
| -------------- | ------------------------------------------------------- |
| Constraint     | Rule enforced by the database                           |
| NOT NULL       | Prevents missing values                                 |
| UNIQUE         | Prevents duplicate non-NULL values                      |
| PRIMARY KEY    | Uniquely identifies a row                               |
| DEFAULT        | Supplies a default when a value is omitted              |
| CHECK          | Enforces a condition                                    |
| FOREIGN KEY    | Enforces a relationship                                 |
| RESTRICT       | Prevents deletion/update that violates the relationship |
| CASCADE        | Propagates parent changes to matching children          |
| SET NULL       | Sets child reference to NULL                            |
| Junction table | Models many-to-many relationships                       |

## **Important syntax to remember**

```sql
-- NOT NULL
name VARCHAR(100) NOT NULL

-- UNIQUE
email VARCHAR(150) UNIQUE

-- PRIMARY KEY
id INT AUTO_INCREMENT PRIMARY KEY

-- DEFAULT
status VARCHAR(20) DEFAULT 'Active'

-- CHECK
CHECK (salary >= 0)

-- FOREIGN KEY
FOREIGN KEY (employee_id)
REFERENCES employee(id)

-- CASCADE
FOREIGN KEY (employee_id)
REFERENCES employee(id)
ON DELETE CASCADE

-- UNIQUE + FOREIGN KEY
UNIQUE (employee_id)
```

## **Your next step**

## **Lesson 8 — Practice checkpoint**

In progress

Before we add constraints to your actual database, let's verify its structure and data.

**First, execute these four queries in MySQL Workbench:**

```sql
SHOW CREATE TABLE employee;

SHOW CREATE TABLE employee_profiles;

SELECT
    p.employee_id,
    COUNT(*) AS profile_count
FROM employee_profiles AS p
GROUP BY p.employee_id
HAVING COUNT(*) > 1;

SELECT
    p.profile_id,
    p.employee_id
FROM employee_profiles AS p
LEFT JOIN employee AS e
    ON p.employee_id = e.id
WHERE e.id IS NULL;
```

1\. Use the **SHOW CREATE TABLE** statement in MySQL to display the exact SQL CREATE TABLE query needed to recreate an existing table.

- Syntax : SHOW CREATE TABLE table_name;

Send me the outputs along with your exercise and quiz answers.

I'll check the schema before asking you to add the foreign key and UNIQUE constraint. We won't accidentally change your existing database without verifying it first.

**Progression rule:** We will stay on Lesson 8 until you complete the exercises and quiz. I will not move to Lesson 9 until you explicitly say **"Start Lesson 9"**.
