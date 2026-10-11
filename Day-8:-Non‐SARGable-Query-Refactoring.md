# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 2: Day 8: Non-SARGable Query Refactoring

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Phase 1 (Days 1-7), strong understanding of indexing and logical reads.
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

---

## 📋 Module & Learning Objectives

**Module Objective:** Train DBAs to identify, quantify, and programmatically refactor non-SARGable T-SQL predicates using AI, transforming crippling Index Scans into highly efficient Index Seeks.

By the end of this module, you will be able to:
1. **Articulate** the principles of SARGability (Search Argument Able) and explain exactly why wrapping an indexed column in a scalar function forces the SQL engine to scan.
2. **Construct** measurable baseline metrics using `SET STATISTICS IO ON` to quantify the physical cost of bad query predicates.
3. **Enforce** SARGable rewriting techniques by utilizing GitHub Copilot Chat to automatically refactor legacy reporting queries.
4. **Diagnose** hidden non-SARGable patterns, such as implicit data type conversions and leading wildcard `LIKE` operators.
5. **Validate** the success of AI-refactored code by proving a reduction in logical page reads and confirming the presence of an Index Seek operator.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Azure Data Studio (v1.48+) or Visual Studio Code (v1.85+) |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **SQL Server Engine** | SQL Server 2016+ or Azure SQL Database |
| **Network** | Outbound HTTPS to `api.github.com` |
| **OS** | Windows, macOS, or Linux |

> 🇪🇺 **European Compliance Callout (GDPR):** When pasting legacy queries into Copilot Chat for refactoring, ensure you scrub any literal string values that might contain PII (e.g., replace `WHERE Email = 'john.doe@company.de'` with `WHERE Email = 'test@domain.com'`). Performance tuning does not require real payload data.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Refactoring queries often changes the execution plan, which can drastically alter CPU and Memory utilization on shared multi-tenant clusters. Ensure all AI-generated query refactors are load-tested in a staging environment mirroring production data volumes before deploying to SOC2-audited systems.

---

## 📖 Section 1: Theory – The SARGability Crisis

Welcome to Phase 2, everyone. Week 1 was all about building schemas and indexes correctly. But what happens when developers write queries that completely ignore the beautiful indexes we just built? 

This is the concept of **SARGability** (Search-ARGument-ABLE). 

Imagine I hand you a printed telephone book and ask you to find "Smith, John". You use the alphabetical index, jump to 'S', then 'Sm', and you find it in seconds. That is an **Index Seek**. 
Now, imagine I ask you to find everyone whose last name *ends* with "mith". The alphabetical index is useless. You have to read every single page of the phone book from start to finish. That is an **Index Scan**.

In SQL Server, if you wrap an indexed column in a function, the optimizer goes blind. 

```text
┌─────────────────────────────────────────────────────────────┐
│ THE SARGABILITY PENALTY                                     │
│                                                             │
│ Index on: OrderDate (DATETIME)                              │
│                                                             │
│ BAD (Scan):  WHERE YEAR(OrderDate) = 2026                   │
│              Optimizer thinks: "I have to evaluate the      │
│              YEAR() function on every row before I know     │
│              if it matches. I must read the whole table."   │
│                                                             │
│ GOOD (Seek): WHERE OrderDate >= '2026-01-01'                │
│                AND OrderDate <  '2027-01-01'                │
│              Optimizer thinks: "I know exactly where these  │
│              values start and stop in the B-Tree."          │
└─────────────────────────────────────────────────────────────┘
```

> 🎙 **Instructor Field Note:** Years ago, an ORM update pushed a query to a massive 2-billion-row financial ledger table. The query had a `WHERE ISNULL(IsCleared, 0) = 0` predicate. `IsCleared` was perfectly indexed, but the `ISNULL` function wrapped the column, destroying SARGability. The query went from running in 4 milliseconds to 45 minutes, taking the storage array to 100% latency. The fix took 10 seconds to write (`WHERE IsCleared = 0 OR IsCleared IS NULL`), but it took a Sev 1 outage to find it. Today, we use AI to preemptively rewrite these.

---

## 🎯 Section 2: Copilot Focus – Prompting for Performance

AI models are exceptionally good at pattern recognition, which makes them perfect for translating non-SARGable predicates into range queries.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **Query Selection** | Highlight code -> Chat -> `#selection` | Feeding a specific badly-written `WHERE` clause to the AI without pasting the whole 500-line proc. |
| **Explicit Directive** | `"Rewrite this to be SARGable"` | Using DBA-specific terminology triggers the LLM's advanced SQL tuning pathways. |
| **Index Hinting** | `"Assume an index exists on [Col]"` | Giving the AI context so it prioritizes rewriting predicates affecting that specific column. |

### Enterprise DBA Workspace Organization
```text
Performance-Tuning-Workspace/
├── Data_Setup/
│   └── 01_Create_Large_Table.sql  <-- Our 100k row test bed
└── Queries/
    ├── 01_Bad_Query.sql           <-- The developer's original code
    └── 02_AI_Refactored.sql       <-- Copilot's SARGable rewrite
```

---

## 🔬 Section 3: LAB 8 – Hands-on Laboratory

Let's prove the math. We are going to generate a table with 100,000 rows, write a terrible query, measure the I/O penalty, and have Copilot fix it for us.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Quantify the cost of a non-SARGable query and use Copilot to generate a mathematically equivalent SARGable rewrite. |
| **Target Instance** | Local Developer Edition or Azure SQL (tempdb or sandbox) |
| **Duration** | 90 Minutes |
| **Deliverables** | Before/After `STATISTICS IO` metrics proving a reduction in Logical Reads. |

### Step 1: Create the Test Environment
In your IDE, open a new SQL file connected to a test database and execute this script to build our 100,000-row table and index:

```sql
-- Create the table
CREATE TABLE dbo.Orders (
    OrderID INT IDENTITY(1,1) PRIMARY KEY CLUSTERED,
    OrderDate DATETIME NOT NULL,
    Amount DECIMAL(10,2) NOT NULL,
    CustomerID INT NOT NULL
);
GO

-- Insert 100,000 rows of mock data spanning a few years
WITH CTE AS (
    SELECT TOP 100000 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS n
    FROM sys.all_objects a CROSS JOIN sys.all_objects b CROSS JOIN sys.all_objects c
)
INSERT INTO dbo.Orders (OrderDate, Amount, CustomerID)
SELECT 
    DATEADD(DAY, - (n % 2000), '2027-01-01'), -- Dates going back a few years
    (n % 500) * 1.5,
    n % 1000
FROM CTE;
GO

-- Create our non-clustered index
CREATE NONCLUSTERED INDEX IX_Orders_OrderDate ON dbo.Orders(OrderDate) INCLUDE (Amount);
GO
```

### Step 2: Run the Non-SARGable Query
Create a file named `01_Bad_Query.sql` and paste the following. Execute it, and look at the "Messages" tab for the IO stats.

```sql
SET STATISTICS IO ON;

-- The developer wants all orders from the year 2026
SELECT OrderID, OrderDate, Amount 
FROM dbo.Orders 
WHERE YEAR(OrderDate) = 2026;

SET STATISTICS IO OFF;
```

> 🔍 **Pause & Inspect Checkpoint:** 
> Go to the Messages tab. Look for `Table 'Orders'. Scan count... logical reads...`
> *Raise your hand if your logical reads are over 250.* 
> Because we used `YEAR()`, SQL Server had to read all 100,000 rows to find the matches. This is an Index Scan.

### Step 3: AI Refactoring
Highlight the `SELECT` statement. Open Copilot Chat (`Ctrl+Alt+I`) and type this exact prompt:

> *"Acting as a Senior Database Performance Tuner, review the T-SQL query in my #selection. The predicate uses a function on an indexed column, making it non-SARGable. Rewrite this query to be completely SARGable so SQL Server can perform an Index Seek on the OrderDate column. Output only the rewritten query."*

### Step 4: Execute the AI Rewrite
Copilot should return a query utilizing a `>=` and `<` range. Paste it into your query window, wrap it in `SET STATISTICS IO ON`, and execute it:

```sql
SET STATISTICS IO ON;

-- AI Generated Rewrite (Should look similar to this)
SELECT OrderID, OrderDate, Amount 
FROM dbo.Orders 
WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01';

SET STATISTICS IO OFF;
```

> 🔍 **Pause & Inspect Checkpoint:** 
> Go to the Messages tab again. Check the `logical reads`. 
> You should see a massive drop—likely from 250+ reads down to just a handful (proportional to the actual rows returned). You just transformed a Scan into a Seek!

> ⚡ **Lab Micro-Challenge:** Functions aren't the only SARGability killers. Write a query using `WHERE CustomerID = '15'` (assuming `CustomerID` is an `INT`). The string `'15'` causes an **Implicit Conversion**. Pass this to Copilot Chat and ask it: *"Explain why this predicate causes an implicit conversion scan and rewrite it."*

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

SARGability is strict. Here is where the AI—or your developers—might still get it wrong.

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **`LIKE '%term'`** | A leading wildcard (`%`) makes it impossible to traverse the B-Tree alphabetically. | Prompt AI: *"Can we refactor this leading wildcard using Full-Text Search (CONTAINS) or reverse-string indexing?"* |
| **`ISNULL(Col, 0) = 0`** | Wrapping a column in `ISNULL` or `COALESCE` nullifies the index. | Prompt AI: *"Rewrite this ISNULL predicate to use explicit OR logic (Col = 0 OR Col IS NULL)."* |
| **Implicit Data Type Conversions** | Comparing an `NVARCHAR` parameter to a `VARCHAR` column forces an index scan. | Prompt AI: *"Ensure all string parameters match the underlying table data type exactly. Add 'N' prefixes if the column is NVARCHAR."* |
| **Arithmetic on the Column** | `WHERE Amount * 2 > 100` is non-SARGable. | Prompt AI: *"Move the math to the right side of the operator."* (Result: `WHERE Amount > 100 / 2`) |

---

## ✅ Section 5: Day 8 Verification Checklist

Confirm you have mastered SARGability refactoring:

- [ ] I successfully created the 100k row test table and index.
- [ ] I captured baseline `logical reads` using `SET STATISTICS IO ON` for the non-SARGable query.
- [ ] I successfully prompted Copilot to rewrite the `YEAR()` function into a date range predicate.
- [ ] I executed the refactored query and verified a significant drop in logical reads.
- [ ] I understand how functions, math, and implicit conversions on the left side of an operator destroy index seeks.

---

## 🔮 What's Next: Day 9 Preview

Today we looked at text-based I/O statistics. Tomorrow, things get visual.

In **Day 9: AI and the Execution Plan**, we are going to extract raw, complex XML execution plans from SQL Server, feed the actual XML into Copilot, and have the AI identify hidden warnings, sort spills to TempDB, and Bookmark Lookups. 

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*