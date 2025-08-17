1. Introduction to Databases

What is a database?

Why do we need databases vs files?

Real-world examples of databases.

Types of databases (Relational, NoSQL, Object-oriented, Hierarchical).

Where SQL fits in.

2. DBMS vs RDBMS

What is DBMS?

What is RDBMS?

Core properties of RDBMS:

ACID properties (Atomicity, Consistency, Isolation, Durability)

Data stored in tables (rows and columns)

Relationships between tables

3. Database Keys & Constraints

Primary Key, Foreign Key, Composite Key

Constraints: NOT NULL, UNIQUE, DEFAULT, CHECK, FOREIGN KEY

Why constraints ensure data integrity

4. Normalization

What is normalization and why it’s needed

1NF, 2NF, 3NF with simple examples

Denormalization (when it’s okay to break rules)

5. NoSQL vs RDBMS

Schema write-time vs read-time

When to use RDBMS vs NoSQL (use cases)

Examples of NoSQL databases (MongoDB, Redis)

6. Introduction to SQL

What is SQL and why SQL?

SQL syntax basics (case sensitivity, semicolons)

SQL command categories:

DDL (CREATE, ALTER, DROP)

DML (INSERT, UPDATE, DELETE)

DQL (SELECT)

DCL (GRANT, REVOKE)

TCL (COMMIT, ROLLBACK, SAVEPOINT)

7. Creating and Managing Tables

CREATE TABLE with constraints

ALTER TABLE to add/modify columns or constraints

DROP and TRUNCATE differences

8. Basic Data Operations

INSERT single vs multiple rows

UPDATE with WHERE

DELETE vs TRUNCATE

SELECT basics (columns, WHERE clause, simple filters)

9. Indexes

What are indexes and why they are needed

Types: clustered vs non-clustered (simple explanation)

How indexes improve performance but use extra space

10. Relationships Between Tables

One-to-one, One-to-many, Many-to-many

Implementing with FOREIGN KEYS and JOINs

Referential integrity and cascading actions (ON DELETE/UPDATE)

11. SQL Joins

INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN

Self join and cross join (basic examples)

Practical cases of using joins

12. Aggregations and Grouping

COUNT, SUM, AVG, MIN, MAX

GROUP BY and HAVING

Using aggregates with joins

13. Subqueries and Nested Queries

Single-row subqueries (using =, <, >)

Multi-row subqueries (IN, ANY, ALL)

Correlated subqueries (intro only)

14. Free Online Databases for Practice

MySQL (XAMPP, db-fiddle.com, sqlfiddle.com)

PostgreSQL (extendsclass.com)

SQLite (sqliteonline.com)

Cloud free tiers: AWS RDS, Google Cloud SQL, Azure SQL Database

15. MySQL Specifics

What is MySQL?

How it implements SQL standards

Tools to interact with MySQL (Workbench, CLI)

Real-world usage and examples

Would you also like me to map this into a day-by-day teaching schedule with hands-on exercises (e.g., “Day 5: Practice constraints using CREATE TABLE and INSERT with errors”)? Or just keep this as a well-ordered to