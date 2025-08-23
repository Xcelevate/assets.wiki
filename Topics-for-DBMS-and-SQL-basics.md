# DBMS and SQL Course Outline

## 1. Introduction to Databases
- What is a database?  
- Why do we need databases vs files?  
- Real-world examples of databases  
- Types of databases:  
  - SQL  
  - NoSQL  
- Where SQL fits in  

---

## 2. DBMS vs RDBMS
- **DBMS:** General database management software  
- **RDBMS:** Special type of DBMS with tables and relationships  
- Properties of RDBMS:  
  - ACID properties (Atomicity, Consistency, Isolation, Durability)  
  - Data stored in rows and columns  
  - Relationships between tables  

---

## 3. Database Keys & Constraints
- **Keys:** Primary Key, Foreign Key, Composite Key  
- **Constraints:** NOT NULL, UNIQUE, DEFAULT, CHECK, FOREIGN KEY  
- Importance of constraints in data integrity  

---

## 4. Normalization
- What is normalization and why it’s needed  
- Normal Forms: 1NF, 2NF, 3NF (with examples)  
- Denormalization: When to relax normalization rules  

---

## 5. NoSQL vs RDBMS
- **Schema:**  
  - RDBMS → schema at write-time  
  - NoSQL → schema at read-time  
- **Use cases:**  
  - RDBMS for structured, transactional data  
  - NoSQL for unstructured, fast-changing data  
- **Examples of NoSQL databases:** MongoDB, Redis  

---

## 6. Introduction to SQL
- What is SQL and why SQL?  
- SQL syntax basics (case sensitivity, semicolons)  
- **SQL command categories:**  
  - **DDL →** CREATE, ALTER, DROP  
  - **DML →** INSERT, UPDATE, DELETE  
  - **DQL →** SELECT  
  - **DCL →** GRANT, REVOKE  
  - **TCL →** COMMIT, ROLLBACK, SAVEPOINT  
    - **Transaction behavior and logging:**  
      - Using `BEGIN TRAN` for explicit transaction control  
      - Some databases allow **NO LOG (minimal logging)** during `SELECT INTO` or bulk operations for performance *(database-specific feature, e.g., SQL Server)*  

---

## 7. Creating and Managing Tables
- CREATE TABLE with constraints  
- **Data types (comprehensive):**  
  - Numeric, character, and date-time types  
  - Strings (CHAR, VARCHAR, TEXT)  
  - Date and time types (DATE, TIME, TIMESTAMP)  
  - Large objects: BLOB (binary), CLOB/XML (structured data), IMAGE (for projects involving media)  
- ALTER TABLE to add/modify columns or constraints  
- DROP vs TRUNCATE differences  
- **Auto-increment columns:**  
  - Define starting value (e.g., 100)  
  - Define increment steps (+1, +5, etc.)  
- **Views vs Materialized Views:**  
  - Views (standard SQL, logical abstraction)  
  - Materialized and Non-Materialized Views (Oracle DB): differences, refresh mechanisms, and use cases  

---

## 8. Basic Data Operations
- INSERT (single vs multiple rows)  
- UPDATE with WHERE  
- DELETE vs TRUNCATE  
- SELECT basics (columns, WHERE clause, simple filters)  

---

## 9. Indexes
- What are indexes and why needed  
- Types: clustered vs non-clustered (overview)  
- Tradeoff: speed vs storage  

---

## 10. Relationships Between Tables
- One-to-one, One-to-many, Many-to-many  
- Implementing with FOREIGN KEYS and JOINs  
- Referential integrity and cascading actions (ON DELETE/UPDATE)  

---

## 11. SQL Joins
- INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN  
- Self join and cross join  
- Practical examples  
- **Performance tuning in joins and nested queries:**  
  - Which is executed first: WHERE vs JOIN (data filtering order)  
  - Improving join speed with indexes and selective filters  
  - Query optimization in nested joins  
  - Using `EXPLAIN PLAN` in MySQL Workbench (analyzing query execution time)  
  - Case study: Using a database with 100,000+ rows → compare a bad query (~5s) vs optimized query (~3s)  

---

## 12. Aggregations and Grouping
- COUNT, SUM, AVG, MIN, MAX  
- GROUP BY and HAVING  
- Aggregates with joins  
- **Performance tuning for aggregations:**  
  - Filter data early to reduce aggregation load  
  - Use appropriate indexes to speed up grouping and aggregate calculations  

---

## 13. Stored Procedures, Functions, Triggers, and Cursors
- **Stored Procedures:**  
  - How to create stored procedures with parameters  
  - Best practices:  
    - Check if procedure exists before creation  
    - Modify or recreate procedures as needed  
    - Use TRY…CATCH for error handling  
    - Call views and functions inside procedures for modular design  
- **User-Defined Functions:**  
  - Scalar functions  
  - Table-valued functions  
- **Triggers:**  
  - Row-level and statement-level triggers  
  - Use cases and best practices  
- **Cursors:**  
  - Syntax and usage  
  - Performance considerations and when to avoid them  

---
