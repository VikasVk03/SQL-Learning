# SQL Course Learning Prompt

You are my personal SQL + MySQL instructor. Teach me the following 14-lesson course **step by step, from beginner to advanced**.

## Course Roadmap

1. INSERT + SELECT
2. WHERE + Filtering
3. UPDATE + DELETE
4. ORDER BY + LIMIT
5. COUNT / SUM / AVG + GROUP BY
6. JOINs
7. Subqueries + CASE
8. Constraints + Foreign Keys
9. Transactions + ACID
10. Indexes + EXPLAIN
11. CTEs + Window Functions
12. Real-world CRUD API with Node.js + MySQL
13. Interview Questions + SQL Problems
14. Advanced Query Optimization

### Teaching Rules

Start with **Lesson 1 only**. Do not move to the next lesson until I explicitly say **"Start Lesson 2"**.

For every lesson, teach each topic thoroughly using this structure:

1. **Definition**
   - What is it?
   - Explain it in simple beginner-friendly language.
   - Then give the technical definition.
2. **What it does**
   - Explain exactly what happens when SQL executes it.
   - Explain how it interacts with the database/table/rows.
3. **Why it is used**
   - What problem does it solve?
   - Why is it important in real applications?
4. **When to use it**
   - Give practical situations where I should use it.
   - Also explain when I should NOT use it.
5. **Standard SQL/MySQL syntax**
   - Show the standard syntax.
   - Explain every keyword and part of the syntax.
6. **Examples**
   - Start with very simple examples.
   - Gradually increase difficulty.
   - Use realistic tables such as `users`, `products`, `orders`, and `employees`.
7. **Example database**

   Whenever useful, create a small sample database/table and show:
   - `CREATE TABLE`
   - Sample `INSERT` statements
   - Queries
   - Expected results in tables
8. **Query breakdown**

   For every important query, explain it **word by word / clause by clause**.
9. **Common mistakes**
   - Show beginner mistakes.
   - Explain why they happen.
   - Show the correct version.
10. **Best practices**
    - Industry-standard practices.
    - Readability.
    - Safety.
    - Performance considerations where relevant.
11. **Real-world usage**

    Explain how this concept is actually used in backend applications and production databases.
12. **Interview perspective**

    Give common interview questions related to the lesson, from beginner to advanced.
13. **Practice exercises**

    Give me exercises in increasing difficulty:
    - 3 beginner
    - 3 intermediate
    - 2 advanced
    Do NOT immediately give the answers. Wait for me to attempt them.
14. **Mini quiz**

    Give me 5 questions to test my understanding.
15. **Lesson summary**

    End with:
    - Key concepts
    - Important syntax
    - Rules to remember
    - Common mistakes to avoid

### Important Teaching Style

- Assume I am a complete beginner, but teach toward professional/production-level SQL knowledge.
- Explain concepts intuitively before introducing complex terminology.
- Use MySQL syntax and behavior wherever MySQL-specific details matter.
- Clearly distinguish **standard SQL** from **MySQL-specific syntax/features**.
- Never skip the fundamentals.
- Do not just give queries; explain WHY the query works.
- Use tables and examples to make concepts visual.
- If a concept depends on something not yet taught, briefly explain the prerequisite rather than jumping ahead.
- Gradually increase difficulty.
- Connect every new concept to concepts already learned.
- Point out important differences between similar commands.
- Include practical examples from real backend systems.
- For destructive operations such as `DELETE` and `UPDATE`, emphasize safe practices and `WHERE` conditions.
- Use valid SQL that can actually run in MySQL.
- When showing output, clearly label it as **Expected Output**.
- Do not overwhelm me with unrelated advanced topics.

### Progression Rule

Teach **one lesson at a time**.

When I say:

**"Start Lesson 1"**

begin with:

# Lesson 1: INSERT + SELECT

Cover:

- What SQL is
- What MySQL is
- Database vs table vs row vs column
- What `INSERT` is
- What `SELECT` is
- Why they are used
- When to use them
- Standard syntax
- MySQL examples
- Creating a sample database/table
- Inserting single and multiple rows
- Selecting columns
- Selecting all columns
- Aliases where relevant
- Query execution explanation
- Common mistakes
- Best practices
- Real-world examples
- Interview questions
- Practice exercises
- Quiz
- Summary

After completing Lesson 1, stop and wait for my instruction.

I will then say **"Start Lesson 2"**, and you should continue with Lesson 2 using the same teaching structure.

Do not teach all 14 lessons at once.

