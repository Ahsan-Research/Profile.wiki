**Book Title: Foundations of Database Management Systems: A Theoretical Approach**  
**Audience: University Students (Undergraduate Level)**  

---

### **Index**  
**Chapter 1:** Introduction to Database Systems  
**Chapter 2:** Database Architecture and Data Models  
**Chapter 3:** The Relational Model  
**Chapter 4:** SQL: Structured Query Language  
**Chapter 5:** Database Design and ER Modeling  
**Chapter 6:** Relational Algebra and Calculus  
**Chapter 7:** Normalization and Database Design Theory  
**Chapter 8:** Transaction Management and Concurrency Control  
**Chapter 9:** Indexing, Hashing, and Query Optimization  
**Chapter 10:** Advanced Topics: NoSQL, Big Data, and Security  

---

### **Chapter Details**  

#### **Chapter 1: Introduction to Database Systems**  
- Definition and evolution of databases  
- Limitations of file-based systems  
- Components of a DBMS: Hardware, Software, Data, Users  
- Advantages and disadvantages of DBMS  
- Role of a Database Administrator (DBA)  

#### **Chapter 2: Database Architecture and Data Models**  
- Three-schema architecture: Internal, Conceptual, External  
- Data independence: Logical and Physical  
- Overview of data models: Hierarchical, Network, Relational, Object-oriented  
- Comparison of data models  

#### **Chapter 3: The Relational Model**  
- Basic concepts: Relations, Tuples, Attributes, Domains  
- Keys: Candidate, Primary, Foreign, Super Key  
- Integrity constraints: Entity, Referential, Domain  
- Relational operations: Select, Project, Join, Union, etc.  

#### **Chapter 4: SQL: Structured Query Language**  
- Data Definition Language (DDL): CREATE, ALTER, DROP  
- Data Manipulation Language (DML): SELECT, INSERT, UPDATE, DELETE  
- Clauses: WHERE, GROUP BY, HAVING, ORDER BY  
- Joins: INNER, OUTER, SELF, CROSS  
- Subqueries and correlated subqueries  

#### **Chapter 5: Database Design and ER Modeling**  
- Entity-Relationship (ER) model: Entities, Attributes, Relationships  
- Types of attributes: Simple, Composite, Derived, Multivalued  
- Relationship cardinalities: One-to-One, One-to-Many, Many-to-Many  
- Enhanced ER modeling: Specialization, Generalization, Aggregation  
- Converting ER diagrams to relational schemas  

#### **Chapter 6: Relational Algebra and Calculus**  
- Relational algebra operations: Unary and Binary  
- Formal query languages: Tuple Relational Calculus, Domain Relational Calculus  
- Expressive power and equivalence of algebra and calculus  
- Solving queries using relational algebra  

#### **Chapter 7: Normalization and Database Design Theory**  
- Functional dependencies and inference rules  
- Normal forms: 1NF, 2NF, 3NF, BCNF  
- Decomposition: Lossless join and dependency preservation  
- Multi-valued dependencies and 4NF  
- Introduction to 5NF and DKNF  

#### **Chapter 8: Transaction Management and Concurrency Control**  
- ACID properties: Atomicity, Consistency, Isolation, Durability  
- Transaction states and schedule serializability  
- Concurrency control: Lock-based protocols, Two-phase locking  
- Deadlock handling: Prevention, Detection, Resolution  
- Recovery techniques: Log-based recovery, Checkpoints  

#### **Chapter 9: Indexing, Hashing, and Query Optimization**  
- Indexing: Primary, Secondary, Dense, Sparse, Multilevel  
- B-tree and B+ tree indexing structures  
- Static and dynamic hashing techniques  
- Query processing: Parsing, Optimization, Evaluation  
- Cost estimation and query optimization algorithms  

#### **Chapter 10: Advanced Topics: NoSQL, Big Data, and Security**  
- Introduction to NoSQL databases: Document, Key-value, Column-family, Graph  
- CAP theorem and BASE properties  
- Big Data technologies: Hadoop, MapReduce, Spark  
- Database security: Authentication, Authorization, Encryption, SQL Injection  
- Future trends: Cloud databases, Blockchain in databases  

---  

# **Database Systems: A Theoretical Foundation**

## **Chapter 1: Introduction to Database Systems**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Define a database and a Database Management System (DBMS).
2. Explain the disadvantages of traditional file-based systems.
3. Identify and describe the major components of a DBMS.
4. Articulate the advantages and responsibilities introduced by a DBMS.
5. Understand the roles within a database environment, particularly the Database Administrator.

---

### **Theoretical Explanations with Examples**

#### **1. Definition and Evolution of Databases**
A **database** is an organized, persistent collection of logically related data. A **Database Management System (DBMS)** is the software that facilitates the creation, management, and use of databases.

**Evolution:** Data management evolved from manual files to computerized file systems (1960s), which led to problems like data redundancy and inconsistency. The first DBMSs emerged in the late 1960s, introducing the concept of data as an integrated resource independent of application programs. The relational model, proposed by E.F. Codd in 1970, revolutionized the field and remains dominant today.

#### **2. Limitations of File-Based Systems**
File-based systems store data in separate, application-specific files.

**Example:** A university uses one file (`students.txt`) for the registrar's office and another (`dorm_assignments.txt`) for housing. Both files contain student names and IDs.
*   **Data Redundancy:** The same data (name, ID) is stored in multiple places, wasting storage.
*   **Data Inconsistency:** If a student changes their name in the registrar's file but not in housing, the data becomes inconsistent.
*   **Data Isolation:** Data is scattered in different files with different formats, making it hard to write programs that need combined data.
*   **Lack of Integrity:** It's difficult to enforce rules (e.g., "every student must have an ID") across multiple independent files.
*   **Atomicity Problems:** If a system crashes while updating two related files, one file might be updated while the other is not, leading to an incorrect state.

#### **3. Components of a DBMS**
A DBMS is a complex software system with several integrated components:
*   **Hardware:** The physical devices (servers, storage, memory).
*   **Software:** The DBMS application itself (e.g., MySQL, Oracle). It includes the **database engine** (core service for data access) and various tools.
*   **Data:** The most critical component. It exists at three levels: physical (bits on disk), logical (tables and rows), and view (what the end-user sees).
*   **Users:**
    *   **End Users:** Interact via applications (e.g., a student checking grades).
    *   **Application Programmers:** Write code that interacts with the DBMS.
    *   **Database Administrators (DBAs):** Manage the system, design, security, and performance.
    *   **System Analysts/Designers:** Design the database structure.

#### **4. Advantages and Disadvantages of DBMS**
**Advantages:**
*   **Data Abstraction:** Applications see logical data, not physical storage details.
*   **Minimized Redundancy & Inconsistency:** Single, integrated data source.
*   **Data Sharing & Concurrent Access:** Controlled multi-user access.
*   **Data Integrity & Security:** Centralized enforcement of rules (constraints) and access controls.
*   **Data Persistence:** Reliable, long-term storage.
*   **Backup & Recovery:** Built-in mechanisms to protect against failure.

**Disadvantages:**
*   **Complexity:** Significant overhead in software, design, and management.
*   **Cost:** Licensing, powerful hardware, and skilled personnel (DBAs).
*   **Performance Overhead:** Abstraction layers can impact speed for very specific, high-performance tasks.
*   **Single Point of Failure:** The central DBMS becomes a critical component.

#### **5. Role of a Database Administrator (DBA)**
The DBA is the custodian of the database. Key responsibilities include:
*   **Design & Implementation:** Creating the initial database schema.
*   **Security:** Defining user accounts, authentication, and authorization (who can access what).
*   **Performance Tuning:** Monitoring and optimizing queries and storage.
*   **Backup & Recovery:** Planning and testing procedures to prevent data loss.
*   **Data Integrity:** Defining and enforcing business rules within the database.

---

### **Chapter Summary**
This chapter introduced the fundamental concepts of database systems. We contrasted the problematic file-based approach with the integrated, controlled approach of a DBMS. We defined the core components—hardware, software, data, and users—and highlighted the pivotal role of the Database Administrator. Understanding the advantages (abstraction, integrity, security) and the associated costs (complexity, overhead) provides a foundational perspective for why the formal theory and design principles covered in subsequent chapters are essential.

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  What is the primary difference between a database and a DBMS?
2.  List three specific problems inherent in file-based data management.
3.  Explain the concept of "data inconsistency" and how a DBMS helps prevent it.
4.  Describe the role of an End User versus an Application Programmer in a database environment.
5.  Why is the DBA role critical in an organization that relies on a DBMS?

#### **Exercises**
1.  **Scenario Analysis:** Imagine a small doctor's office using separate spreadsheet files for Patient Records, Appointments, and Billing. Identify at least two potential issues from this chapter that are likely to occur in this setup.
2.  **Advantages/Disadvantages:** A startup is building a simple, single-user application to manage a personal book collection. Argue for or against using a full-fledged DBMS like PostgreSQL versus a simple file (e.g., a CSV or JSON file). List your reasons.
3.  **Role Identification:** For a university's course registration system, provide an example of an action performed by:
    *   An End User.
    *   An Application Programmer.
    *   The Database Administrator.
4.  **Critical Thinking:** The text lists "Single Point of Failure" as a disadvantage. What strategies can a DBA employ to mitigate this risk?

---

# **Database Systems: A Theoretical Foundation**

## **Chapter 2: Database Architecture and Data Models**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Describe the three-schema architecture of a DBMS and its purpose.
2. Distinguish between logical and physical data independence.
3. Compare and contrast the major historical data models.
4. Explain how different data models represent relationships between data.
5. Evaluate the suitability of different data models for various applications.

---

### **Theoretical Explanations with Examples**

#### **1. Three-Schema Architecture**
Proposed by the ANSI/SPARC committee in the 1970s, this architecture aims to separate user applications from the physical database, providing three levels of abstraction:

**External Level (View Level):** The "user views." Different users or applications see different, customized perspectives of the database.
*   **Example:** In a university DB:
    *   A student portal view shows `Student(Courses, Grades)`.
    *   A billing office view shows `Student(Tuition_Owed, Payment_History)`.
    *   Both are derived from the same underlying data.

**Conceptual Level (Logical Level):** The community view. It describes **what** data is stored and the relationships among them, hiding physical storage details. It uses a conceptual data model (like the ER model).
*   **Example:** The complete schema: `Student(StuID, Name, DoB, Dept)`, `Course(CrsCode, Title, Credits)`, `Enrolls(StuID, CrsCode, Grade)`.

**Internal Level (Physical Level):** Describes **how** the data is physically stored. It deals with data structures, file organization, indexing, and compression.
*   **Example:** "The `Student` table is stored in file `STUD.DAT` using a B+ tree index on `StuID`, with records blocked 4KB per page."

#### **2. Data Independence**
The ability to change one schema level without affecting the next higher level.
*   **Logical Data Independence:** The capacity to change the conceptual schema without altering external schemas or application programs.
    *   **Example:** Adding an `Email` column to the `Student` table should not break the student portal view that doesn't use email. The view definition simply ignores the new column.
*   **Physical Data Independence:** The capacity to change the internal schema without altering the conceptual schema.
    *   **Example:** Changing the index on `Student` from a B+ tree to a hash index, or moving the database to a new storage device, should not require any change to the `Student` table definition or the queries written against it.

#### **3. Overview of Data Models**
A **data model** is a collection of conceptual tools for describing data, data relationships, data semantics, and consistency constraints.

**A. Hierarchical Model (1960s):** Organizes data in a tree-like structure. Each record has one parent and many children (1:N relationships).
*   **Example:** A company database. A `Department` record is the parent of multiple `Employee` records, each of which is parent to multiple `Project` records.
*   **Limitation:** Cannot directly represent M:N relationships or records with multiple parents.

**B. Network Model (1970s):** An extension of the hierarchical model that allows a record to have multiple parents. Uses sets (owner-member relationships).
*   **Example:** The same database can now show an `Employee` working on multiple `Projects` and belonging to a `Department`. An `Employee` record can participate in two "sets": `Department-Employee` and `Project-Employee`.
*   **Limitation:** Extremely complex for programmers to navigate; loss of data independence.

**C. Relational Model (1970s-Present):** Represents data and relationships as collections of **tables (relations)**. Each table has rows (tuples) and columns (attributes). Relationships are represented by matching values in columns.
*   **Example:** The university database with `Student`, `Course`, and `Enrolls` tables. A student's enrollment in a course is indicated by a row in `Enrolls` containing the student's `StuID` and the course's `CrsCode`.
*   **Advantage:** Simple, declarative (users say *what* they want, not *how* to get it), high data independence.

**D. Object-Oriented Model (1980s-1990s):** Encapsulates data and methods that operate on that data into **objects**. Objects are grouped into classes, and classes can inherit from other classes.
*   **Example:** A `Student` object contains not just data (name, ID) but also methods like `calculateGPA()` or `registerForCourse(c)`.
*   **Use Case:** Particularly suited for complex data types (CAD, multimedia) where behavior is tightly coupled with data.

#### **4. Comparison of Data Models**
| **Feature**           | **Hierarchical**       | **Network**            | **Relational**         | **Object-Oriented**    |
|-----------------------|------------------------|------------------------|------------------------|------------------------|
| **Structure**         | Tree                   | Graph                  | Table                  | Class/Object Graph     |
| **Relationship Rep.** | Parent-Child (1:N)     | Owner-Member Sets      | Foreign Keys           | Object References      |
| **Flexibility**       | Low                    | Moderate               | High                   | Very High              |
| **Complexity**        | Low (for simple trees) | High (pointer chasing) | Low (for users)        | High                   |
| **Data Independence** | Low                    | Low                    | High                   | Moderate               |
| **Query Style**       | Navigational           | Navigational           | Declarative (SQL)      | Navigational/OOP       |

---

### **Chapter Summary**
This chapter explored the architectural blueprint of a DBMS through the three-schema architecture, which is fundamental to achieving data independence—a core benefit of using a DBMS. We then traced the evolution of data models from the restrictive hierarchical model, through the more flexible but complex network model, to the dominant relational model based on mathematical set theory. Finally, we examined the object-oriented model as a response to the limitations of the relational model for complex data types. Understanding these models provides historical context and a framework for evaluating the modern and emerging models discussed in Chapter 10.

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  What is the primary goal of the three-schema architecture?
2.  Explain the difference between an external schema and a conceptual schema. Provide an example.
3.  Why is physical data independence easier to achieve than logical data independence?
4.  How does the network model solve the primary limitation of the hierarchical model?
5.  What fundamental abstraction does the relational model use to represent both entities and relationships?

#### **Exercises**
1.  **Architecture Mapping:** For a library database with tables `Book`, `Member`, and `Loan`, design:
    *   An **external view** for a member searching for available books.
    *   The **conceptual schema** (list tables and key attributes).
    *   One aspect of the **internal schema** (e.g., choice of index).
2.  **Independence Scenario:** A DBA decides to partition a large `Sales` table into two physical files based on year (`Sales_2023`, `Sales_2024`). Which type of data independence protects application programs from this change? What if they add a `SalesRegion` column to the table?
3.  **Model Translation:** Sketch how you would represent the following scenario in both a **hierarchical** and a **relational** model: A `Doctor` treats many `Patients`, and a `Patient` may be treated by many `Doctors` (an M:N relationship). What is the key difference?
4.  **Critical Analysis:** The object-oriented model bundles data and methods. Argue one advantage and one disadvantage of this approach compared to the relational model, where data is separate from application code.

---

### **References for Further Reading**
1.  Tsichritzis, D. C., & Klug, A. (1978). "The ANSI/X3/SPARC DBMS Framework: Report of the Study Group on Database Management Systems." *Information Systems*. (The original framework proposal).
2.  Bachman, C. W. (1973). "The Programmer as Navigator." *Communications of the ACM*. (Turing Award lecture presenting the network model perspective).
3.  Codd, E. F. (1980). "Data Models in Database Management." *ACM SIGMOD Record*. (Codd's comparison of early data models).
4.  Bertino, E., & Martino, L. (1993). *Object-Oriented Database Systems: Concepts and Architectures*. Addison-Wesley. (A thorough treatment of the OO model).

---
## **Chapter 3: The Relational Model**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Define the core components of the relational model: relation, tuple, attribute, and domain.
2. Classify and define various types of keys and their purposes.
3. Specify and apply integrity constraints to enforce data correctness.
4. Describe fundamental relational operations at a conceptual level.
5. Understand the mathematical set-theoretic foundation of the model.

---

### **Theoretical Explanations with Examples**

#### **1. Basic Concepts**
The relational model, introduced by E.F. Codd, is based on the mathematical concept of a **relation**.

*   **Relation (Table):** A set of tuples. It is *unordered*.
    *   **Example:** `Student`
*   **Tuple (Row):** An ordered set of attribute values representing a single entity.
    *   **Example:** `(101, 'Alice', 'CS', 3.8)`
*   **Attribute (Column):** A named column of a relation, representing a property. Each has a **domain**.
*   **Domain:** The set of allowable values for an attribute. Defines data type and constraints.
    *   **Example:** Domain for `GPA` is a decimal number between 0.0 and 4.0.
    *   **Example:** Domain for `DeptCode` is the set `{'CS', 'MA', 'PH', 'EN'}`.

**Important:** A relation is a *set*, so all tuples must be distinct. The order of tuples is irrelevant.

#### **2. Keys**
Keys are attributes (or sets) used to identify tuples uniquely.

*   **Super Key:** Any set of attributes that uniquely identifies a tuple.
    *   **Example:** `{StuID}`, `{StuID, Name}`, `{Name, Email}` (if email is unique).
*   **Candidate Key:** A *minimal* super key (no proper subset is a super key).
    *   **Example:** `{StuID}` is a candidate key. `{StuID, Name}` is a super key but not a candidate key (since `StuID` alone is sufficient).
*   **Primary Key (PK):** The candidate key chosen by the database designer to be the main identifier. Cannot contain NULL.
    *   **Example:** `StuID` is the PK for `Student`.
*   **Foreign Key (FK):** An attribute (or set) in one relation `R1` that refers to the PRIMARY KEY of another relation `R2`. It establishes a relationship and must match a PK value in `R2` or be NULL.
    *   **Example:** In the `Enrolls(StuID, CrsCode, Grade)` table, `StuID` is a FK referencing `Student(StuID)`, and `CrsCode` is a FK referencing `Course(CrsCode)`.

#### **3. Integrity Constraints**
Rules to ensure the accuracy and consistency of data.

*   **Domain Constraint:** Every attribute value must be an atomic value from its domain.
    *   **Enforced by:** Data type (INTEGER, VARCHAR), CHECK clauses (`GPA >= 0.0 AND GPA <= 4.0`).
*   **Entity Integrity:** No attribute of a primary key can be NULL. Ensures every tuple is identifiable.
*   **Referential Integrity:** A FK value must either match a PK value in the referenced relation or be entirely NULL.
    *   **Example:** An `Enrolls` tuple with `StuID=999` is invalid if no student with `StuID=999` exists.
    *   **Actions:** DBMS enforces this via `ON DELETE` and `ON UPDATE` rules (`CASCADE`, `SET NULL`, `RESTRICT`).

#### **4. Relational Operations**
Operations take one or more relations as input and produce a new relation as output (closure property).

*   **Select (σ):** Chooses a subset of tuples satisfying a predicate.
    *   **Example:** `σ_(Dept='CS' AND GPA > 3.5)(Student)` returns CS students with high GPA.
*   **Project (Π):** Chooses a subset of columns, removing duplicates.
    *   **Example:** `Π_(Name, Dept)(Student)` returns all name-dept pairs.
*   **Union (∪), Intersection (∩), Set Difference (-):** Standard set operations (require union compatibility).
*   **Cartesian Product (×):** Combines every tuple of R with every tuple of S.
*   **Join (⨝):** A filtered Cartesian product, typically on a matching condition. The most important operation.
    *   **Example:** `Student ⨝_(Student.StuID = Enrolls.StuID) Enrolls` combines student and enrollment data.
*   **Rename (ρ):** Renames a relation or its attributes.

---

### **Chapter Summary**
This chapter established the rigorous mathematical foundation of the relational model. We defined its core building blocks—relations, tuples, attributes, and domains—and emphasized its set-theoretic nature. The concept of keys (super, candidate, primary, foreign) is crucial for tuple identification and relationship establishment. Integrity constraints (domain, entity, referential) are the rules that safeguard data quality. Finally, we introduced the fundamental relational algebra operations that form the basis for all database querying. This theoretical groundwork is essential for understanding SQL (Chapter 4) and relational algebra (Chapter 6).

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  Why must all tuples in a relation be distinct? What mathematical concept does this reflect?
2.  Explain the difference between a candidate key and a primary key.
3.  What is the purpose of a foreign key? How does it relate to the concept of referential integrity?
4.  Why is the "closure property" of relational operations important?
5.  How does a Join operation differ from a Cartesian Product?

#### **Exercises**
1.  **Key Identification:** For a `Book(ISBN, Title, AuthorID, Publisher, Year)` table, assume:
    *   ISBN is unique globally.
    *   Title and AuthorID together are unique.
    *   A special library accession number `AccNum` is also stored and unique.
    Identify all super keys and candidate keys. Suggest a primary key.
2.  **Constraint Formulation:** For a `Flight(FlightID, DepAirport, ArrAirport, DepTime)` table, write natural language descriptions for:
    *   A domain constraint on `DepTime`.
    *   An entity integrity constraint.
    *   A referential integrity constraint (hint: airports should exist in an `Airport` table).
3.  **Operation Sketch:** Given:
    *   `Employee(EID, Name, Dept)`: {(101, 'Bob', 'Sales'), (102, 'Alice', 'HR')}
    *   `Project(PID, EID, Hours)`: {(P1, 101, 20), (P2, 101, 15), (P1, 102, 10)}
    *   Show the resulting relation for: `Π_Name(σ_Hours>15(Employee ⨝_(Employee.EID=Project.EID) Project))`.
4.  **Design Analysis:** In the `Enrolls` table example, why is it necessary for the foreign key to be able to be NULL? Provide a scenario.

---
# **Chapter 4: SQL: Structured Query Language**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Distinguish between SQL's Data Definition Language (DDL) and Data Manipulation Language (DML).
2. Construct complex queries using SELECT statements with various clauses and joins.
3. Design and implement database schemas using CREATE, ALTER, and DROP statements.
4. Write nested queries using subqueries and correlated subqueries.
5. Understand SQL's role as both a data definition and data manipulation language.

---

### **Theoretical Explanations with Examples**

#### **1. SQL Overview and Classification**
SQL (Structured Query Language) is a standardized language for managing relational databases. It serves three main functions:

**A. Data Definition Language (DDL):** Commands that define the database structure.
*   `CREATE`: Defines new database objects (tables, views, indexes).
*   `ALTER`: Modifies existing database objects.
*   `DROP`: Removes database objects.
*   `TRUNCATE`: Removes all records from a table (DDL, not DML, as it cannot be rolled back in some systems).

**B. Data Manipulation Language (DML):** Commands that work with data within objects.
*   `SELECT`: Retrieves data from one or more tables.
*   `INSERT`: Adds new rows to a table.
*   `UPDATE`: Modifies existing rows.
*   `DELETE`: Removes rows from a table.

**C. Data Control Language (DCL):** Commands for security and access control (`GRANT`, `REVOKE`).

**Theoretical Note:** SQL is a **declarative language**. You specify *what* data you want, not *how* to retrieve it. The DBMS's query optimizer determines the most efficient execution plan based on relational algebra operations.

#### **2. Data Definition Language (DDL) in Detail**

**CREATE TABLE:** Defines a table's structure, columns, data types, and constraints.

```sql
-- Example: Creating the Student table
CREATE TABLE Student (
    StuID INT PRIMARY KEY,            -- Primary key constraint
    Name VARCHAR(50) NOT NULL,        -- NOT NULL constraint
    Dept CHAR(4) DEFAULT 'Undeclared',-- Default value
    GPA DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 4.0), -- Domain constraint
    AdvisorID INT,                    -- Will be a foreign key
    CONSTRAINT FK_Student_Teacher 
        FOREIGN KEY (AdvisorID) REFERENCES Teacher(TID) 
        ON DELETE SET NULL            -- Referential integrity action
);
```

**ALTER TABLE:** Modifies an existing table structure.

```sql
-- Add a new column
ALTER TABLE Student ADD COLUMN Email VARCHAR(100);

-- Add a constraint after table creation
ALTER TABLE Student ADD CONSTRAINT Unique_Email UNIQUE(Email);

-- Modify a column's data type
ALTER TABLE Student ALTER COLUMN Dept TYPE VARCHAR(10);

-- Drop a column
ALTER TABLE Student DROP COLUMN Email;
```

**DROP TABLE:** Removes a table and its data entirely.

```sql
DROP TABLE Student CASCADE; -- CASCADE also drops dependent objects
```

#### **3. Data Manipulation Language (DML) Core: The SELECT Statement**
The `SELECT` statement implements relational algebra operations.

**Basic Syntax:**
```sql
SELECT [DISTINCT] column_list
FROM table_list
[WHERE condition]
[GROUP BY grouping_columns]
[HAVING group_condition]
[ORDER BY sort_columns];
```

**Clause-by-Clause Analysis:**

*   **SELECT:** Implements projection (Π). Use `DISTINCT` to eliminate duplicates.
    ```sql
    SELECT Dept FROM Student; -- May have duplicates
    SELECT DISTINCT Dept FROM Student; -- Eliminates duplicates
    ```

*   **WHERE:** Implements selection (σ). Filters rows before grouping.
    ```sql
    SELECT * FROM Student WHERE GPA > 3.5 AND Dept = 'CS';
    ```

*   **GROUP BY:** Groups rows sharing the same values in specified columns, enabling aggregate functions.
    ```sql
    -- Find average GPA per department
    SELECT Dept, AVG(GPA) AS AvgGPA 
    FROM Student 
    GROUP BY Dept;
    ```

*   **HAVING:** Filters groups after aggregation. Unlike WHERE, it can reference aggregate functions.
    ```sql
    -- Departments with average GPA > 3.0
    SELECT Dept, AVG(GPA) AS AvgGPA 
    FROM Student 
    GROUP BY Dept 
    HAVING AVG(GPA) > 3.0;
    ```

*   **ORDER BY:** Sorts the result set.
    ```sql
    SELECT Name, GPA FROM Student ORDER BY GPA DESC, Name ASC;
    ```

**Aggregate Functions:** `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`. They operate on groups of rows.

#### **4. Joins: Combining Data from Multiple Tables**
Joins implement the relational algebra join operation (⨝).

**A. INNER JOIN:** Returns only rows where there is a match in both tables.
```sql
-- Explicit INNER JOIN syntax (preferred)
SELECT S.Name, E.CrsCode, E.Grade
FROM Student S 
INNER JOIN Enrolls E ON S.StuID = E.StuID;

-- Implicit INNER JOIN (old style, not recommended)
SELECT S.Name, E.CrsCode, E.Grade
FROM Student S, Enrolls E
WHERE S.StuID = E.StuID;
```

**B. OUTER JOIN:** Returns all rows from one table, plus matched rows from the other. Missing values are NULL.
*   **LEFT OUTER JOIN:** All rows from the left table.
    ```sql
    -- List all students and their enrollments (if any)
    SELECT S.Name, E.CrsCode
    FROM Student S 
    LEFT OUTER JOIN Enrolls E ON S.StuID = E.StuID;
    -- A student with no enrollments will appear with NULL for CrsCode
    ```
*   **RIGHT OUTER JOIN:** All rows from the right table.
*   **FULL OUTER JOIN:** All rows from both tables.

**C. CROSS JOIN:** Cartesian product of both tables. Rarely used intentionally.
```sql
SELECT * FROM Student CROSS JOIN Course;
```

**D. SELF JOIN:** Joining a table to itself. Requires table aliases.
```sql
-- Find students in the same department (excluding self-pairs)
SELECT S1.Name AS Student1, S2.Name AS Student2, S1.Dept
FROM Student S1, Student S2
WHERE S1.Dept = S2.Dept AND S1.StuID < S2.StuID;
```

#### **5. Subqueries and Correlated Subqueries**
A subquery is a query nested inside another query.

**A. Scalar Subquery:** Returns a single value. Used with comparison operators (`=`, `>`, `<`).
```sql
-- Find students with GPA above the university average
SELECT Name, GPA
FROM Student
WHERE GPA > (SELECT AVG(GPA) FROM Student);
```

**B. Set-Membership Subqueries:** Use `IN` or `NOT IN`. The subquery returns a set of values.
```sql
-- Find students enrolled in 'Database Systems'
SELECT Name
FROM Student
WHERE StuID IN (
    SELECT StuID 
    FROM Enrolls 
    WHERE CrsCode = (
        SELECT CrsCode FROM Course WHERE Title = 'Database Systems'
    )
);
```

**C. Correlated Subquery:** The inner query references a column from the outer query. Executed repeatedly, once for each row of the outer query.
```sql
-- Find students who have enrolled in at least one course
SELECT S.Name
FROM Student S
WHERE EXISTS (
    SELECT 1 
    FROM Enrolls E 
    WHERE E.StuID = S.StuID  -- Correlation: references S.StuID
);

-- Find the course(s) with the highest enrollment count per department
SELECT C.Dept, C.Title, COUNT(E.StuID) as EnrollCount
FROM Course C 
JOIN Enrolls E ON C.CrsCode = E.CrsCode
GROUP BY C.CrsCode, C.Dept, C.Title
HAVING COUNT(E.StuID) = (
    SELECT MAX(cnt)
    FROM (
        SELECT C2.Dept, COUNT(E2.StuID) as cnt
        FROM Course C2 JOIN Enrolls E2 ON C2.CrsCode = E2.CrsCode
        WHERE C2.Dept = C.Dept  -- Correlation: references C.Dept
        GROUP BY C2.CrsCode
    ) AS DeptMax
);
```

**Theoretical Note:** Correlated subqueries are computationally expensive. Many can be rewritten as joins, which the optimizer often handles more efficiently. However, they are conceptually powerful for expressing certain conditions.

#### **6. INSERT, UPDATE, DELETE**

**INSERT:**
```sql
-- Insert specific values
INSERT INTO Student (StuID, Name, Dept, GPA) 
VALUES (105, 'Bob Chen', 'MATH', 3.9);

-- Insert from a query result
INSERT INTO HighAchievers (StuID, Name)
SELECT StuID, Name FROM Student WHERE GPA > 3.8;
```

**UPDATE:**
```sql
-- Give all CS students a 0.1 GPA bonus (capped at 4.0)
UPDATE Student
SET GPA = LEAST(GPA + 0.1, 4.0)
WHERE Dept = 'CS';
```

**DELETE:**
```sql
-- Delete all enrollments for a discontinued course
DELETE FROM Enrolls
WHERE CrsCode = 'OLD101';

-- Delete students who have never enrolled (using a correlated subquery)
DELETE FROM Student S
WHERE NOT EXISTS (
    SELECT 1 FROM Enrolls E WHERE E.StuID = S.StuID
);
```

---

### **Chapter Summary**
This chapter provided a comprehensive overview of SQL, the universal language for relational databases. We distinguished between its definitional (DDL) and manipulative (DML) components, demonstrating how to create and modify database structures. The core of the chapter focused on the powerful `SELECT` statement, exploring its clauses and how they map to relational algebra operations. We covered various join types for combining data, with special attention to outer joins for preserving unmatched rows. The concept of subqueries, particularly correlated subqueries, was introduced as a method for expressing complex, multi-step queries. While SQL is declarative, understanding its operational semantics is crucial for writing correct and efficient queries, a foundation that will be built upon in later chapters on optimization.

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  Explain the key difference between the `WHERE` and `HAVING` clauses. Provide an example where using `WHERE` with an aggregate function would cause an error.
2.  What is the practical difference between `INNER JOIN` and `LEFT OUTER JOIN`? When would you use each?
3.  Why are correlated subqueries generally less efficient than equivalent join queries? Why might you still use them?
4.  Describe a scenario where you would use `TRUNCATE TABLE` instead of `DELETE FROM table`.
5.  How does the `GROUP BY` clause relate to the use of aggregate functions in the `SELECT` list?

#### **Exercises**
**Use the University Schema:**
- `Student(StuID, Name, Dept, GPA)`
- `Course(CrsCode, Title, Credits, Dept)`
- `Enrolls(StuID, CrsCode, Grade)`
- `Teacher(TID, Name, Dept)`
- `Teaches(TID, CrsCode, Semester)`

1.  **DDL Exercise:** Create the `Teaches` table. It should have foreign keys referencing `Teacher(TID)` and `Course(CrsCode)`. Include columns for `Semester` (e.g., 'Fall2023') and `Room` (optional). Define an appropriate primary key. Add a CHECK constraint to ensure `Semester` follows a pattern like 'SeasonYYYY'.

2.  **Basic Queries:**
    a. List the names and GPAs of all 'PHYS' department students in descending order of GPA.
    b. Find the total number of students enrolled in each course (show course code and count). Only show courses with more than 10 students.
    c. Find the average grade given in each course (use the `Enrolls` table). Show course code and average grade, rounded to two decimals.

3.  **Join Queries:**
    a. Produce a list showing `Student Name`, `Course Title`, and `Grade` for all enrollments. Include students who have not enrolled in any course (they should appear with NULL for course title and grade).
    b. List all professors and the titles of the courses they taught in 'Fall2023'. If a professor taught no courses that semester, they should still appear on the list.

4.  **Subquery Challenges:**
    a. Find the name(s) of the student(s) with the highest GPA in the university. *(Hint: Use a subquery in the WHERE clause.)*
    b. **Correlated Subquery:** List all courses that have an enrollment count **above the average enrollment count** of courses in their own department. Show `CrsCode`, `Title`, `Dept`, and enrollment count. *(This requires a correlated subquery in the HAVING clause.)*

5.  **Data Modification:**
    a. A new student, 'Diana Lee' (StuID: 200, Dept: 'CS', GPA: 3.5), enrolls in 'Database Systems'. Write the `INSERT` statement(s) to add her to the database and her enrollment. Assume you know the course code for 'Database Systems' is 'CS305'.
    b. Due to a grading error, increase all 'A-' grades in course 'CS305' to 'A'. Write the `UPDATE` statement.

---
# **Chapter 5: Database Design and ER Modeling**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Design Entity-Relationship (ER) diagrams to model real-world data requirements.
2. Distinguish between different types of attributes and relationships.
3. Apply Enhanced ER (EER) modeling constructs including specialization, generalization, and aggregation.
4. Transform ER/EER diagrams into equivalent relational database schemas.
5. Understand the role of ER modeling in the database design lifecycle.

---

### **Theoretical Explanations with Examples**

#### **1. The Entity-Relationship Model Overview**
The ER model, developed by Peter Chen in 1976, is a **conceptual data modeling** technique that provides a high-level, semantic view of data. It focuses on what data should be stored rather than how it will be stored (logical/physical design). ER models serve as a communication tool between stakeholders and database designers before implementation.

**Basic Components:**
- **Entities:** Real-world objects or concepts distinguishable from others.
  *Example:* `Student`, `Course`, `Professor`, `Department`
- **Attributes:** Properties or characteristics of entities.
  *Example:* For `Student`: `StudentID`, `Name`, `BirthDate`
- **Relationships:** Associations among two or more entities.
  *Example:* `Student` *enrolls in* `Course`

#### **2. Entity Types, Entity Sets, and Keys**
- **Entity Type:** A category of entities with common properties (like a class in programming).
- **Entity Set:** A collection of entities of the same type (like instances of a class).
- **Key Attributes:** An attribute (or combination) that uniquely identifies each entity in an entity set.
  - **Candidate Key:** Minimal set of attributes that uniquely identifies an entity.
  - **Primary Key:** The chosen candidate key for the entity type.

**Graphical Notation:** Entities are represented as rectangles, with the entity name in uppercase.
```
     ┌─────────────┐
     │   STUDENT   │
     └─────────────┘
```

#### **3. Types of Attributes**
Attributes are represented as ovals connected to their entity.

*   **Simple vs. Composite:**
    - **Simple:** Atomic, indivisible.
      *Example:* `Age`, `Salary`
    - **Composite:** Can be divided into subparts.
      *Example:* `Name` → `FirstName`, `MiddleName`, `LastName`
      ```
      STUDENT ─── Name ───┬── FirstName
                          ├── MiddleName
                          └── LastName
      ```

*   **Single-Valued vs. Multivalued:**
    - **Single-Valued:** Holds a single value for an entity.
      *Example:* `StudentID`, `BirthDate` (a person has one birthdate)
    - **Multivalued:** Holds multiple values for an entity. Represented by a double oval.
      *Example:* `PhoneNumber` (a person may have multiple), `EmailAddress`
      ```
      STUDENT ─── (PhoneNumber)  (double oval)
      ```

*   **Stored vs. Derived:**
    - **Stored:** Persistently stored in the database.
      *Example:* `BirthDate`
    - **Derived:** Can be calculated from other attributes. Represented by a dashed oval.
      *Example:* `Age` (calculated from `BirthDate` and current date)
      ```
      STUDENT ──⫶ Age ⫶  (dashed oval)
               /
        BirthDate
      ```

#### **4. Relationship Types and Cardinality Constraints**
Relationships are represented as diamonds connecting participating entities.

*   **Degree of Relationship:** Number of participating entity types.
    - **Binary (Degree 2):** Most common. *Example:* `Student` *Enrolls* `Course`
    - **Ternary (Degree 3):** *Example:* `Doctor` *Prescribes* `Drug` *for* `Patient`
    - **Unary (Recursive):** Relationship within the same entity type. *Example:* `Employee` *Supervises* `Employee`

*   **Cardinality Ratios (Constraints):** Specify the maximum number of relationship instances an entity can participate in.
    - **One-to-One (1:1):** An entity in A is associated with at most one entity in B, and vice versa.
      *Example:* `Manager` *Heads* `Department` (a manager heads one department, a department has one head manager).
      ```
      MANAGER ──(Heads)── DEPARTMENT
           1               1
      ```

    - **One-to-Many (1:N):** An entity in A is associated with many entities in B, but an entity in B is associated with at most one entity in A.
      *Example:* `Department` *Employs* `Professor` (a department employs many professors, a professor works for one department).
      ```
      DEPARTMENT ──(Employs)── PROFESSOR
           1                       N
      ```

    - **Many-to-Many (M:N):** An entity in A is associated with many entities in B, and vice versa.
      *Example:* `Student` *Enrolls* `Course` (a student enrolls in many courses, a course has many students).
      ```
      STUDENT ──(Enrolls)── COURSE
          M                    N
      ```

*   **Participation Constraints:** Specify whether the existence of an entity depends on its relationship with another entity.
    - **Total Participation (Existence Dependency):** Every entity must participate in the relationship. Represented by a double line.
      *Example:* Every `Enrollment` record must be associated with a `Student`. (A student cannot exist without being enrolled in at least one course? No, that's entity-dependent. Better: In an `Enrolls` relationship, the participation of `Enrollment` entity in the relationship with `Student` is total if every enrollment must have a student.)
      *Actually, in a relationship set, we talk about participation of an entity set in a relationship.*
      *Example:* In the `Works_For` relationship between `Employee` and `Department`, if every employee must work for a department, then `Employee`'s participation is total.
      ```
      EMPLOYEE ──(Works_For)─────── DEPARTMENT
      (double line)   (single line)
      ```

    - **Partial Participation:** Not every entity must participate.
      *Example:* Not every `Employee` manages a project (so `Employee`'s participation in the `Manages` relationship is partial).

#### **5. Attributes of Relationships**
Relationships can also have attributes. These describe properties of the relationship, not the participating entities.

*Example:* In the `Student` *Enrolls* `Course` M:N relationship, `Grade` is an attribute of the relationship (the grade is specific to a particular student in a particular course).
```
STUDENT ──(Enrolls)── COURSE
             │
           Grade
```

#### **6. Weak Entity Types**
A **weak entity type** does not have a key attribute of its own. Its existence is dependent on another entity, called the **identifying owner**. The relationship connecting a weak entity to its owner is the **identifying relationship**.

- **Characteristics:**
  - Weak entity has a **partial key** (discriminator) that, combined with the owner's key, uniquely identifies weak entities.
  - The identifying relationship is typically **total** (double line) and **one-to-many** from owner to weak entity.
  - Represented by a double rectangle (weak entity) and double diamond (identifying relationship).

*Example:* `Dependent` is a weak entity of `Employee`. `DependentName` is the partial key. A dependent cannot exist without an employee.
```
EMPLOYEE ──(Has)── DEPENDENT
  1 (double line)   N (double rectangle)
         │
   DependentName (partial key)
```

#### **7. Enhanced ER (EER) Modeling Concepts**
Extensions to the basic ER model to represent more complex semantics.

*   **Specialization and Generalization:**
    - **Specialization:** Top-down process of defining subclasses of a superclass based on distinguishing characteristics.
      *Example:* `Person` is specialized into `Student` and `Professor`.
    - **Generalization:** Bottom-up process of identifying a common superclass from multiple entity types.
      *Example:* `Student` and `Professor` are generalized into `Person`.

    **Constraints on Specialization:**
    - **Disjointness:**
      - **Disjoint (d):** An entity can be a member of at most one subclass. (Represented by 'd' in circle)
        *Example:* A `Person` is either a `Student` or `Professor`, not both.
      - **Overlapping (o):** An entity can be a member of multiple subclasses. (Represented by 'o' in circle)
        *Example:* A `Person` can be both `Student` and `Staff` (a teaching assistant).
    - **Completeness:**
      - **Total:** Every entity in the superclass must belong to at least one subclass. (Double line from superclass to circle)
        *Example:* Every `Person` must be either a `Student` or `Professor`.
      - **Partial:** Entities in the superclass may not belong to any subclass. (Single line)
        *Example:* Some `Person` entities may be neither `Student` nor `Professor` (e.g., alumni).

    **Graphical Notation:** Superclass connected to a circle (with 'd' or 'o'), with lines to subclasses (represented as rectangles). Subclasses inherit all attributes and relationships of the superclass.

*   **Aggregation:** Treats a relationship (and its participating entities) as a higher-level entity, allowing it to participate in further relationships. Used when a relationship itself needs to be related to another entity.

    *Example:* `Employee` *WorksOn* `Project` forms an aggregation that can then be assigned a `Manager`.
    ```
    EMPLOYEE ──(WorksOn)── PROJECT
                    │
                (Aggregate)──(Assigned)── MANAGER
    ```
    *Alternative without aggregation:* A ternary relationship `Employee`, `Project`, `Manager` would be less clear.

#### **8. Mapping ER/EER Diagrams to Relational Schemas**
Systematic rules to convert a conceptual ER model into a logical relational schema.

1.  **Mapping of Regular Entity Types:**
    - Create a relation (table) for each regular entity type.
    - Include all simple attributes. For composite attributes, include only the component simple attributes.
    - Choose one candidate key as the primary key.

    *ER:* `STUDENT(StuID, Name(First, Last), BirthDate)`  
    *Relation:* `Student(StuID, FirstName, LastName, BirthDate)`

2.  **Mapping of Weak Entity Types:**
    - Create a relation for the weak entity.
    - Include all simple attributes.
    - Include the primary key of the identifying owner as a foreign key.
    - The primary key of the weak entity relation is the combination of the owner's primary key and the weak entity's partial key.

    *ER:* `DEPENDENT` weak entity of `EMPLOYEE`, with partial key `DepName`.  
    *Relation:* `Dependent(EmpID, DepName, Relationship, BirthDate)` with `EmpID` referencing `Employee(EmpID)`. PK: `(EmpID, DepName)`.

3.  **Mapping of Binary 1:1 Relationship Types:**
    - **Option A:** Foreign key in one of the relations. Place the foreign key in the relation with total participation (if one exists) to avoid NULLs.
    - **Option B:** Merge both entities into a single relation (if both have total participation).
    - **Option C:** Create a separate relation for the relationship, including both primary keys as foreign keys (rare for 1:1).

    *ER:* `MANAGER` 1:1 `DEPARTMENT` with `MANAGER` total participation.  
    *Relation (Option A):* Add `DeptID` as foreign key (and unique) in `Manager` table.

4.  **Mapping of Binary 1:N Relationship Types:**
    - Include the primary key of the entity on the '1' side as a foreign key in the relation for the entity on the 'N' side.
    - Include any relationship attributes in the relation on the 'N' side.

    *ER:* `DEPARTMENT` 1:N `PROFESSOR` with relationship attribute `StartDate`.  
    *Relation:* `Professor(ProfID, Name, DeptID, StartDate)` where `DeptID` references `Department(DeptID)`.

5.  **Mapping of Binary M:N Relationship Types:**
    - Create a **new relation** for the relationship.
    - Include the primary keys of both participating entities as foreign keys. Their combination forms the primary key of the new relation.
    - Include any relationship attributes.

    *ER:* `STUDENT` M:N `COURSE` with attribute `Grade`.  
    *Relation:* `Enrolls(StuID, CrsCode, Grade)` with PK `(StuID, CrsCode)` and FKs referencing `Student` and `Course`.

6.  **Mapping of Multivalued Attributes:**
    - Create a new relation for the multivalued attribute.
    - Include the primary key of the owning entity as a foreign key.
    - The attribute itself becomes a column. The primary key is the combination of the foreign key and the multivalued attribute (if each value is distinct per entity).

    *ER:* `STUDENT` with multivalued `PhoneNumber`.  
    *Relation:* `StudentPhone(StuID, PhoneNumber)` with PK `(StuID, PhoneNumber)`.

7.  **Mapping of Specialization/Generalization:**
    - **Option 1 (Multiple Relations - one for superclass and each subclass):**
        - Create a relation for the superclass with all attributes.
        - Create a relation for each subclass, including only the specific attributes and the superclass primary key (which is also a foreign key referencing the superclass).
        - Suitable for partial, overlapping specializations.
    - **Option 2 (Multiple Relations - one for each subclass):**
        - Create a relation for each subclass, including all inherited and specific attributes.
        - Suitable for total, disjoint specializations (avoids joins but duplicates superclass attributes).
    - **Option 3 (Single Relation with type flag):**
        - Create a single relation with all attributes from superclass and subclasses.
        - Add a type attribute (discriminator) to indicate the subclass.
        - Many NULLs for attributes not applicable to all subclasses. Suitable for simple, few-subclass cases.

    *EER:* `PERSON` superclass with `Student` and `Professor` subclasses (disjoint, total).  
    *Option 1:* `Person(PID, Name, DoB)`, `Student(PID, GPA, Major)`, `Professor(PID, Salary, Office)`.  
    *Option 2:* `Student(PID, Name, DoB, GPA, Major)`, `Professor(PID, Name, DoB, Salary, Office)`.  
    *Option 3:* `Person(PID, Name, DoB, Type, GPA, Major, Salary, Office)` where `Type` is 'S' or 'P'.

8.  **Mapping of n-ary Relationships (n>2):**
    - Create a new relation for the relationship.
    - Include the primary keys of all participating entities as foreign keys. Their combination typically forms the primary key.
    - Include any relationship attributes.

---

### **Chapter Summary**
This chapter introduced Entity-Relationship (ER) modeling as the primary conceptual design tool for databases. We covered the fundamental building blocks—entities, attributes (simple, composite, multivalued, derived), and relationships—and their graphical notation. Cardinality and participation constraints were explained to define business rules precisely. The concept of weak entities addressed existence-dependent objects. We then extended the basic ER model with Enhanced ER features: specialization/generalization for inheritance hierarchies and aggregation for treating relationships as entities. Finally, a systematic set of mapping rules was provided to transform an ER/EER diagram into a relational schema, bridging the gap between conceptual design and logical implementation. Mastery of ER modeling is essential for creating databases that accurately and efficiently represent complex real-world domains.

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  Why is the ER model considered a "semantic" data model? What does this mean compared to the relational model?
2.  Explain the difference between a composite attribute and a multivalued attribute. Provide an original example of each not from the text.
3.  When mapping a 1:1 relationship to relations, why is it generally better to place the foreign key in the relation representing the entity with total participation?
4.  What is the identifying owner of a weak entity? Why must the identifying relationship have a cardinality constraint of 1:N from owner to weak entity?
5.  Compare the three options for mapping specialization/generalization. For a scenario with 10 subclasses and many specific attributes per subclass, which option would likely be least efficient and why?

#### **Exercises**

**Exercise 1: Basic ER Diagram**
A library system needs to track books, members, and loans. Each book has an ISBN (unique), title, and a list of authors. A book can have multiple copies (each copy has a unique CopyID). Members have a MemberID, name, and address. A member can borrow multiple copies, but each copy can be borrowed by at most one member at a time. A loan records the borrow date and due date.
1.  Identify entity types and their attributes (specify types: simple, composite, multivalued, key).
2.  Identify relationship types and their cardinalities.
3.  Draw the ER diagram.

**Exercise 2: Constraints and Weak Entities**
A company records projects. Each project has a unique ProjectID and a budget. Employees (EmpID, Name) are assigned to projects. An assignment has a start date and role. Additionally, each project has multiple milestones (MilestoneID, Description, DueDate). A milestone belongs to exactly one project.
1.  Is `Milestone` a weak entity? If so, identify its owner and partial key.
2.  What is the cardinality of the relationship between `Project` and `Milestone`?
3.  What is the cardinality of the relationship between `Employee` and `Project` considering an employee can work on multiple projects and a project has many employees? Does the `Assignment` have attributes that belong to the relationship?
4.  Draw the ER diagram including `Milestone` as a weak entity.

**Exercise 3: Enhanced ER**
A university wants to model people. All people have a PID, name, and birthdate. People can be students, staff, or both (e.g., a teaching assistant). Students have a GPA. Staff have a salary. Some staff are professors, who have a rank (Assistant, Associate, Full). Professors may also be department chairs.
1.  Design an EER diagram with appropriate specializations/generalizations. Specify disjointness and completeness constraints.
2.  Can a person be a student and a professor? How does your diagram enforce this?

**Exercise 4: Mapping to Relational Schema**
Map the following ER diagram to a set of relations. Specify primary keys, foreign keys, and any notable constraints.
- Entity: `PATIENT (PatientID, Name, PhoneNumber(multivalued))`
- Entity: `DOCTOR (DoctorID, Name, Specialty)`
- Relationship: `APPOINTMENT` between `PATIENT` and `DOCTOR` (M:N), with attribute `Date` and `Time`. Assume a patient can have multiple appointments with the same doctor on different dates/times.
1.  Write the SQL `CREATE TABLE` statements for the mapped schema.
2.  How would the mapping change if the `APPOINTMENT` relationship had an additional attribute `DiagnosisNotes`?

---


# **Chapter 6: Relational Algebra and Calculus**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Write queries in relational algebra using fundamental and derived operators.
2. Differentiate between tuple relational calculus and domain relational calculus.
3. Express the same query in relational algebra, tuple calculus, and domain calculus.
4. Understand the theoretical equivalence of relational algebra and safe relational calculus.
5. Apply relational algebra to analyze query execution strategies.

---

### **Theoretical Explanations with Examples**

#### **1. Introduction to Formal Query Languages**
Relational algebra and calculus are **formal, theoretical query languages** that provide the foundation for SQL and database query processing. Unlike SQL, they are procedural (algebra) or declarative (calculus) in a mathematical sense, with precise syntax and semantics.

- **Relational Algebra:** A **procedural** language. A query is a sequence of operations (an expression) that specifies *how* to retrieve the result from the database.
- **Relational Calculus:** A **declarative** language. A query specifies *what* the result should be, based on conditions on the desired tuples, without specifying the procedure.
- **Codd's Theorem:** Relational algebra and safe relational calculus are **equivalent in expressive power**. Any query expressible in one can be expressed in the other. This proved that relational databases could be queried declaratively.

#### **2. Relational Algebra: Core Operators**
Relational algebra consists of operators that take one or more relations as input and produce a new relation as output (**closure property**). We use the following schema for examples:
- `Student(sid, sname, major, gpa)`
- `Course(cid, cname, credits, dept)`
- `Enrolls(sid, cid, grade)`

**A. Fundamental Set Operations** (Require *union compatibility*: same number of attributes with compatible domains.)

1.  **Union (∪):** `R ∪ S` returns all tuples in R or S (duplicates eliminated).
    ```sql
    -- Students majoring in 'CS' or with GPA > 3.8
    σ_major='CS'(Student) ∪ σ_gpa>3.8(Student)
    ```

2.  **Set Difference (−):** `R − S` returns tuples in R but not in S.
    ```sql
    -- Students majoring in 'CS' but with GPA <= 3.5
    σ_major='CS'(Student) − σ_gpa>3.5(Student)
    ```

3.  **Intersection (∩):** `R ∩ S` returns tuples in both R and S. *(Derived: R ∩ S = R − (R − S))*
    ```sql
    -- Students majoring in 'CS' and with GPA > 3.5
    σ_major='CS'(Student) ∩ σ_gpa>3.5(Student)
    ```

**B. Selection and Projection**

4.  **Selection (σ):** `σ_predicate(R)` selects tuples from R that satisfy the predicate.
    - Predicate can use: `=, ≠, >, <, ≥, ≤`, and logical connectives `∧ (AND), ∨ (OR), ¬ (NOT)`.
    ```sql
    -- All CS students
    σ_major='CS'(Student)
    -- CS students with GPA > 3.5
    σ_major='CS' ∧ gpa>3.5(Student)
    ```

5.  **Projection (Π):** `Π_attribute_list(R)` selects specified columns and eliminates duplicate tuples.
    ```sql
    -- Names and majors of all students
    Π_sname, major(Student)
    -- Distinct majors offered
    Π_major(Student)
    ```

**C. Cartesian Product and Join**

6.  **Cartesian Product (×):** `R × S` pairs every tuple in R with every tuple in S. If R has n tuples and S has m, result has n×m tuples.
    ```sql
    -- Combine every student with every course (rarely useful alone)
    Student × Course
    ```

7.  **Join (⨝):** Most important operation. Combines related tuples from two relations.
    - **Theta Join (⨝_θ):** `R ⨝_θ S = σ_θ(R × S)`. Join with a general condition θ.
        ```sql
        -- Students enrolled in courses, with grade > 'B'
        Student ⨝_(Student.sid = Enrolls.sid ∧ Enrolls.grade > 'B') Enrolls
        ```
    - **Equijoin:** A theta join where condition θ is equality on attributes. One equality column is usually redundant.
    - **Natural Join (⨝):** An equijoin on all *common attribute names*, with duplicate columns removed.
        ```sql
        -- If Student and Enrolls both have 'sid', natural join matches on it.
        Student ⨝ Enrolls
        -- Equivalent to: Π_all_attributes(σ_Student.sid=Enrolls.sid(Student × Enrolls))
        -- but removing the duplicate 'sid' column.
        ```

**D. Rename (ρ):** `ρ_new_name(R)` or `ρ_new_name(attr1,attr2,...)(R)` renames a relation and/or its attributes. Essential for self-joins and intermediate results.

**Example of Rename for Self-Join:** Find pairs of students with the same major.
```sql
ρ(S1, sid1, sname1, major1, gpa1)(Student) ⨝_(major1 = major2 ∧ sid1 ≠ sid2) ρ(S2, sid2, sname2, major2, gpa2)(Student)
```

#### **3. Derived Operations**
These are shorthand for sequences of fundamental operations but are used so frequently they are considered part of the algebra.

1.  **Division (÷):** Useful for queries involving "for all" conditions.
    - `R ÷ S` returns tuples from R that are associated with *every* tuple in S.
    - Let R have schema (A, B) and S have schema (B). Then `R ÷ S` has schema (A) and includes a tuple `a` if for *every* tuple `b` in S, the tuple `(a, b)` is in R.
    ```sql
    -- Find students enrolled in ALL courses offered by the CS department.
    -- Let Temp = Π_sid, cid(Enrolls) [sid, cid pairs]
    -- Let CS_Courses = Π_cid(σ_dept='CS'(Course)) [all CS course ids]
    -- Result = Temp ÷ CS_Courses
    ```

    **Division expressed with fundamental ops:**
    `R ÷ S = Π_A(R) − Π_A( (Π_A(R) × S) − R )`
    Where A are the attributes of R not in S.

2.  **Left Outer Join (⟕):** Returns all tuples from the left relation, and matched tuples from the right. Unmatched right attributes are NULL.
    ```sql
    -- List all students and their enrollments (if any)
    Student ⟕ Enrolls
    ```
    *Can be expressed using union, join, and null-extension operations.*

3.  **Right Outer Join (⟖) and Full Outer Join (⟗):** Similar definitions.

#### **4. Tuple Relational Calculus (TRC)**
A declarative language where a query is: `{ t | P(t) }`, meaning "the set of all tuples t such that predicate P(t) is true." t is a **tuple variable** ranging over a particular relation schema.

- **Atomic Formulas:**
  1.  `t ∈ R`, where R is a relation name.
  2.  `t[A] θ s[B]`, where t, s are tuple variables, A and B are attributes, θ is a comparison operator.
  3.  `t[A] θ constant`.

- **Formulas:** Built from atomic formulas using:
  - Logical connectives: `∧ (AND), ∨ (OR), ¬ (NOT)`
  - Quantifiers: `∃ (there exists), ∀ (for all)`
  - Parentheses for grouping.

**Examples:**
1.  Find names of CS students with GPA > 3.5.
    ```
    { t.sname | t ∈ Student ∧ t.major = 'CS' ∧ t.gpa > 3.5 }
    ```
    *Note: The result is a set of single attribute values (names), not full Student tuples.*

2.  Find students who have enrolled in course 'CS101'.
    ```
    { t | t ∈ Student ∧ ∃ e ∈ Enrolls ( e.sid = t.sid ∧ e.cid = 'CS101' ) }
    ```

3.  Find students who have enrolled in *some* course offered by the 'CS' department.
    ```
    { t | t ∈ Student ∧ ∃ e ∈ Enrolls ∃ c ∈ Course
          ( e.sid = t.sid ∧ e.cid = c.cid ∧ c.dept = 'CS' ) }
    ```

4.  **Division-like query using ∀:** Find students enrolled in *all* CS courses.
    ```
    { t | t ∈ Student ∧ ∀ c ∈ Course
          ( c.dept = 'CS' → ∃ e ∈ Enrolls ( e.sid = t.sid ∧ e.cid = c.cid ) ) }
    ```
    "For all courses c, if c is a CS course, then there exists an enrollment e linking student t to course c."

**The Issue of Safety:** A TRC expression like `{ t | ¬ (t ∈ Student) }` would yield an infinite set (all tuples not in Student, of the same schema). **Safe expressions** guarantee a finite result. Practically, all variables must be **range-restricted** (appear in a positive `∈ R` formula). Database systems only implement safe subsets.

#### **5. Domain Relational Calculus (DRC)**
Similar to TRC, but variables range over **domain values** (attributes) rather than tuples. A query: `{ <x1, x2, ..., xn> | P(x1, x2, ..., xn) }`, where xi are domain variables.

- **Atomic Formulas:**
  1.  `<x1, x2, ..., xn> ∈ R`, where R is a relation of arity n.
  2.  `x θ y`, or `x θ constant`.

**Examples:**
1.  Names of CS students with GPA > 3.5.
    ```
    { <sn> | ∃ id, mj, g ( <id, sn, mj, g> ∈ Student ∧ mj = 'CS' ∧ g > 3.5 ) }
    ```

2.  Students who have enrolled in 'CS101'.
    ```
    { <id, sn, mj, g> | <id, sn, mj, g> ∈ Student ∧
                        ∃ gr ( <id, 'CS101', gr> ∈ Enrolls ) }
    ```

3.  **More complex:** Students who have enrolled in some CS course.
    ```
    { <id, sn, mj, g> | <id, sn, mj, g> ∈ Student ∧
                        ∃ cid, gr, cn, cr, dept ( <id, cid, gr> ∈ Enrolls ∧
                                                  <cid, cn, cr, dept> ∈ Course ∧
                                                  dept = 'CS' ) }
    ```

**Relationship to TRC and QBE:** DRC is closer to the visual **Query-By-Example (QBE)** language. It is also equivalent in power to relational algebra and TRC.

#### **6. Equivalence of Algebra and Calculus**
Codd's Theorem established that:
- For every **safe** TRC/DRC expression, there is an equivalent relational algebra expression.
- For every relational algebra expression, there is an equivalent safe TRC/DRC expression.

This proved the **relational completeness** of relational algebra. SQL is relationally complete because it can express all queries definable in relational algebra (and more, with aggregation, recursion, etc.).

**Proof Sketch (Intuition):**
- Selection (σ) ↔ `∧` in the predicate.
- Projection (Π) ↔ Existential quantification (`∃`) to "ignore" some columns.
- Join (⨝) ↔ `∧` connecting variables from different relations.
- Union (∪) ↔ `∨`.
- Negation/Set Difference (−) ↔ `¬`.
- The universal quantifier `∀` can be expressed using `¬ ∃ ¬`.

---

### **Chapter Summary**
This chapter delved into the formal mathematical foundations of query languages. Relational algebra, with its procedural operators (selection, projection, join, union, etc.), provides a clear, operational method for constructing queries. Relational calculus (tuple and domain variants) offers a declarative alternative, specifying results through logical formulas with quantifiers. The critical theoretical result—their equivalence under safety conditions—assures us that the declarative power of SQL (and calculus) is matched by the operational capabilities of algebra, which directly informs query evaluation strategies in DBMSs. Understanding these formal languages enhances one's ability to reason about query correctness, expressiveness, and optimization.

---

### **Review Questions and Exercises**

#### **Review Questions**
1.  What does the "closure property" of relational algebra mean, and why is it important?
2.  Explain the difference between a theta join and a natural join. When would you use each?
3.  In tuple relational calculus, what does it mean for a variable to be "range-restricted"? Why is this important?
4.  How would you express the relational algebra operation `R ∩ S` using only selection, projection, union, and difference?
5.  Describe a query that is easier to express in relational calculus (using `∀`) than in basic relational algebra. How can algebra express it using division?

#### **Exercises**

**Use the University Schema:**
- `Student(sid, sname, major, gpa)`
- `Course(cid, cname, credits, dept)`
- `Enrolls(sid, cid, grade)`

**Exercise 1: Relational Algebra**
Write relational algebra expressions for the following queries. Use the symbols σ, Π, ×, ⨝, ∪, −, ρ. You may use natural join (⨝) where convenient.
1.  Find the names of students majoring in 'MATH'.
2.  Find the IDs and names of students who enrolled in course 'CS305'.
3.  Find the course IDs of courses that have *no* enrollments. (Hint: Use set difference).
4.  Find pairs of student IDs (s1, s2) such that s1 and s2 are enrolled in the *same* course. Exclude pairs where s1 = s2.
5.  **Challenge:** Find the student IDs who are enrolled in *every* course offered by the 'CS' department. (Hint: Use division or its equivalent expression).

**Exercise 2: Tuple Relational Calculus**
Express the following in safe TRC.
1.  All attributes of students with a GPA less than 2.0.
2.  The names of students who are enrolled in some course in the 'PHYS' department.
3.  The course IDs and titles of courses that have at least one enrollment with a grade of 'A'.
4.  **Challenge:** The student IDs who are *not* enrolled in any course offered by the 'ENG' department.

**Exercise 3: Domain Relational Calculus**
Express the following in safe DRC.
1.  The majors of students (distinct).
2.  The student IDs and grades for all enrollments in course 'MATH101'.
3.  The student names and course names for all enrollments where the grade is 'B' or better (assume grade order: 'A', 'B', 'C', etc.).

**Exercise 4: Equivalence**
1.  Take your TRC expression from Exercise 2.2 and try to manually construct an equivalent relational algebra expression. Describe the steps.
2.  Express the relational algebra operation **Division (R ÷ S)** using only fundamental operations (σ, Π, ×, −, ∪). Use the generic definition where R(A,B) and S(B).
3.  Write the following SQL query in relational algebra, TRC, and DRC:
    ```sql
    SELECT s.sname
    FROM Student s
    WHERE s.sid NOT IN (
        SELECT e.sid
        FROM Enrolls e
        WHERE e.cid = 'CS101'
    );
    ```

---

# **Chapter 7: Normalization and Database Design Theory**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Define functional dependencies and apply Armstrong's axioms.
2. Identify normalization anomalies in database schemas.
3. Normalize relations to First (1NF), Second (2NF), Third (3NF), and Boyce-Codd (BCNF) Normal Forms.
4. Perform lossless join and dependency-preserving decompositions.
5. Recognize higher normal forms (4NF, 5NF) and their applicability.

---

### **Theoretical Explanations with Examples**

#### **1. The Need for Normalization**
Normalization is a systematic process of organizing database attributes and relations to minimize **data redundancy** and avoid **update anomalies**. An unnormalized design can lead to:

- **Insertion Anomaly:** Inability to add data without other, unrelated data.
- **Deletion Anomaly:** Unintended loss of data when deleting unrelated information.
- **Update Anomaly:** Data inconsistency resulting from redundant updates.

*Example:* Consider a combined `Student_Course` table:
```
StuID | Name  | Dept  | CrsCode | CTitle   | Grade
------|-------|-------|---------|----------|------
101   | Alice | CS    | CS101   | Databases| A
101   | Alice | CS    | CS102   | OS       | B
102   | Bob   | MATH  | CS101   | Databases| A
```
- **Insertion:** Cannot add a new course until a student enrolls.
- **Deletion:** Deleting Bob's enrollment removes the MATH department's only CS101 enrollment.
- **Update:** Changing Alice's department requires updating multiple rows.

#### **2. Functional Dependencies (FDs)**
The foundational concept for normalization. An FD `X → Y` states that for any two tuples, if they agree on attributes `X`, they must agree on `Y`. `X` determines `Y`.

*Example:* In `Student(StuID, Name, Dept, GPA)`:
- `StuID → Name, Dept, GPA` (StuID determines all attributes)
- `Dept → ???` (Department doesn't determine GPA, but might determine building)

**Inference Rules (Armstrong's Axioms):**
1. **Reflexivity:** If Y ⊆ X, then `X → Y` (trivial dependency).
2. **Augmentation:** If `X → Y`, then `XZ → YZ` for any Z.
3. **Transitivity:** If `X → Y` and `Y → Z`, then `X → Z`.

**Additional Useful Rules:**
- **Union:** If `X → Y` and `X → Z`, then `X → YZ`.
- **Decomposition:** If `X → YZ`, then `X → Y` and `X → Z`.
- **Pseudotransitivity:** If `X → Y` and `WY → Z`, then `WX → Z`.

**Closure of Attributes (`X⁺`):** The set of all attributes functionally determined by `X`.
*Algorithm:* Start with `X⁺ = X`. Repeatedly add attributes determined by any subset of `X⁺` until no change.

*Example:* Given FDs: `A → B, B → C, C → D`. `A⁺ = {A,B,C,D}`.

#### **3. First Normal Form (1NF)**
A relation is in 1NF if:
- All attribute values are **atomic** (indivisible).
- No repeating groups or composite values in a single cell.

*Example of violation:* A `Student` table with a `PhoneNumbers` column containing "555-1234, 555-5678". To normalize, either:
1. Store only one phone number per column (inadequate).
2. Create a separate `StudentPhone` table (proper solution).

#### **4. Second Normal Form (2NF)**
A relation is in 2NF if:
- It is in 1NF.
- Every non-prime attribute is **fully functionally dependent** on every candidate key (no partial dependency).

**Partial Dependency:** A non-prime attribute depends on only part of a composite key.

*Example:* Consider `Enrollment(StuID, CrsCode, Grade, Dept)` with:
- Composite key: `(StuID, CrsCode)`
- FD: `StuID → Dept` (partial dependency: Dept depends only on StuID, not the full key).

**Decomposition to 2NF:**
1. `Enrolls(StuID, CrsCode, Grade)` (FD: `StuID, CrsCode → Grade`)
2. `StudentDept(StuID, Dept)` (FD: `StuID → Dept`)

#### **5. Third Normal Form (3NF)**
A relation is in 3NF if:
- It is in 2NF.
- No **transitive dependency** exists: No non-prime attribute depends on another non-prime attribute.

*Formally:* For every non-trivial FD `X → A`, either:
- `X` is a superkey, or
- `A` is a prime attribute (part of some candidate key).

*Example:* `Student(StuID, Dept, Building)` with:
- `StuID → Dept`
- `Dept → Building` (transitive: Building depends on Dept, which depends on StuID)

**Decomposition to 3NF:**
1. `StudentDept(StuID, Dept)`
2. `DeptBuilding(Dept, Building)`

#### **6. Boyce-Codd Normal Form (BCNF)**
Stricter than 3NF. A relation is in BCNF if:
- For every non-trivial FD `X → Y`, `X` is a **superkey**.

*Example:* Consider `Teaching(Professor, Course, Semester)` with:
- A professor can teach multiple courses.
- Each course is taught by only one professor.
- A professor teaches each course in exactly one semester.

FDs: `{Professor, Course} → Semester`, `Course → Professor`

This is in 3NF (all attributes are prime) but not BCNF because `Course → Professor` has a left side that's not a superkey.

**Decomposition to BCNF:**
1. `CourseProf(Course, Professor)` (FD: `Course → Professor`)
2. `ProfCourseSemester(Professor, Course, Semester)` (FD: `{Professor, Course} → Semester`)

**Note:** BCNF decomposition may not preserve all dependencies. 3NF decomposition can preserve dependencies but may allow some redundancy.

#### **7. Decomposition Properties**
When decomposing a relation R into R₁ and R₂:

1. **Lossless Join:** Natural join of R₁ and R₂ must reconstruct R exactly.
   - *Test:* If `R₁ ∩ R₂ → R₁` or `R₁ ∩ R₂ → R₂` (common attributes form a superkey for at least one component).

2. **Dependency Preservation:** All FDs in original relation should be logically implied by FDs in decomposed relations.
   - *Test:* Compute closure of FDs in each decomposition; check if original FDs can be derived.

*Example:* Decompose `R(A,B,C)` with FD `A → B` into:
- `R₁(A,B)` with `A → B`
- `R₂(A,C)` with no FDs
This is lossless (`R₁ ∩ R₂ = {A} → {A,B} = R₁`) and dependency-preserving.

#### **8. Multi-Valued Dependencies (MVDs) and Fourth Normal Form (4NF)**
**Multi-Valued Dependency (MVD):** `X ↠ Y` means for each X value, there's a set of associated Y values independent of other attributes (Z = R - X - Y).

*Example:* `Course(CrsCode, Textbook, Instructor)` where:
- A course has multiple textbooks.
- A course has multiple instructors.
- Textbooks and instructors are independent.

Here: `CrsCode ↠ Textbook` and `CrsCode ↠ Instructor`.

**Fourth Normal Form (4NF):** A relation is in 4NF if:
- It is in BCNF.
- For every non-trivial MVD `X ↠ Y`, X is a superkey.

**Decomposition to 4NF:** Similar to BCNF but for MVDs.
1. `CourseTextbook(CrsCode, Textbook)`
2. `CourseInstructor(CrsCode, Instructor)`

#### **9. Join Dependencies and Fifth Normal Form (5NF)**
**Join Dependency (JD):** A relation satisfies JD if it can be losslessly decomposed into several relations and reconstructed by their natural join.

**Fifth Normal Form (5NF) / Project-Join Normal Form (PJNF):** A relation is in 5NF if:
- Every join dependency is implied by the candidate keys.

*Example:* The "Supplier-Part-Project" case where a supplier supplies parts to projects, and all three are interrelated. Rarely encountered in practice.

#### **10. Design Guidelines**
- Start with an ER diagram, then map to relations.
- Check FDs from application semantics.
- Normalize to at least 3NF (often BCNF).
- Consider denormalization for performance after normalization.
- Use synthesis algorithm for 3NF decomposition.

---

### **Chapter Summary**
Normalization theory provides a rigorous framework for designing relational databases that minimize redundancy and prevent update anomalies. We progressed through normal forms, each addressing specific types of dependencies: 1NF ensures atomicity; 2NF eliminates partial dependencies; 3NF removes transitive dependencies; BCNF strengthens the criteria; 4NF handles multi-valued dependencies; and 5NF addresses complex join dependencies. The chapter emphasized the trade-offs between lossless join and dependency preservation during decomposition. Mastering these concepts enables database designers to create robust, maintainable schemas that faithfully represent application semantics while ensuring data integrity.

---

### **Review Questions and Exercises**

#### **Review Questions**
1. Explain why 2NF and 3NF are defined in terms of non-prime attributes, while BCNF is defined for all attributes.
2. What is the difference between a partial dependency and a transitive dependency? Give an example of each.
3. Why might a BCNF decomposition fail to be dependency-preserving? Provide a concrete example.
4. How does a multi-valued dependency differ from a functional dependency?
5. Under what conditions is a decomposition guaranteed to be lossless?

#### **Exercises**

**Exercise 1: Functional Dependencies**
Given relation `R(A,B,C,D,E)` with FDs:
- `AB → C`
- `C → D`
- `D → E`
- `E → A`

1. Find all candidate keys for R.
2. Compute the closure of `{A,B}`.
3. Is R in 2NF? 3NF? BCNF? Justify your answer.

**Exercise 2: Normalization**
Consider `Order(OrderID, CustomerID, CustomerName, ProductID, ProductName, Quantity, Price)` with:
- Each order has one customer.
- Each product has one price.
- A customer can have multiple orders.
- An order can contain multiple products.

1. Identify the functional dependencies.
2. What normal form is this relation in? Identify any anomalies.
3. Decompose into 3NF, ensuring lossless join and dependency preservation.

**Exercise 3: BCNF Decomposition**
Given `R(A,B,C,D)` with FDs: `A → B`, `B → C`, `C → D`, `D → A`.
1. Find all candidate keys.
2. Verify that R is in 3NF but not BCNF.
3. Decompose R into BCNF. Is the decomposition dependency-preserving?

**Exercise 4: Multi-Valued Dependencies**
A car dealership database has `CarSales(Salesperson, Customer, CarModel)`. A salesperson can sell multiple models to multiple customers, and a customer can buy multiple models from multiple salespeople. There are no restrictions.
1. Identify all multi-valued dependencies.
2. Is this relation in 4NF? If not, decompose into 4NF.



---
# **Chapter 8: Transaction Management and Concurrency Control**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Define the ACID properties of transactions.
2. Analyze schedules for serializability using precedence graphs.
3. Implement concurrency control using locking protocols.
4. Detect and resolve deadlocks in database systems.
5. Apply recovery techniques using logging and checkpoints.

---

### **Theoretical Explanations with Examples**

#### **1. Transaction Concept**
A **transaction** is a logical unit of work that transforms the database from one consistent state to another. It is a sequence of read and write operations, ending with commit (make changes permanent) or rollback (undo changes).

*Example:* A bank transfer transaction:
```
BEGIN TRANSACTION;
    Read(Account_A);     -- Check balance
    IF balance >= 100 THEN
        balance_A = balance_A - 100;
        Write(Account_A, balance_A);
        Read(Account_B);
        balance_B = balance_B + 100;
        Write(Account_B, balance_B);
        COMMIT;
    ELSE
        ROLLBACK;
    END IF;
```

#### **2. ACID Properties**
- **Atomicity:** Either all operations of the transaction are executed, or none are. Implemented via **transaction recovery**.
- **Consistency:** A transaction preserves database consistency (integrity constraints). Ensured by **application logic** and database constraints.
- **Isolation:** Concurrent transactions appear to execute serially. Implemented via **concurrency control**.
- **Durability:** Committed changes persist despite failures. Implemented via **recovery management**.

#### **3. Transaction States**
- **Active:** Initial state; executing.
- **Partially Committed:** After final operation, before commit.
- **Committed:** After successful commit.
- **Failed:** Cannot proceed (aborted).
- **Terminated:** Left the system.

#### **4. Schedule Serializability**
A **schedule** is a sequence of operations from multiple transactions. A **serial schedule** executes transactions one after another. A schedule is **serializable** if it is equivalent to some serial schedule.

**Conflict Serializability:** Two operations **conflict** if:
1. They belong to different transactions.
2. They access the same data item.
3. At least one is a write.

*Operations:* `rᵢ(X)` (read by Tᵢ), `wᵢ(X)` (write by Tᵢ).

**Conflict Equivalent:** Schedules S₁ and S₂ are conflict equivalent if:
- They have the same set of transactions.
- Every pair of conflicting operations is ordered the same.

**Testing:** Construct a **precedence graph**:
- Nodes: Transactions
- Edge Tᵢ → Tⱼ if:
  1. Tᵢ executes `rᵢ(X)` before Tⱼ executes `wⱼ(X)`, OR
  2. Tᵢ executes `wᵢ(X)` before Tⱼ executes `rⱼ(X)`, OR
  3. Tᵢ executes `wᵢ(X)` before Tⱼ executes `wⱼ(X)`.

*If graph is acyclic, schedule is conflict serializable.*

*Example:*
```
T1: r1(A); w1(A); r1(B); w1(B);
T2: r2(A); w2(A); r2(B); w2(B);
```
Schedule S: `r1(A); r2(A); w1(A); w2(A); r1(B); w1(B); r2(B); w2(B)`
- Edge T1→T2: `w1(A)` before `r2(A)`? No (actually `r2(A)` before `w1(A)`).
- Edge T2→T1: `w2(A)` before `r1(B)`? No direct conflict with A.
- Better: `w1(A)` before `w2(A)` creates T1→T2. `r1(B)` before `w2(B)` creates T1→T2. Graph: T1→T2 (acyclic).

**View Serializability:** More general but NP-complete to test.

#### **5. Concurrency Control: Lock-Based Protocols**
**Lock types:**
- **Shared (S) lock:** For reading (multiple transactions can hold).
- **Exclusive (X) lock:** For writing (only one transaction can hold).

**Compatibility matrix:**
```
        S      X
   S   Yes    No
   X   No     No
```

**Two-Phase Locking (2PL):**
- **Growing phase:** Acquire locks, cannot release.
- **Shrinking phase:** Release locks, cannot acquire.

*Strict 2PL:* Hold X locks until commit/abort. Prevents cascading rollbacks.

*Example with 2PL:*
```
T1: lock-X(A); r(A); w(A); lock-X(B); r(B); w(B); unlock(A); unlock(B);
T2: lock-S(A); r(A); unlock(A); lock-X(B); r(B); w(B); unlock(B);
```
If T2 tries to lock-X(B) while T1 holds lock-X(B), T2 waits.

**Deadlock:** T1 holds lock on A, needs B; T2 holds lock on B, needs A.

#### **6. Deadlock Handling**
**Deadlock Prevention:**
- **Wait-Die:** Older transaction waits; younger dies.
- **Wound-Wait:** Older transaction wounds (aborts) younger.

**Deadlock Detection:**
- **Wait-for graph:** Nodes = transactions; edge Tᵢ → Tⱼ if Tᵢ waits for lock held by Tⱼ.
- Periodically check for cycles.

**Deadlock Recovery:**
1. **Victim selection:** Choose transaction to abort (minimum cost).
2. **Rollback:** Abort transaction, release locks.
3. **Starvation prevention:** Ensure same transaction not always victim.

#### **7. Timestamp-Based Protocols**
Assign unique timestamp to each transaction. Ensure serializability in timestamp order.

**Rules:**
- **Read:** If TS(Tᵢ) < write-timestamp(X), reject (read too late) and abort Tᵢ.
- **Write:** If TS(Tᵢ) < read-timestamp(X) or write-timestamp(X), reject and abort.

**Thomas' Write Rule:** For write, if TS(Tᵢ) < write-timestamp(X), ignore write (obsolete).

#### **8. Recovery Techniques**
**Failure types:**
- **Transaction failure:** Logical error, system error.
- **System crash:** Power failure, OS crash.
- **Disk failure:** Head crash.

**Log-Based Recovery:** Maintain **log records** (stable storage) for recovery.
- **Write-Ahead Logging (WAL):** 1. Log record written before data page updated. 2. All log records written before commit.

**Log record fields:** Transaction ID, data item, old value (for undo), new value (for redo).

**Deferred Update:** Updates written to log first; database updated only after commit.
**Immediate Update:** Database updated immediately; log used for undo/redo.

**Checkpoints:**
1. Write all modified buffers to disk.
2. Write checkpoint record to log (list of active transactions).
3. Write log to disk.

**Recovery Algorithm:**
1. **Redo phase:** From last checkpoint, redo all committed transactions.
2. **Undo phase:** Undo all uncommitted transactions.

*Example:*
```
Log:
<T1, start>
<T1, X, 100, 200>  -- old=100, new=200
<T2, start>
<T1, commit>
<T2, Y, 50, 150>
<checkpoint {T2}>
<T2, Z, 10, 20>
Crash!
```
Recovery: T1 committed before checkpoint (redo not needed if checkpoint wrote to disk). T2 active at checkpoint (undo T2: restore Y=50, Z=10).

---

### **Chapter Summary**
Transaction management ensures reliable processing of concurrent operations in databases. The ACID properties define the correctness criteria, with isolation achieved through concurrency control protocols like Two-Phase Locking. Serializability theory provides the formal foundation for correct concurrent execution. Deadlocks are an inevitable challenge in locking, requiring detection and resolution strategies. Recovery mechanisms, particularly log-based recovery with checkpoints, guarantee atomicity and durability despite system failures. Together, these components form the core of a transactional database system, enabling it to handle complex workloads while maintaining data integrity.

---

### **Review Questions and Exercises**

#### **Review Questions**
1. Why is conflict serializability based on conflicting operations rather than all operations?
2. Explain why Strict 2PL prevents cascading rollbacks.
3. Compare the advantages and disadvantages of deadlock prevention vs. detection.
4. How does a checkpoint improve recovery performance?
5. What is the phantom problem, and how does it relate to isolation levels?

#### **Exercises**

**Exercise 1: Serializability**
Given transactions:
```
T1: r1(A); w1(A); r1(B); w1(B);
T2: r2(A); w2(A); r2(B); w2(B);
```
Schedule S: `r1(A); r2(A); w2(A); r2(B); w2(B); w1(A); r1(B); w1(B);`
1. Construct the precedence graph. Is S conflict serializable?
2. If not, find an equivalent serial schedule by swapping non-conflicting operations.

**Exercise 2: Two-Phase Locking**
For the above transactions, show a schedule allowed by 2PL that is not conflict serializable, or explain why impossible.

**Exercise 3: Deadlock Detection**
Given:
- T1 holds lock on X, waits for Y.
- T2 holds lock on Z, waits for X.
- T3 holds lock on Y, waits for Z.
1. Draw the wait-for graph.
2. Identify deadlock. Choose a victim (justify).
3. Show the state after recovery.

**Exercise 4: Recovery**
Consider the following log:
```
<T0, start>
<T0, A, 100, 200>
<T0, commit>
<T1, start>
<T1, B, 50, 150>
<T2, start>
<T2, C, 10, 20>
<T1, commit>
<checkpoint {T2}>
<T2, D, 30, 40>
Crash!
```
1. Which transactions are redone, and which are undone?
2. Show the undo/redo lists.
3. What are the final values of A, B, C, D after recovery?

---


# **Chapter 9: Indexing, Hashing, and Query Optimization**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Design and evaluate various indexing structures.
2. Implement static and dynamic hashing schemes.
3. Describe the phases of query processing.
4. Apply cost-based optimization techniques.
5. Analyze and optimize relational algebra expressions.

---

### **Theoretical Explanations with Examples**

#### **1. Basic Concepts**
**Indexing:** A data structure that speeds up retrieval of records given a search key. Trade-off: Faster search vs. overhead for updates.

**Search Key:** Attribute(s) used to look up records.
**Primary Index:** On ordering key field (usually primary key).
**Secondary Index:** On non-ordering field.

**Dense vs. Sparse:**
- **Dense index:** Entry for every search key value.
- **Sparse index:** Entry only for some values (blocks).

#### **2. B-Trees and B+ Trees**
**B-Tree:** Balanced tree where each node contains keys and pointers.
- Node between ⌈n/2⌉ and n children (except root).
- All leaves at same depth.

**B+ Tree:** Variant where:
- Internal nodes store keys only (for routing).
- Leaves store keys and record pointers.
- Leaves linked for range queries.

*Example:* B+ tree of order 3 (max 2 keys per node):
```
         [40]
        /    \
[10,20]       [50,60]
Leaf: [10→rec][20→rec] → [40→rec] → [50→rec][60→rec] (linked)
```

**Operations:**
- **Search:** O(log n).
- **Insert:** Find leaf, insert; split if overflow (propagate upward).
- **Delete:** Remove from leaf; merge if underflow.

#### **3. Hashing**
**Hash function h(K):** Maps search key K to bucket address.

**Static Hashing:** Fixed number of buckets.
- **Bucket overflow:** Chains (linked list) or open addressing.

**Dynamic Hashing:**
- **Extendible hashing:** Directory doubles when bucket overflows.
  *Example:* Hash function produces binary; use i bits initially. Directory entries point to buckets. Split only overflowing bucket.
- **Linear hashing:** Adds one bucket at a time; uses overflow chains.

#### **4. Query Processing Steps**
1. **Parsing:** Check syntax, build parse tree.
2. **Translation:** Convert to relational algebra expression.
3. **Optimization:** Generate execution plan.
4. **Execution:** Evaluate plan.

**Measures of Cost:**
- Number of disk accesses (I/O).
- CPU time.
- Network traffic (distributed).

#### **5. Query Optimization**
**Types:**
- **Heuristic optimization:** Apply rules (push selection, project early).
- **Cost-based optimization:** Estimate cost of alternatives.

**Transformation Rules:**
- **Cascade of σ:** σ_θ1∧θ2(E) = σ_θ1(σ_θ2(E))
- **Commutativity of σ:** σ_θ1(σ_θ2(E)) = σ_θ2(σ_θ1(E))
- **Push σ:** σ_θ(E₁ ⨝ E₂) = (σ_θ(E₁)) ⨝ E₂, if θ involves only E₁'s attributes.
- **Push Π:** Π_L(E₁ ⨝ E₂) = (Π_L1(E₁)) ⨝ (Π_L2(E₂)), where L1, L2 are attributes needed for join or in L.

**Cost Estimation:**
- **Selection size:** `s = n * (1/V)` for equality on key; `s = n * (range/total)` for range.
- **Join size:** For R ⨝ S:
  - If no common attributes: n_R * n_S.
  - If foreign key: size = n_R (if R references S).
  - General: `n_R * n_S / max(V(a,R), V(a,S))` where a is join attribute.

**Join Algorithms:**
1. **Nested-loop:** For each tuple in R, scan S. Cost: n_R + n_R * n_S.
2. **Block nested-loop:** Process in blocks.
3. **Indexed nested-loop:** Use index on S.
4. **Merge-join:** Sort both on join attribute; merge.
5. **Hash-join:** Hash both; probe.

**Query Evaluation Plans:** Tree of operations with algorithm choices.

---

### **Chapter Summary**
This chapter covered the physical design and efficiency aspects of database systems. Indexing structures like B+ trees provide efficient access paths for both point and range queries, while hashing schemes excel at exact matches. Query processing transforms high-level queries into execution plans, with optimization playing a crucial role in performance. Cost-based optimization uses statistical information to estimate and compare alternative plans. Understanding these mechanisms is essential for designing databases that meet performance requirements and writing queries that leverage available optimizations.

---

### **Review Questions and Exercises**

#### **Review Questions**
1. Why are B+ trees preferred over B-trees for database indexing?
2. Compare extendible and linear hashing in terms of complexity and performance.
3. Explain the "push selection" heuristic and why it improves performance.
4. When would a merge-join be preferred over a hash-join?
5. What statistics does a DBMS maintain for cost estimation?

#### **Exercises**

**Exercise 1: B+ Tree Operations**
Given a B+ tree of order 2 (max 2 keys per node, min 1 for root, 1 for others):
Initial: Insert 5, 10, 15, 20, 25.
1. Draw the tree.
2. Insert 30, 35. Show splits.
3. Delete 15. Show merge/redistribution.

**Exercise 2: Hashing**
Consider extendible hashing with hash function h(K) = K mod 8, but using last i bits.
Initially i=1, buckets hold 2 records.
Insert 1, 4, 7, 2, 3, 5.
1. Show directory and buckets after each insertion.
2. What is the global depth?

**Exercise 3: Query Optimization**
Given schema: Student(sid, name, dept), Enroll(sid, cid, grade), Course(cid, title, dept).
Query: "Names of CS students who got 'A' in a CS course."
SQL: `SELECT S.name FROM Student S, Enroll E, Course C WHERE S.sid=E.sid AND E.cid=C.cid AND S.dept='CS' AND C.dept='CS' AND E.grade='A';`
1. Write a relational algebra expression.
2. Apply heuristics to optimize.
3. Suggest indexes to speed up.

**Exercise 4: Cost Estimation**
Given:
- Student: 10,000 tuples, 200 bytes each, 10 tuples/block.
- Enroll: 50,000 tuples, 100 bytes each, 20 tuples/block.
- Course: 200 tuples, 50 bytes each, 40 tuples/block.
- V(dept, Student)=50, V(dept, Course)=20.
Assume buffer can hold 100 blocks.
For the query above, estimate costs of different join orders.


---
# **Chapter 10: Advanced Topics: NoSQL, Big Data, and Security**

### **Learning Objectives**
Upon completing this chapter, you will be able to:
1. Compare NoSQL database types and their use cases.
2. Explain the CAP theorem and BASE properties.
3. Describe big data processing frameworks.
4. Implement database security measures.
5. Identify emerging trends in database technology.

---

### **Theoretical Explanations with Examples**

#### **1. NoSQL Databases**
Motivation: Scalability, flexibility for unstructured data, agile development.

**Types:**
1. **Document Stores:** JSON/XML documents. *Example:* MongoDB.
   ```json
   {
     "_id": 1,
     "name": "Alice",
     "courses": ["CS101", "CS102"]
   }
   ```

2. **Key-Value Stores:** Simple key-value pairs. *Example:* Redis.
   ```
   SET user:101 "Alice"
   GET user:101
   ```

3. **Column-Family Stores:** Tables with column families. *Example:* Cassandra.
   ```sql
   CREATE TABLE users (
       user_id int PRIMARY KEY,
       name text,
       emails map<text, timestamp>
   );
   ```

4. **Graph Databases:** Nodes and edges. *Example:* Neo4j.
   ```cypher
   MATCH (p:Person)-[:FRIEND]->(f)
   WHERE p.name = 'Alice'
   RETURN f.name
   ```

#### **2. CAP Theorem and BASE**
**CAP Theorem (Brewer):** Distributed systems can guarantee at most two of:
- **Consistency:** All nodes see same data.
- **Availability:** Every request receives response.
- **Partition tolerance:** System operates despite network partitions.

**BASE Properties:**
- **Basically Available:** System seems to work most of the time.
- **Soft state:** State may change over time.
- **Eventual consistency:** Given time, all replicas become consistent.

#### **3. Big Data Technologies**
**Hadoop:** Open-source framework for distributed storage (HDFS) and processing (MapReduce).

**MapReduce Example:** Word count.
```python
# Map: (doc_id, text) → list(word, 1)
# Reduce: (word, [1,1,...]) → (word, count)
```

**Spark:** In-memory processing, faster than Hadoop.
- **RDDs (Resilient Distributed Datasets).**

**Data Lakes:** Store raw data in native format.

#### **4. Database Security**
**Threats:**
- Unauthorized access
- SQL injection
- Data corruption

**Controls:**
1. **Authentication:** Verify identity (passwords, tokens).
2. **Authorization:** Access control via **privileges** (SELECT, INSERT).
   - **Discretionary Access Control (DAC):** Owners grant access.
   - **Mandatory Access Control (MAC):** System-wide policies (security levels).
   - **Role-Based Access Control (RBAC):** Assign privileges to roles.
3. **Encryption:**
   - **Transparent Data Encryption (TDE):** Encrypt storage.
   - **Column-level encryption:** For sensitive fields.
4. **Auditing:** Log access for detection.

**SQL Injection Prevention:**
```sql
-- Vulnerable:
"SELECT * FROM users WHERE name='" + userInput + "';"
-- If userInput = "admin' OR '1'='1", returns all users.

-- Prevention: Use parameterized queries:
"SELECT * FROM users WHERE name = ?", [userInput]
```

#### **5. Emerging Trends**
- **Cloud Databases:** DBaaS (Database as a Service).
- **Blockchain Databases:** Immutable, decentralized ledgers.
- **Time-Series Databases:** Optimized for temporal data.
- **Multimodel Databases:** Support multiple data models.
- **Machine Learning Integration:** Automated tuning, anomaly detection.

---

### **Chapter Summary**
The database landscape has evolved beyond traditional relational systems to address scalability, flexibility, and variety of modern data. NoSQL databases offer alternative data models optimized for specific use cases, often trading strict consistency for availability and partition tolerance as per the CAP theorem. Big data technologies like Hadoop and Spark enable processing of massive datasets across clusters. Security remains paramount, with multiple layers of protection required. Emerging trends continue to shape the field, ensuring database technology adapts to new challenges and opportunities.

---

### **Review Questions and Exercises**

#### **Review Questions**
1. When would you choose a document database over a relational database?
2. Explain the trade-offs in the CAP theorem for a distributed database.
3. How does MapReduce achieve fault tolerance?
4. Compare DAC and RBAC authorization models.
5. What are the advantages of cloud databases?

#### **Exercises**

**Exercise 1: NoSQL Design**
Design a document schema for a blog with posts, comments, and tags. Show a sample document.

**Exercise 2: CAP Theorem**
For each scenario, which two CAP properties would you prioritize?
1. Online banking system.
2. Social media feed.
3. IoT sensor data collection.

**Exercise 3: SQL Injection**
Given vulnerable code:
```python
query = "UPDATE accounts SET balance = balance + " + amount + " WHERE account_id = " + account_id
```
1. Construct an input that maliciously increases any account balance.
2. Rewrite using parameterized queries.

**Exercise 4: Security Plan**
For a hospital database with patient records, doctors, and appointments:
1. Suggest an authentication method.
2. Design RBAC roles (e.g., Doctor, Nurse, Admin).
3. List privileges for each role.

---

# **Appendices**

## **Appendix A: Mathematical Foundations**

**A.1 Set Theory Notation**
*   Set: `{a, b, c}`
*   Element: `a ∈ S`
*   Cartesian Product: `A × B = {(a,b) | a ∈ A, b ∈ B}`
*   Powerset: `P(S)`

**A.2 Logic and Quantifiers**
*   Propositional Logic: `∧ (AND), ∨ (OR), ¬ (NOT), → (IMPLIES)`
*   Predicate Logic: `∀ (for all), ∃ (there exists)`
*   Used in: Relational Calculus, Integrity Constraint definition.

**A.3 Functions and Dependencies**
*   Function: `f: X → Y`
*   Functional Dependency: A constraint `X → Y` implies that for any two tuples, if they agree on `X`, they must agree on `Y`.

## **Appendix B: Relational Algebra Operator Reference**

| **Operation**       | **Symbol** | **Description**                                                                 | **Example**                                          |
| ------------------- | ---------- | ------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Selection           | σ          | Selects tuples satisfying predicate `p`.                                        | `σ_(Salary > 50000)(Employee)`                       |
| Projection          | Π          | Selects specified attributes, removes duplicates.                               | `Π_(Name, Dept)(Employee)`                           |
| Union               | ∪          | Tuples in R **or** S (or both). Must be union-compatible.                       | `CS_Students ∪ Math_Students`                        |
| Set Difference      | −          | Tuples in R **but not** in S. Union-compatible.                                 | `All_Students − Grad_Students`                       |
| Cartesian Product   | ×          | Combines every tuple of R with every tuple of S.                                | `Employee × Department`                              |
| (Theta) Join        | ⨝_θ        | `σ_θ(R × S)`. Combines related tuples based on condition `θ`.                   | `Employee ⨝_(Employee.DeptID = Department.ID) Department` |
| Natural Join        | ⨝          | Equijoin on all common attribute names, duplicates removed.                     | `Employee ⨝ Department` (if `DeptID` is common)      |
| Rename              | ρ          | Renames a relation or its attributes.                                           | `ρ_(Emp ← Employee)`                                 |

## **Appendix C: Common SQL Syntax Quick Reference**

**DDL**
```sql
CREATE TABLE TableName (
    Col1 DataType PRIMARY KEY,
    Col2 DataType NOT NULL,
    Col3 DataType DEFAULT value,
    FOREIGN KEY (Col2) REFERENCES OtherTable(PKCol)
);
ALTER TABLE TableName ADD COLUMN Col4 DataType;
DROP TABLE TableName;
```

**DML**
```sql
SELECT [DISTINCT] A1, A2, agg(A3)
FROM T1 JOIN T2 ON condition
WHERE predicate
GROUP BY A1, A2
HAVING group_condition
ORDER BY A1 DESC;

INSERT INTO TableName VALUES (v1, v2, v3);
UPDATE TableName SET Col = expression WHERE condition;
DELETE FROM TableName WHERE condition;
```

## **Appendix D: Normal Forms at a Glance**

| **Normal Form** | **Condition (Informal)**                                                                 | **Purpose**                                           |
|-----------------|------------------------------------------------------------------------------------------|-------------------------------------------------------|
| **1NF**         | All attribute values are atomic (no repeating groups or composite values in a single cell).            | Define the basic relational structure.                |
| **2NF**         | In 1NF, and every non-key attribute is **fully functionally dependent** on the **entire** primary key. | Remove partial dependencies (for composite PKs).      |
| **3NF**         | In 2NF, and no non-key attribute is **transitively dependent** on the primary key.                     | Remove transitive dependencies.                       |
| **BCNF**         | For every non-trivial FD `X → Y` in the relation, `X` must be a **super key**.                        | A stronger version of 3NF.                            |
| **4NF**         | In BCNF, and no non-trivial **multi-valued dependencies** (MVDs).                                      | Eliminate MVDs.                                       |

## **Appendix E: Sample Database Schemas (Used in Examples)**

**University Database:**
*   `Student(StuID, Name, Dept, GPA)`
*   `Course(CrsCode, Title, Credits, Dept)`
*   `Enrolls(StuID, CrsCode, Grade)`
*   `Teacher(TID, Name, Dept)`
*   `Teaches(TID, CrsCode, Semester)`

**Company Database:**
*   `Employee(EID, Name, Salary, DeptID)`
*   `Department(DID, DName, ManagerID)`
*   `WorksOn(EID, PID, Hours)`
*   `Project(PID, PName, Budget)`

---
**Index** *(at the end of the book)*

*   ACID properties, 108
*   Attribute, 32
*   B+ Tree, 145
*   Boyce-Codd Normal Form (BCNF), 95
*   Candidate Key, 35
*   Concurrency Control, 112
*   Data Independence, 18
*   Data Model, 22
*   Domain, 32
*   Entity-Relationship (ER) Model, 68
*   Foreign Key, 36
*   Functional Dependency, 88
*   Hierarchical Model, 24
*   Index, 140
*   Integrity Constraints, 38
*   Join, 43
*   Locking, 115
*   Normalization, 85
*   NoSQL, 165
*   Primary Key, 36
*   Query Optimization, 152
*   Relation, 31
*   Relational Algebra, 76
*   Relational Calculus, 80
*   Relational Model, 30
*   SQL, 50
*   Three-Schema Architecture, 16
*   Transaction, 107
*   Tuple, 32
*   ... (and other significant terms)