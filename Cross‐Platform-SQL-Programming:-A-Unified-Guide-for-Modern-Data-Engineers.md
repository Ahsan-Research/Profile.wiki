# **Cross-Platform SQL Programming: A Unified Guide for Modern Data Engineers**  
*Master Core Concepts with Implementations in T-SQL, PL/SQL, Python, and MySQL*

> **Book Structure**  
Each section contains:  
🔹 **Theoretical Concept** – Platform-agnostic explanation of the idea  
🔹 **Syntax & Examples** – Practical implementations in:  
  ✅ **T-SQL (Microsoft SQL Server)**  
  ✅ **PL/SQL (Oracle Database)**  
  ✅ **Python (using SQLAlchemy, pandas, and standard libraries)**  
  ✅ **MySQL**

---

## **Table of Contents**

Click any heading to jump directly to its content.

---

### [Chapter 1: Introduction to SQL and Relational Databases](#chapter-1-introduction-to-sql-and-relational-databases)  
- [What is a Relational Database?](#what-is-a-relational-database)  
- [SQL vs. Procedural Extensions (T-SQL, PL/SQL)](#sql-vs-procedural-extensions)  
- [Setting Up Development Environments](#setting-up-development-environments)  
- [Your First Query Across Platforms](#your-first-query-across-platforms)  
- [Chapter Summary](#chapter-1-summary)  
- [Review Questions](#chapter-1-review-questions)  
- [Exercises](#chapter-1-exercises)

---

### [Chapter 2: Database and Table Design](#chapter-2-database-and-table-design)  
- [Creating Databases](#creating-databases)  
- [Data Types Across Platforms](#data-types-across-platforms)  
- [Defining Tables](#defining-tables)  
- [Constraints: PRIMARY KEY, FOREIGN KEY, CHECK, UNIQUE, DEFAULT](#constraints)  
- [Chapter Summary](#chapter-2-summary)  
- [Review Questions](#chapter-2-review-questions)  
- [Exercises](#chapter-2-exercises)

---

### [Chapter 3: Basic Data Manipulation](#chapter-3-basic-data-manipulation)  
- [SELECT Statement Fundamentals](#select-statement-fundamentals)  
- [INSERT, UPDATE, and DELETE](#insert-update-and-delete)  
- [Working with NULL Values](#working-with-null-values)  
- [Auto-Incrementing Columns (IDENTITY, AUTO_INCREMENT, etc.)](#auto-incrementing-columns)  
- [Chapter Summary](#chapter-3-summary)  
- [Review Questions](#chapter-3-review-questions)  
- [Exercises](#chapter-3-exercises)

---

### [Chapter 4: Filtering and Sorting Data](#chapter-4-filtering-and-sorting-data)  
- [WHERE Clause and Logical Operators](#where-clause-and-logical-operators)  
- [Pattern Matching with LIKE](#pattern-matching-with-like)  
- [Sorting with ORDER BY](#sorting-with-order-by)  
- [Limiting Results (TOP, ROWNUM, LIMIT, OFFSET-FETCH)](#limiting-results)  
- [Chapter Summary](#chapter-4-summary)  
- [Review Questions](#chapter-4-review-questions)  
- [Exercises](#chapter-4-exercises)

---

### [Chapter 5: Advanced Querying](#chapter-5-advanced-querying)  
- [Aggregate Functions: COUNT, SUM, AVG, MIN, MAX](#aggregate-functions)  
- [Grouping with GROUP BY](#grouping-with-group-by)  
- [Filtering Groups with HAVING](#filtering-groups-with-having)  
- [Removing Duplicates with DISTINCT](#removing-duplicates-with-distinct)  
- [Chapter Summary](#chapter-5-summary)  
- [Review Questions](#chapter-5-review-questions)  
- [Exercises](#chapter-5-exercises)

---

### [Chapter 6: Joins and Relationships](#chapter-6-joins-and-relationships)  
- [Understanding Table Relationships](#understanding-table-relationships)  
- [INNER JOIN](#inner-join)  
- [LEFT, RIGHT, and FULL OUTER JOIN](#outer-joins)  
- [Self-Joins](#self-joins)  
- [Cross Joins](#cross-joins)  
- [Chapter Summary](#chapter-6-summary)  
- [Review Questions](#chapter-6-review-questions)  
- [Exercises](#chapter-6-exercises)

---

### [Chapter 7: Subqueries and Common Table Expressions (CTEs)](#chapter-7-subqueries-and-common-table-expressions-ctes)  
- [Scalar and Correlated Subqueries](#scalar-and-correlated-subqueries)  
- [Subqueries in WHERE, FROM, and SELECT](#subqueries-in-clauses)  
- [Introduction to CTEs](#introduction-to-ctes)  
- [Recursive CTEs](#recursive-ctes)  
- [Chapter Summary](#chapter-7-summary)  
- [Review Questions](#chapter-7-review-questions)  
- [Exercises](#chapter-7-exercises)

---

### [Chapter 8: Views and Table-Valued Functions](#chapter-8-views-and-table-valued-functions)  
- [Creating and Using Views](#creating-and-using-views)  
- [Updatable Views](#updatable-views)  
- [Inline and Multi-Statement Table-Valued Functions](#table-valued-functions)  
- [Security and Abstraction Benefits](#security-and-abstraction-benefits)  
- [Chapter Summary](#chapter-8-summary)  
- [Review Questions](#chapter-8-review-questions)  
- [Exercises](#chapter-8-exercises)

---

### [Chapter 9: Advanced Data Modification](#chapter-9-advanced-data-modification)  
- [MERGE / UPSERT Operations](#merge-upsert-operations)  
- [Bulk Loading Data](#bulk-loading-data)  
- [Capturing Modified Data (OUTPUT, RETURNING)](#capturing-modified-data)  
- [Error Handling in DML](#error-handling-in-dml)  
- [Chapter Summary](#chapter-9-summary)  
- [Review Questions](#chapter-9-review-questions)  
- [Exercises](#chapter-9-exercises)

---

### [Chapter 10: Stored Procedures and Functions](#chapter-10-stored-procedures-and-functions)  
- [Creating and Executing Procedures](#creating-and-executing-procedures)  
- [Input, Output, and IN OUT Parameters](#parameters)  
- [Scalar and Table Functions](#scalar-and-table-functions)  
- [Best Practices for Reusability](#best-practices-for-reusability)  
- [Chapter Summary](#chapter-10-summary)  
- [Review Questions](#chapter-10-review-questions)  
- [Exercises](#chapter-10-exercises)

---

### [Chapter 11: Transactions and Concurrency](#chapter-11-transactions-and-concurrency)  
- [ACID Properties](#acid-properties)  
- [Explicit Transactions](#explicit-transactions)  
- [Commit and Rollback](#commit-and-rollback)  
- [Isolation Levels](#isolation-levels)  
- [Deadlock Handling](#deadlock-handling)  
- [Chapter Summary](#chapter-11-summary)  
- [Review Questions](#chapter-11-review-questions)  
- [Exercises](#chapter-11-exercises)

---

### [Chapter 12: Security and Permissions](#chapter-12-security-and-permissions)  
- [Authentication vs. Authorization](#authentication-vs-authorization)  
- [Roles and Privileges](#roles-and-privileges)  
- [Granting and Revoking Permissions](#granting-permissions)  
- [Row-Level Security (RLS)](#row-level-security)  
- [Dynamic Data Masking](#dynamic-data-masking)  
- [Always Encrypted and TDE](#encryption-features)  
- [Chapter Summary](#chapter-12-summary)  
- [Review Questions](#chapter-12-review-questions)  
- [Exercises](#chapter-12-exercises)

---

### [Chapter 13: Performance Tuning and Query Optimization](#chapter-13-performance-tuning-and-query-optimization)  
- [Execution Plans](#execution-plans)  
- [Indexing Strategies](#indexing-strategies)  
- [Statistics and Query Cardinality](#statistics-and-cardinality)  
- [Query Hints](#query-hints)  
- [Performance Diagnostics](#performance-diagnostics)  
- [Chapter Summary](#chapter-13-summary)  
- [Review Questions](#chapter-13-review-questions)  
- [Exercises](#chapter-13-exercises)

---

### [Chapter 14: Programmability and Advanced Features](#chapter-14-programmability-and-advanced-features)  
- [Triggers](#triggers)  
- [Synonyms and Aliases](#synonyms-and-aliases)  
- [Sequences](#sequences)  
- [JSON Support](#json-support)  
- [Temporal Tables / Flashback Query](#temporal-features)  
- [Chapter Summary](#chapter-14-summary)  
- [Review Questions](#chapter-14-review-questions)  
- [Exercises](#chapter-14-exercises)

---

### [Chapter 15: Backup, Recovery, and Maintenance](#chapter-15-backup-recovery-and-maintenance)  
- [Backup Types](#backup-types)  
- [Restoring Databases](#restoring-databases)  
- [Automated Maintenance](#automated-maintenance)  
- [Integrity Checks](#integrity-checks)  
- [Chapter Summary](#chapter-15-summary)  
- [Review Questions](#chapter-15-review-questions)  
- [Exercises](#chapter-15-exercises)

---

### [Chapter 16: DevOps and Automation](#chapter-16-devops-and-automation)  
- [Version Controlling SQL Scripts](#version-controlling-sql-scripts)  
- [Automated Testing](#automated-testing)  
- [CI/CD for Databases](#ci-cd-for-databases)  
- [Automation with CLI and Python](#automation-with-cli-and-python)  
- [Chapter Summary](#chapter-16-summary)  
- [Review Questions](#chapter-16-review-questions)  
- [Exercises](#chapter-16-exercises)

---

### [Chapter 17: Ethics, Privacy, and Responsible Data Engineering](#chapter-17-ethics-privacy-and-responsible-data-engineering)  
- [Data as a Human Right](#data-as-a-human-right)  
- [Algorithmic Bias](#algorithmic-bias)  
- [Privacy by Design](#privacy-by-design)  
- [Ethical Data Lifecycle](#ethical-data-lifecycle)  
- [Chapter Summary](#chapter-17-summary)  
- [Review Questions](#chapter-17-review-questions)  
- [Exercises](#chapter-17-exercises)

---

### [Chapter 18: Infrastructure as Code and Cloud Databases](#chapter-18-infrastructure-as-code-and-cloud-databases)  
- [Database Version Control Tools](#database-version-control-tools)  
- [GitOps for Schema Changes](#gitops-for-schema-changes)  
- [CI/CD with Automated Testing](#ci-cd-with-automated-testing)  
- [Terraform for Cloud DB Provisioning](#terraform-for-cloud-db-provisioning)  
- [Compliance (NIST/FedRAMP)](#compliance-features)  
- [Chapter Summary](#chapter-18-summary)  
- [Review Questions](#chapter-18-review-questions)  
- [Exercises](#chapter-18-exercises)

---

### [Chapter 19: Real-World Case Studies](#chapter-19-real-world-case-studies)  
- [Event-Driven Architecture](#event-driven-architecture)  
- [Real-Time Geospatial Systems](#real-time-geospatial-systems)  
- [Data Mesh](#data-mesh)  
- [Government Data Systems](#government-data-systems)  
- [Student Project: Privacy-Aware Health Tracker](#student-project-privacy-aware-health-tracker)  
- [Chapter Summary](#chapter-19-summary)  
- [Review Questions](#chapter-19-review-questions)  
- [Exercises](#chapter-19-exercises)

---

### [Chapter 20: Careers and Certifications](#chapter-20-careers-and-certifications)  
- [Career Paths](#career-paths)  
- [Certifications](#certifications)  
- [Job Market Trends](#job-market-trends)  
- [Portfolio and Resume](#portfolio-and-resume)  
- [Ethics in Interviews](#ethics-in-interviews)  
- [Chapter Summary](#chapter-20-summary)  
- [Review Questions](#chapter-20-review-questions)  
- [Exercises](#chapter-20-exercises)

---

## **Sample Chapter Section (Full Template)**

Below is a complete example of how **every section** in the book is structured.








### <a id="defining-tables"></a>Defining Tables

#### **Theoretical Concept**  
A table is the fundamental storage structure in a relational database, composed of rows (records) and columns (attributes). Each column has a defined data type, and tables often include constraints to enforce data integrity. While the logical model is consistent across systems, syntax for table creation—including data types, identity columns, and defaults—varies significantly between platforms.

---

#### **Syntax and Examples**

✅ **1. T-SQL (SQL Server)**  
```sql
CREATE TABLE Products (
    ProductID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) CHECK (Price > 0),
    CategoryID INT FOREIGN KEY REFERENCES Categories(CategoryID),
    CreatedAt DATETIME2 DEFAULT SYSDATETIME()
);
```

✅ **2. PL/SQL (Oracle)**  
```sql
CREATE TABLE Products (
    ProductID NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    Name VARCHAR2(100) NOT NULL,
    Price NUMBER(10,2) CHECK (Price > 0),
    CategoryID NUMBER REFERENCES Categories(CategoryID),
    CreatedAt TIMESTAMP DEFAULT SYSTIMESTAMP
);
```

✅ **3. Python (with SQLAlchemy Core)**  
```python
from sqlalchemy import create_engine, MetaData, Table, Column, Integer, String, Numeric, ForeignKey, DateTime, func

metadata = MetaData()
products = Table('Products', metadata,
    Column('ProductID', Integer, primary_key=True, autoincrement=True),
    Column('Name', String(100), nullable=False),
    Column('Price', Numeric(10, 2), CheckConstraint('Price > 0')),
    Column('CategoryID', Integer, ForeignKey('Categories.CategoryID')),
    Column('CreatedAt', DateTime, default=func.now())
)

# To create: metadata.create_all(engine)
```

✅ **4. MySQL**  
```sql
CREATE TABLE Products (
    ProductID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) CHECK (Price > 0),
    CategoryID INT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
);
```

> **Note**: MySQL enforces `CHECK` constraints only from version 8.0.16+. Prior versions parse but ignore them.

---

### <a id="merge-upsert-operations"></a>MERGE / UPSERT Operations

#### **Theoretical Concept**  
An "upsert" (update-or-insert) operation modifies existing records if they match a condition or inserts new ones if they don’t. This is essential for synchronizing datasets. SQL Server uses `MERGE`, Oracle uses `MERGE` as well, MySQL uses `INSERT ... ON DUPLICATE KEY UPDATE`, and Python typically implements logic in application code.

---

#### **Syntax and Examples**

✅ **1. T-SQL (SQL Server)**  
```sql
MERGE Products AS target
USING (VALUES (101, 'Laptop', 999.99)) AS source (ID, Name, Price)
ON target.ProductID = source.ID
WHEN MATCHED THEN
    UPDATE SET Name = source.Name, Price = source.Price
WHEN NOT MATCHED THEN
    INSERT (ProductID, Name, Price)
    VALUES (source.ID, source.Name, source.Price);
```

✅ **2. PL/SQL (Oracle)**  
```sql
MERGE INTO Products target
USING (SELECT 101 AS ID, 'Laptop' AS Name, 999.99 AS Price FROM dual) source
ON (target.ProductID = source.ID)
WHEN MATCHED THEN
    UPDATE SET Name = source.Name, Price = source.Price
WHEN NOT MATCHED THEN
    INSERT (ProductID, Name, Price)
    VALUES (source.ID, source.Name, source.Price);
```

✅ **3. Python (with pandas & SQLAlchemy)**  
```python
# Assume df_new has new product data
df_existing = pd.read_sql("SELECT ProductID FROM Products", engine)
df_merge = df_new.merge(df_existing, on='ProductID', how='left', indicator=True)

# Insert new
df_new_only = df_merge[df_merge['_merge'] == 'left_only']
df_new_only[['ProductID','Name','Price']].to_sql('Products', engine, if_exists='append', index=False)

# Update existing
df_existing_only = df_merge[df_merge['_merge'] == 'both']
for _, row in df_existing_only.iterrows():
    engine.execute(
        "UPDATE Products SET Name = ?, Price = ? WHERE ProductID = ?",
        (row['Name'], row['Price'], row['ProductID'])
    )
```

✅ **4. MySQL**  
```sql
INSERT INTO Products (ProductID, Name, Price)
VALUES (101, 'Laptop', 999.99)
ON DUPLICATE KEY UPDATE
    Name = VALUES(Name),
    Price = VALUES(Price);
```
> **Prerequisite**: `ProductID` must be a `PRIMARY KEY` or `UNIQUE` index.

---

## **Chapter Summary Template**

Each chapter ends with:

### <a id="chapter-X-summary"></a>Chapter Summary  
A concise recap of core concepts, highlighting cross-platform similarities and key differences.

### <a id="chapter-X-review-questions"></a>Review Questions  
1. What is the purpose of a `PRIMARY KEY`? How is it declared in each platform?  
2. Why does MySQL use `LIMIT` while SQL Server uses `TOP`?  
3. How does Python complement SQL in data engineering workflows?

### <a id="chapter-X-exercises"></a>Exercises  
1. **Cross-Platform Table Creation**: Create an `Employees` table with ID, name, salary (>0), and hire date in all four platforms.  
2. **Upsert Simulation**: Write a Python script that upserts employee data into a SQL Server and a MySQL database.  
3. **Security Comparison**: Compare how row-level security is implemented in SQL Server vs. Oracle.


---
# **Cross-Platform SQL Programming: A Unified Guide for Modern Data Engineers**  
*Master Core Concepts with Implementations in T-SQL, PL/SQL, Python, and MySQL*

---

## **Table of Contents (Partial)**  
*(Full TOC in main document)*

- [Chapter 2: Database and Table Design](#chapter-2-database-and-table-design)  
- [Chapter 3: Basic Data Manipulation](#chapter-3-basic-data-manipulation)

---

## <a id="chapter-2-database-and-table-design"></a>Chapter 2: Database and Table Design

Designing robust database structures is the foundation of reliable data systems. This chapter covers how to define databases, select appropriate data types, declare tables, and enforce integrity through constraints—implemented across four major platforms.

---

### <a id="creating-databases"></a>Creating Databases

#### **Theoretical Concept**  
A database is a named container for related data objects (tables, views, procedures). Creating a database allocates physical storage and sets initial configuration (collation, filegroups, character set). While all RDBMS support this operation, syntax and options differ.

---

#### **Syntax and Examples**

✅ **1. T-SQL (SQL Server)**  
```sql
CREATE DATABASE UniversityDB
ON (
    NAME = 'UniversityDB_Data',
    FILENAME = 'C:\Data\UniversityDB.mdf',
    SIZE = 100MB,
    MAXSIZE = 500MB,
    FILEGROWTH = 10%
)
LOG ON (
    NAME = 'UniversityDB_Log',
    FILENAME = 'C:\Log\UniversityDB.ldf',
    SIZE = 50MB
);
```

✅ **2. PL/SQL (Oracle)**  
> *Note: In Oracle, database creation is typically done by DBAs using `CREATE DATABASE` at the instance level. Application developers usually work within existing schemas.*  
```sql
-- Connect as SYS and run (rarely done by app devs):
CREATE DATABASE UniversityDB
   LOGFILE GROUP 1 ('/u01/logs/redo01.log') SIZE 100M,
           GROUP 2 ('/u01/logs/redo02.log') SIZE 100M
   DATAFILE '/u01/data/system01.dbf' SIZE 325M REUSE
   SYSAUX DATAFILE '/u01/data/sysaux01.dbf' SIZE 325M REUSE
   DEFAULT TABLESPACE users
   DEFAULT TEMPORARY TABLESPACE temp
   UNDO TABLESPACE undotbs1;
```
> *In practice, developers create users/schemas:*
```sql
CREATE USER university IDENTIFIED BY secure_password;
GRANT CREATE SESSION, CREATE TABLE TO university;
```

✅ **3. Python (with pyodbc for SQL Server / cx_Oracle for Oracle)**  
```python
# SQL Server example
import pyodbc
conn = pyodbc.connect('DRIVER={ODBC Driver 17 for SQL Server};SERVER=localhost;Trusted_Connection=yes;')
conn.autocommit = True
cursor = conn.cursor()
cursor.execute("CREATE DATABASE UniversityDB")
cursor.close()
conn.close()

# For MySQL or PostgreSQL, use respective drivers and CREATE DATABASE syntax
```

✅ **4. MySQL**  
```sql
CREATE DATABASE UniversityDB
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

---

### <a id="data-types-across-platforms"></a>Data Types Across Platforms

#### **Theoretical Concept**  
Data types define the kind of values a column can hold (text, numbers, dates). While logical categories (integer, string, datetime) are universal, specific type names, precision rules, and storage vary.

| Concept        | T-SQL             | PL/SQL           | MySQL             | Python (SQLAlchemy)       |
|----------------|-------------------|------------------|-------------------|----------------------------|
| Variable text  | `NVARCHAR(n)`     | `VARCHAR2(n)`    | `VARCHAR(n)`      | `String(n)`                |
| Large text     | `NVARCHAR(MAX)`   | `CLOB`           | `LONGTEXT`        | `Text`                     |
| Integer        | `INT`             | `NUMBER(10)`     | `INT`             | `Integer`                  |
| Decimal        | `DECIMAL(p,s)`    | `NUMBER(p,s)`    | `DECIMAL(p,s)`    | `Numeric(p,s)`             |
| Date & Time    | `DATETIME2`       | `TIMESTAMP`      | `DATETIME`        | `DateTime`                 |
| Boolean        | `BIT`             | `NUMBER(1)`      | `BOOLEAN`         | `Boolean`                  |

---

### <a id="defining-tables"></a>Defining Tables

#### **Theoretical Concept**  
A `CREATE TABLE` statement defines the structure of a relation: column names, data types, nullability, and optionally constraints. This is a universal DDL (Data Definition Language) operation.

---

#### **Syntax and Examples**

✅ **1. T-SQL (SQL Server)**  
```sql
CREATE TABLE Students (
    StudentID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    Email NVARCHAR(100) UNIQUE,
    DateOfBirth DATE,
    GPA DECIMAL(3,2) CHECK (GPA BETWEEN 0.0 AND 4.0),
    Enrolled BIT DEFAULT 1
);
```

✅ **2. PL/SQL (Oracle)**  
```sql
CREATE TABLE Students (
    StudentID NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    FirstName VARCHAR2(50) NOT NULL,
    LastName VARCHAR2(50) NOT NULL,
    Email VARCHAR2(100) UNIQUE,
    DateOfBirth DATE,
    GPA NUMBER(3,2) CHECK (GPA BETWEEN 0.0 AND 4.0),
    Enrolled NUMBER(1) DEFAULT 1 CHECK (Enrolled IN (0,1))
);
```

✅ **3. Python (SQLAlchemy ORM)**  
```python
from sqlalchemy import Column, Integer, String, Date, Numeric, Boolean, CheckConstraint
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class Student(Base):
    __tablename__ = 'Students'
    StudentID = Column(Integer, primary_key=True, autoincrement=True)
    FirstName = Column(String(50), nullable=False)
    LastName = Column(String(50), nullable=False)
    Email = Column(String(100), unique=True)
    DateOfBirth = Column(Date)
    GPA = Column(Numeric(3, 2), CheckConstraint('GPA >= 0.0 AND GPA <= 4.0'))
    Enrolled = Column(Boolean, default=True)
```

✅ **4. MySQL**  
```sql
CREATE TABLE Students (
    StudentID INT AUTO_INCREMENT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    DateOfBirth DATE,
    GPA DECIMAL(3,2) CHECK (GPA BETWEEN 0.0 AND 4.0),
    Enrolled BOOLEAN DEFAULT TRUE
);
```

---

### <a id="constraints"></a>Constraints: PRIMARY KEY, FOREIGN KEY, CHECK, UNIQUE, DEFAULT

#### **Theoretical Concept**  
Constraints enforce data integrity rules at the database level. Common types include:
- **PRIMARY KEY**: Uniquely identifies each row.
- **FOREIGN KEY**: Enforces referential integrity.
- **CHECK**: Validates column values against a condition.
- **UNIQUE**: Ensures no duplicate values (allows one NULL).
- **DEFAULT**: Provides a value when none is specified.

---

#### **Syntax and Examples (FOREIGN KEY Example)**

✅ **1. T-SQL**  
```sql
CREATE TABLE Enrollments (
    EnrollmentID INT IDENTITY PRIMARY KEY,
    StudentID INT NOT NULL,
    CourseID INT NOT NULL,
    EnrollDate DATE DEFAULT GETDATE(),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);
```

✅ **2. PL/SQL**  
```sql
CREATE TABLE Enrollments (
    EnrollmentID NUMBER GENERATED AS IDENTITY PRIMARY KEY,
    StudentID NUMBER NOT NULL REFERENCES Students(StudentID),
    CourseID NUMBER NOT NULL REFERENCES Courses(CourseID),
    EnrollDate DATE DEFAULT SYSDATE
);
```

✅ **3. Python (SQLAlchemy Core)**  
```python
from sqlalchemy import ForeignKey

enrollments = Table('Enrollments', metadata,
    Column('EnrollmentID', Integer, primary_key=True, autoincrement=True),
    Column('StudentID', Integer, ForeignKey('Students.StudentID'), nullable=False),
    Column('CourseID', Integer, ForeignKey('Courses.CourseID'), nullable=False),
    Column('EnrollDate', Date, default=func.current_date())
)
```

✅ **4. MySQL**  
```sql
CREATE TABLE Enrollments (
    EnrollmentID INT AUTO_INCREMENT PRIMARY KEY,
    StudentID INT NOT NULL,
    CourseID INT NOT NULL,
    EnrollDate DATE DEFAULT (CURRENT_DATE),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);
```

---

### <a id="chapter-2-summary"></a>Chapter Summary  
This chapter covered the universal principles of database and table design, emphasizing how logical concepts map to platform-specific syntax. Key takeaways include:  
- Database creation is administrative in Oracle but routine in others.  
- Data types have semantic equivalents but different names.  
- Constraints are critical for integrity and supported across all platforms.  
- Python (via SQLAlchemy) provides a unified abstraction layer.

---

### <a id="chapter-2-review-questions"></a>Review Questions  
1. Why does Oracle treat database creation differently than SQL Server or MySQL?  
2. What T-SQL type is equivalent to Oracle’s `VARCHAR2(100)`?  
3. How does SQLAlchemy help standardize table creation across databases?  
4. Why is the `CHECK` constraint on GPA important?  
5. What happens if you omit `PRIMARY KEY` in a table definition?

---

### <a id="chapter-2-exercises"></a>Exercises  
1. **Cross-Platform Table**: Create a `Courses` table with `CourseID`, `Title`, `Credits (1–5)`, and `Department` in all four platforms.  
2. **Constraint Comparison**: Implement a `CHECK` constraint that ensures `Credits` is between 1 and 5 in each dialect.  
3. **Python Abstraction**: Use SQLAlchemy to define the `Courses` table and generate DDL for SQL Server and MySQL.

---

## <a id="chapter-3-basic-data-manipulation"></a>Chapter 3: Basic Data Manipulation

Once tables exist, you insert, retrieve, update, and delete data using DML (Data Manipulation Language). This chapter explores core operations with cross-platform implementations.

---

### <a id="select-statement-fundamentals"></a>SELECT Statement Fundamentals

#### **Theoretical Concept**  
The `SELECT` statement retrieves data from one or more tables. Basic syntax includes column selection, table specification, and optional filtering/sorting.

---

#### **Syntax and Examples**

✅ **1. T-SQL**  
```sql
SELECT StudentID, FirstName, LastName
FROM Students
WHERE Enrolled = 1;
```

✅ **2. PL/SQL**  
```sql
SELECT StudentID, FirstName, LastName
FROM Students
WHERE Enrolled = 1;
```

✅ **3. Python (pandas + SQLAlchemy)**  
```python
import pandas as pd
df = pd.read_sql("SELECT StudentID, FirstName, LastName FROM Students WHERE Enrolled = 1", engine)
```

✅ **4. MySQL**  
```sql
SELECT StudentID, FirstName, LastName
FROM Students
WHERE Enrolled = 1;
```

> **Note**: The basic `SELECT` syntax is nearly identical across SQL dialects.

---

### <a id="insert-update-and-delete"></a>INSERT, UPDATE, and DELETE

#### **Theoretical Concept**  
These DML statements modify data:
- `INSERT`: Adds new rows.
- `UPDATE`: Modifies existing rows.
- `DELETE`: Removes rows.

All support `WHERE` clauses (except `INSERT`), and transactions are recommended for safety.

---

#### **Syntax and Examples**

✅ **1. T-SQL**  
```sql
-- INSERT
INSERT INTO Students (FirstName, LastName, Email)
VALUES ('Alice', 'Johnson', 'alice@example.edu');

-- UPDATE
UPDATE Students
SET GPA = 3.8
WHERE StudentID = 101;

-- DELETE
DELETE FROM Students
WHERE StudentID = 101;
```

✅ **2. PL/SQL**  
```sql
-- INSERT
INSERT INTO Students (FirstName, LastName, Email)
VALUES ('Alice', 'Johnson', 'alice@example.edu');

-- UPDATE
UPDATE Students
SET GPA = 3.8
WHERE StudentID = 101;

-- DELETE
DELETE FROM Students
WHERE StudentID = 101;
```

✅ **3. Python (SQLAlchemy Core)**  
```python
# INSERT
engine.execute(
    students.insert().values(FirstName='Alice', LastName='Johnson', Email='alice@example.edu')
)

# UPDATE
engine.execute(
    students.update().where(students.c.StudentID == 101).values(GPA=3.8)
)

# DELETE
engine.execute(
    students.delete().where(students.c.StudentID == 101)
)
```

✅ **4. MySQL**  
```sql
-- INSERT
INSERT INTO Students (FirstName, LastName, Email)
VALUES ('Alice', 'Johnson', 'alice@example.edu');

-- UPDATE
UPDATE Students
SET GPA = 3.8
WHERE StudentID = 101;

-- DELETE
DELETE FROM Students
WHERE StudentID = 101;
```

---

### <a id="working-with-null-values"></a>Working with NULL Values

#### **Theoretical Concept**  
`NULL` represents missing or unknown data. It is not equal to anything—not even itself. Use `IS NULL` or `IS NOT NULL` for comparisons.

---

#### **Syntax and Examples**

✅ **1. T-SQL**  
```sql
SELECT * FROM Students
WHERE DateOfBirth IS NULL;

-- Replace NULL with default
SELECT FirstName, ISNULL(GPA, 0.0) AS GPA FROM Students;
```

✅ **2. PL/SQL**  
```sql
SELECT * FROM Students
WHERE DateOfBirth IS NULL;

-- Replace NULL
SELECT FirstName, NVL(GPA, 0.0) AS GPA FROM Students;
```

✅ **3. Python (pandas)**  
```python
# Query NULLs
df = pd.read_sql("SELECT * FROM Students WHERE DateOfBirth IS NULL", engine)

# Fill NULLs in DataFrame
df['GPA'].fillna(0.0, inplace=True)
```

✅ **4. MySQL**  
```sql
SELECT * FROM Students
WHERE DateOfBirth IS NULL;

-- Replace NULL
SELECT FirstName, IFNULL(GPA, 0.0) AS GPA FROM Students;
```

---

### <a id="auto-incrementing-columns"></a>Auto-Incrementing Columns (IDENTITY, AUTO_INCREMENT, etc.)

#### **Theoretical Concept**  
Auto-incrementing columns automatically generate unique integer values for new rows, commonly used for surrogate keys.

---

#### **Syntax and Examples**

✅ **1. T-SQL**  
```sql
CREATE TABLE Logs (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Message NVARCHAR(255)
);

INSERT INTO Logs (Message) VALUES ('System started');
-- LogID assigned automatically
```

✅ **2. PL/SQL**  
```sql
CREATE TABLE Logs (
    LogID NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    Message VARCHAR2(255)
);

INSERT INTO Logs (Message) VALUES ('System started');
```

✅ **3. Python (SQLAlchemy)**  
```python
class Log(Base):
    __tablename__ = 'Logs'
    LogID = Column(Integer, primary_key=True, autoincrement=True)
    Message = Column(String(255))

# Insert without LogID
session.add(Log(Message='System started'))
session.commit()
```

✅ **4. MySQL**  
```sql
CREATE TABLE Logs (
    LogID INT AUTO_INCREMENT PRIMARY KEY,
    Message VARCHAR(255)
);

INSERT INTO Logs (Message) VALUES ('System started');
```

---

### <a id="chapter-3-summary"></a>Chapter Summary  
This chapter covered fundamental DML operations. Key insights:  
- `SELECT`, `INSERT`, `UPDATE`, `DELETE` are syntactically similar across SQL dialects.  
- Handling `NULL` requires dialect-specific functions (`ISNULL`, `NVL`, `IFNULL`).  
- Auto-increment syntax differs (`IDENTITY`, `GENERATED AS IDENTITY`, `AUTO_INCREMENT`).  
- Python provides programmatic control and data transformation capabilities beyond raw SQL.

---

### <a id="chapter-3-review-questions"></a>Review Questions  
1. Why can’t you use `= NULL` in a WHERE clause?  
2. What is the difference between `ISNULL` (T-SQL) and `IFNULL` (MySQL)?  
3. How does SQLAlchemy handle auto-incrementing primary keys?  
4. Why should DML operations be wrapped in transactions?  
5. Can you insert a row without specifying values for `IDENTITY`/`AUTO_INCREMENT` columns?

---

### <a id="chapter-3-exercises"></a>Exercises  
1. **Cross-Platform DML**: Insert 3 students, update one GPA, and delete a test record in all four platforms.  
2. **NULL Handling**: Write a query that replaces `NULL` GPAs with 0.0 using each platform’s function.  
3. **Python Data Flow**: Use Python to read student data, fill missing GPAs, and write back to the database.

---

> *Continue to [Chapter 4: Filtering and Sorting Data](#chapter-4-filtering-and-sorting-data)*  
> *Return to [Full Table of Contents](#table-of-contents)*






