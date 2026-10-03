# Less Firefighting, More Coffee

<img width="572" height="1024" alt="image" src="https://github.com/user-attachments/assets/3176a941-fbd6-4bd3-8e6f-f6bfc59da739" />


**By Ahsan Kabir**
Principal Consultant IT at Country Formation Inc

*October 2026*

---

# Copyright & Disclaimer

**Less Firefighting, More Coffee: How a Devin-Like Agent Makes a DBA's Life (Way) Less Stressful**
Copyright © 2026 by Ahsan Kabir. All rights reserved.

No part of this publication may be reproduced, distributed, or transmitted in any form or by any means, including photocopying, recording, or other electronic or mechanical methods, without the prior written permission of the publisher, except in the case of brief quotations embodied in critical reviews and certain other noncommercial uses permitted by copyright law.

### Disclaimer

The information provided in this book is for educational and informational purposes only. While the author has made every effort to ensure the accuracy of the information, the author and publisher assume no responsibility for errors, inaccuracies, omissions, or any inconsistencies herein. Any slights of people, organizations, or AI models are unintentional.

Database administration involves significant risk. Always test scripts, automation, and AI-generated code in a non-production environment before applying them to production systems. The author is not responsible for any data loss, system downtime, or security breaches resulting from the use of the techniques described in this book.

---

# Table of Contents

- [Introduction: The Agentic DBA](#introduction-the-agentic-dba)
  - [The Evolution: From Clippy to a Full Ecosystem](#the-evolution-from-clippy-to-a-full-ecosystem)
  - [Three Ways an Agent Makes Your Life Less Stressful](#three-ways-a-devin-like-agent-makes-your-life-way-less-stressful)
  - [The New Architecture: We Need Rules, Not Magic](#the-new-architecture-we-need-rules-not-magic)
- [Day 1: 🚀 Kickstart Your AI Superpowers](#day-1--kickstart-your-ai-superpowers--securely-connect-devin-to-sql-server-via-mcp)
- [Day 2: ✍️ From Messy to Masterpiece](#day-2--from-messy-to-masterpiece--ai-powered-t-sql-generation--legacy-code-refactoring)
- [Day 3: 🔥 Crush Performance Bottlenecks](#day-3--crush-performance-bottlenecks--real-time-diagnostics--query-tuning-with-devin)
- [Day 4: ⚙️ Automate Everything](#day-4--automate-everything--powershell-scripts-fleet-health-checks--maintenance-with-devin)
- [Day 5: 🛡️ Always On Mastery](#day-5--always-on-mastery--availability-groups-failover-runbooks--dr-automation)
- [Day 6: 🔒 Lock Down Security](#day-6--lock-down-security--permission-audits-least-privilege-fixes--compliance-scripting)
- [Day 7: 🚀 Scale Like a Pro](#day-7--scale-like-a-pro--schema-migrations-parallel-agents--reusable-dba-playbooks)
- [Conclusion & Pro Tips](#conclusion--pro-tips)

---


# Day 1: 🚀 Kickstart Your AI Superpowers — Securely Connecting Devin AI to SQL Server via MCP & Building Your DBA Knowledge Base

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/c15f7692-8046-479d-b12c-d89b5ad96fb9" />

---

## 1.1 Executive Overview & Core Objectives

The integration of modern artificial intelligence into database administration marks a fundamental shift from simple autocomplete utilities to fully autonomous software engineering agents. Rather than acting as a simple text generator, Devin operates as an autonomous digital teammate capable of executing multi-step workflows, exploring schema metadata, running diagnostic queries, and maintaining institutional knowledge within a sandboxed environment.

In this introductory chapter, you will establish the security foundation and connectivity protocol required to integrate Devin AI into your SQL Server infrastructure. By establishing a strictly controlled, least-privilege connection through the Model Context Protocol (MCP), you ensure that the AI agent gains deep visibility into your database ecosystem without exposing production systems to unauthorized edits or unvetted modifications.

### Chapter Learning Objectives:
* **Understand the Model Context Protocol (MCP)** as a standardized, secure tool bridge between Devin AI and SQL Server.
* **Implement the Least-Privilege Security Model** using scoped database logins (`devin_ro`) to enforce read-only visibility.
* **Establish Institutional Memory** by creating structured Database Knowledge notes (`!sqlserver-core`) and operational macros (`!sqlserver-dba`).
* **Execute a Hands-On Schema Discovery Session** to inventory databases, schemas, and table sizes, persisting the verified workflow as a reusable team Playbook.

---

## 1.2 Architecture & Core Concepts (Theory & Plan)

```
+-------------------+       Model Context Protocol (MCP)       +-----------------------+
|                   | <======================================> |                       |
|     Devin AI      |     (Official SQL Server MCP / CData)    |   SQL Server Instance  |
|  (Sandboxed AI)   |                                          |  (Login: devin_ro)    |
|                   |  Credentials Secured in Vault   |                       |
+-------------------+                                          +-----------------------+
          |
          +---> Reads Knowledge Notes (!sqlserver-core)
          +---> Executes Read-Only Schema Discovery
          +---> Persists Output to Playbook: "SQL Server Discovery"
```

### 1. The Model Context Protocol (MCP)
Devin treats SQL Server as a first-class data source using standardized Model Context Protocol (MCP) servers. Whether utilizing the official SQL Server MCP server or CData Connect AI for remote connectivity, MCP provides a uniform API layer. This interface enables Devin to programmatically list database catalogs, inspect schemas, discover object relationships, and execute T-SQL queries.

### 2. The Least-Privilege Security Framework
Autonomous agents must operate within explicit security boundaries. The authentication architecture mandates using a dedicated SQL Server login—typically designated as `devin_ro`—granted strictly read-only capabilities. Credentials are encrypted and stored within Devin's secure store; once initial setup is complete, Devin interacts with the database via the MCP abstraction layer without directly exposing raw passwords in session contexts.

### 3. Institutional Memory via Knowledge Notes & Macros
Every enterprise database environment maintains specific naming conventions, Availability Group (AG) topologies, maintenance windows, and forbidden actions. To prevent hallucinations or policy violations, Devin utilizes Database Knowledge notes and operational macros (such as `!sqlserver-dba` and `!sqlserver-core`). These documents serve as persistent rules of engagement that Devin reads prior to executing tasks.

### The 4-Stage Onboarding Execution Plan:
1. **Provision Authentication:** Create a dedicated, least-privilege SQL Server login (`devin_ro`).
2. **Enable MCP Integration:** Configure the SQL Server MCP connector within Devin's MCP Marketplace settings.
3. **Seed Institutional Knowledge:** Write core rules, forbidden operations, and cluster definitions into `!sqlserver-core`.
4. **Validate & Persist:** Execute a read-only discovery prompt, cross-verify results against SQL Server Management Studio (SSMS), and save the workflow as a team Playbook.

---

## 1.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to complete the Day 1 onboarding process in your test or staging environment.

### Step 1: Provisioning Least-Privilege Credentials in SQL Server
Execute the following T-SQL script in SQL Server Management Studio (SSMS) to create the dedicated read-only login and grant necessary DMV metadata visibility:

```sql
-- Create dedicated read-only login for Devin AI
CREATE LOGIN [devin_ro] WITH PASSWORD = N'SecureStrongPassword123!', CHECK_EXPIRATION = OFF;
GO

-- Grant instance-level visibility for system diagnostics
GRANT VIEW SERVER STATE TO [devin_ro];
GO

-- Map login to target database with read-only rights
USE [YourDatabaseName];
GO
CREATE USER [devin_ro] FOR LOGIN [devin_ro];
GO
ALTER ROLE [db_datareader] ADD MEMBER [devin_ro];
GO
```

> **Security Note:** Granting `VIEW SERVER STATE` allows Devin to inspect Dynamic Management Views (DMVs), wait statistics, and server health without allowing data modification or schema alterations.

---

### Step 2: Enabling the SQL Server MCP Integration in Devin
1. Open your Devin workspace and navigate to **Settings** -> **MCP Marketplace**.
2. Search for and enable **SQL Server** (or **CData Connect AI**).
3. Enter your connection string and `devin_ro` credentials into the secure configuration panel.
4. Click **Test Tools** to confirm that Devin successfully binds to the MCP server endpoints.

---

### Step 3: Seeding Core Institutional Knowledge (`!sqlserver-core`)
In Devin, create a new Knowledge Note named `!sqlserver-core` to establish strict house rules and environmental awareness:

```markdown
# !sqlserver-core: Institutional Database Rules

## Instance & Cluster Topology
- Primary Production Instance: SQLPROD-AG01.corp.internal
- Secondary Replica Instance: SQLPROD-AG02.corp.internal
- Availability Group Name: AG_CoreData

## Corporate Naming & Coding Standards
- Stored Procedures: usp_<Module>_<Action>
- Indexes: IX_<TableName>_<ColumnNames>
- Tables: Singular nouns in PascalCase (e.g., Customer, OrderHeader)

## Strict Operational Boundaries
- FORBIDDEN OPERATIONS: Never issue DROP, TRUNCATE, or ALTER commands directly on production instances.
- READ-ONLY MODE: All exploratory sessions must execute under read-only transactions.
- PRODUCTION WRITES: Any schema modification or data change script must be generated as a staging-verified deployment script for human review.
```

---

### Step 4: Executing the First Automated Discovery Session
Start a new **Data Analyst** session within Devin and issue the following prompt:

> **Prompt:** *"List all databases, schemas, and top 10 largest tables by size on the connected SQL Server. Output as a markdown table."*

Devin will connect via the MCP bridge, query system catalog views (`sys.databases`, `sys.schemas`, `sys.tables`, and `sys.dm_db_partition_stats`), calculate table sizes in megabytes, and output a structured summary.

#### Sample Expected Output:

| Database Name | Schema | Table Name | Total Rows | Data Size (MB) | Index Size (MB) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SalesDB` | `dbo` | `Orders` | 14,250,000 | 2,450.50 | 820.10 |
| `SalesDB` | `dbo` | `OrderLines` | 58,100,000 | 4,120.00 | 1,150.30 |
| `InventoryDB`| `inv` | `StockLedger` | 8,900,000 | 1,810.25 | 410.00 |

---

### Step 5: Verification & Playbook Persistence
1. Open SSMS and execute equivalent disk usage queries to verify that Devin's reported table sizes and row counts match 100%.
2. In Devin, navigate to the completed session and select **Save as Playbook**.
3. Title the Playbook: **"SQL Server Discovery"**.

---

## 1.4 Chapter Summary & Key Takeaways

* **Security First:** By implementing a scoped `devin_ro` user with `db_datareader` and `VIEW SERVER STATE` permissions, you establish an auditable read-only boundary.
* **Standardized Protocol:** MCP acts as the secure interface that translates natural language goals into precise database queries.
* **Institutional Memory:** Knowledge notes (`!sqlserver-core`) ensure Devin adheres to corporate naming standards, AG topologies, and safety constraints on every execution.
* **Reusable Assets:** Saving successful discovery sessions as Playbooks enables team members to re-run fleet-wide discovery tasks instantly in future projects.

---

# Day 2: ✍️ From Messy to Masterpiece — AI-Powered T-SQL Generation, Review & Legacy Stored Procedure Refactoring with Devin

---
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/4ba33f0b-53c2-4fdc-b01d-d4103fd1e4b5" />


## 2.1 Executive Overview & Core Objectives

One of the most persistent challenges in database administration is managing technical debt in legacy database code. Over years of organizational growth, database environments accumulate monolithic, 2,000-line stored procedures filled with row-by-row cursor loops, implicit type conversions, hardcoded parameters, and missing error-handling routines. These legacy scripts are difficult to maintain, prone to blocking, and frequently degrade database performance.

In this chapter, you will transition from simple code review to automated T-SQL modernization using Devin AI. Rather than manually inspecting thousands of lines of procedural code, you will leverage Devin to reverse-engineer business logic, convert inefficient row-by-row loops into set-based operations, protect queries against parameter sniffing, and implement defensive T-SQL design patterns.

```
+------------------------+      Reverse Engineering       +-----------------------+
|  Legacy T-SQL Code     | -----------------------------> |  Devin AI Workspace   |
|  - Cursors & Loops     |                                |  - Logical Parsing    |
|  - Implicit Joins      | <----------------------------- |  - Business Rules     |
|  - No Error Handling   |       Set-Based Modernization  +-----------------------+
+------------------------+                                            |
                                                                      v
+------------------------+       Plan & Data Check        +-----------------------+
|  SSMS Plan Verification| <----------------------------- | Modernized T-SQL Code |
|  - Logical Reads       |                                | - Set-Based CTEs      |
|  - Index Seek Alignment|                                | - SARGable Predicates |
|  - Playbook Saved      |                                | - TRY/CATCH Logging   |
+------------------------+                                +-----------------------+
```

### Chapter Learning Objectives:
* **Master T-SQL Reverse Engineering:** Use Devin to parse complex, multi-thousand-line legacy procedures and extract clear, plain-English business logic summaries.
* **Eliminate Procedural Bottlenecks:** Convert cursor-based loops (`RBAR` — Row-By-Agonizing-Row) into high-performance, set-based T-SQL operations using Common Table Expressions (CTEs).
* **Enforce Query SARGability & Index Alignment:** Identify non-SARGable functions in `WHERE` and `JOIN` predicates that cause index scans, refactoring them into SARGable queries that utilize index seeks.
* **Mitigate Parameter Sniffing:** Implement parameter sniffing protections using local variable re-assignment or explicit query hints like `OPTION (RECOMPILE)`.
* **Embed Defensive Error Handling:** Wrap T-SQL logic in robust `BEGIN TRY ... BEGIN CATCH` blocks with automated error logging.
* **Validate & Persist:** Verify query execution plans in SQL Server Management Studio (SSMS) and save the refactoring workflow as the **"Legacy Proc Modernization"** Playbook.

---

## 2.2 Architecture & Core Concepts (Theory & Plan)

### 1. Row-By-Row Processing (Cursors) vs. Set-Based Operations
Legacy T-SQL code frequently relies on database cursors or `WHILE` loops to process records one row at a time. In SQL Server, this approach incurs massive overhead due to repeated context switches, row-level locking, and transaction log bloat. Set-based operations treat data as unified mathematical sets, allowing the SQL Server Query Optimizer to parallelize execution and retrieve results in a single, optimized operation.

### 2. SARGability & Predicate Optimization
A query predicate is **SARGable** (Search Argument Able) when the Query Optimizer can use an index seek to locate matching rows. Applying functions (such as `ISNULL()`, `CONVERT()`, `UPPER()`, or `LEFT()`) directly to columns within a `WHERE` or `JOIN` clause invalidates index seeks, forcing SQL Server to scan the entire table or clustered index. Refactoring non-SARGable expressions ensures that index structures are fully leveraged.

### 3. Parameter Sniffing & Execution Plan Stability
Parameter sniffing occurs when SQL Server compiles an execution plan tailored to the specific parameter values passed during initial execution. If those initial parameters represent an atypical data distribution (e.g., matching 1 row instead of 1,000,000 rows), subsequent executions using different parameters will reuse the cached, suboptimal plan. Modernization strategies mitigate this by re-assigning input parameters to local variables or applying targeted query hints such as `OPTION (RECOMPILE)`.

### The 4-Stage Refactoring Execution Plan:
1. **Ingest & Explain:** Supply schema context and legacy procedure definitions to Devin; request a structural breakdown of business logic, dependencies, and performance risks.
2. **Set-Based & SARGable Refactoring:** Direct Devin to rewrite procedural loops into set-based T-SQL using CTEs, remove implicit conversions, and suggest index alignments.
3. **Defensive Guardrails:** Add transactional `TRY...CATCH` blocks, custom error logging, and parameter sniffing protection.
4. **Verification & Playbook Persistence:** Generate a unit-test verification query to confirm data parity between legacy and modernized procedures, compare execution plans in SSMS, and save the session as a team Playbook.

---

## 2.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to refactor a legacy cursor-based procedure in your non-production environment.

### Step 1: Inspecting the Legacy Stored Procedure
Consider the following legacy stored procedure (`usp_CalculateCustomerDiscounts_Legacy`), which uses a cursor to iterate through customer orders, applies scalar functions in the `WHERE` clause, and lacks explicit error handling:

```sql
CREATE PROCEDURE dbo.usp_CalculateCustomerDiscounts_Legacy
    @CustomerID INT,
    @DiscountDate DATETIME
AS
BEGIN
    SET NOCOUNT ON;

    -- Local cursor declaration (RBAR anti-pattern)
    DECLARE @OrderID INT, @TotalAmount MONEY, @CalculatedDiscount MONEY;

    DECLARE OrderCursor CURSOR FOR
    SELECT OrderID, TotalAmount
    FROM dbo.CustomerOrders
    WHERE CustomerID = @CustomerID
      AND ISNULL(OrderStatus, 'Completed') = 'Completed'
      AND CONVERT(VARCHAR(10), OrderDate, 120) = CONVERT(VARCHAR(10), @DiscountDate, 120);

    OPEN OrderCursor;
    FETCH NEXT FROM OrderCursor INTO @OrderID, @TotalAmount;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        IF @TotalAmount > 1000.00
            SET @CalculatedDiscount = @TotalAmount * 0.15;
        ELSE
            SET @CalculatedDiscount = @TotalAmount * 0.05;

        UPDATE dbo.CustomerOrders
        SET DiscountAmount = @CalculatedDiscount,
            ModifiedDate = GETDATE()
        WHERE OrderID = @OrderID;

        FETCH NEXT FROM OrderCursor INTO @OrderID, @TotalAmount;
    END;

    CLOSE OrderCursor;
    DEALLOCATE OrderCursor;
END;
GO
```

---

### Step 2: Issuing the Plain-English Reverse Engineering Prompt
Start a new session in Devin and provide the legacy code with the following prompt:

> **Prompt:** *"Explain this stored procedure in plain English. Identify all tables read and written, input parameters, underlying business logic, and specific performance anti-patterns (e.g., cursors, non-SARGable predicates, parameter sniffing risks)."*

#### Expected Analysis from Devin:
1. **Business Logic Summary:** The procedure evaluates orders for a given customer on a specified date. Orders exceeding $1,000 receive a 15% discount, while all other completed orders receive a 5% discount.
2. **Tables Accessed:** Reads and updates `dbo.CustomerOrders`.
3. **Anti-Patterns Identified:**
   * **Cursor Usage (`OrderCursor`):** Processes updates one row at a time instead of in a single batch.
   * **Non-SARGable Predicates:** `CONVERT(VARCHAR(10), OrderDate, 120)` forces a full table scan by wrapping the `OrderDate` column in a scalar function.
   * **Function on Column:** `ISNULL(OrderStatus, 'Completed')` prevents efficient index seek operations.
   * **Missing Guardrails:** No `TRY...CATCH` error handling or transaction management.

---

### Step 3: Executing the Modernization & Refactoring Prompt
Issue the following refactoring instruction to Devin:

> **Prompt:** *"Rewrite `dbo.usp_CalculateCustomerDiscounts_Legacy` as a modern, set-based stored procedure named `dbo.usp_CalculateCustomerDiscounts_Modern`. Requirements:
> 1. Replace the cursor loop with a single set-based `UPDATE` statement using a Common Table Expression (CTE).
> 2. Make all `WHERE` clause predicates SARGable (avoid functions on columns).
> 3. Mitigate parameter sniffing using local variables or `OPTION (RECOMPILE)`.
> 4. Include a `TRY...CATCH` block with transaction handling and custom error logging.
> 5. Provide index creation recommendations and a unit-test style verification query to confirm data parity."*

---

### Step 4: Reviewing the Modernized T-SQL Code
Devin generates the modernized, production-ready stored procedure:

```sql
CREATE PROCEDURE dbo.usp_CalculateCustomerDiscounts_Modern
    @CustomerID INT,
    @DiscountDate DATETIME
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    -- Parameter Sniffing Protection: Re-assign input parameters to local variables
    DECLARE @LocalCustomerID INT = @CustomerID;
    DECLARE @LocalDiscountDate DATETIME = @DiscountDate;

    -- Calculate SARGable date range boundaries
    DECLARE @StartDate DATETIME = DATEADD(day, DATEDIFF(day, 0, @LocalDiscountDate), 0);
    DECLARE @EndDate DATETIME = DATEADD(day, 1, @StartDate);

    BEGIN TRY
        BEGIN TRANSACTION;

        -- Set-based update using a Common Table Expression (CTE)
        WITH TargetOrders AS (
            SELECT 
                OrderID,
                TotalAmount,
                DiscountAmount,
                -- Set-based conditional evaluation
                CASE 
                    WHEN TotalAmount > 1000.00 THEN TotalAmount * 0.15
                    ELSE TotalAmount * 0.05
                END AS NewDiscountAmount
            FROM dbo.CustomerOrders
            WHERE CustomerID = @LocalCustomerID
              AND (OrderStatus = 'Completed' OR OrderStatus IS NULL)
              AND OrderDate >= @StartDate 
              AND OrderDate < @EndDate
        )
        UPDATE TargetOrders
        SET DiscountAmount = NewDiscountAmount,
            ModifiedDate = GETDATE();

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        -- Log error details
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorSeverity INT = ERROR_SEVERITY();
        DECLARE @ErrorState INT = ERROR_STATE();

        RAISERROR(@ErrorMessage, @ErrorSeverity, @ErrorState);
    END CATCH;
END;
GO
```

---

### Step 5: Index Recommendation & Data Verification Query
Devin supplies the supporting index syntax and a unit-test query to verify that both procedures produce identical data modifications:

```sql
-- Recommended Index for SARGable Seek Operations
CREATE NONCLUSTERED INDEX IX_CustomerOrders_CustomerID_OrderDate
ON dbo.CustomerOrders (CustomerID, OrderDate)
INCLUDE (TotalAmount, OrderStatus, DiscountAmount);
GO

-- Unit Test Parity Verification Query
-- Execute on a test dataset to compare legacy vs modern results
SELECT 
    Legacy.OrderID,
    Legacy.DiscountAmount AS LegacyDiscount,
    Modern.DiscountAmount AS ModernDiscount
FROM dbo.CustomerOrders Legacy
INNER JOIN dbo.CustomerOrders_TestCopy Modern ON Legacy.OrderID = Modern.OrderID
WHERE Legacy.DiscountAmount <> Modern.DiscountAmount;
-- Expected Result: 0 rows returned (confirming 100% logic alignment)
```

---

### Step 6: SSMS Execution Plan Verification & Playbook Persistence
1. Open SSMS and enable **Include Actual Execution Plan** (`Ctrl + M`).
2. Run both stored procedures against a staging dataset containing 1,000,000 records.
3. Observe the metrics in the execution plan and `SET STATISTICS IO ON` output:
   * **Legacy Procedure:** High logical reads, repeated single-row updates, clustered index scans.
   * **Modern Procedure:** Low logical reads, single batch update, clean index seek.
4. In Devin, select **Save as Playbook** and title it: **"Legacy Proc Modernization"**.

---

## 2.4 Chapter Summary & Key Takeaways

* **Eliminating RBAR:** Replacing row-by-row cursors with set-based CTEs drastically reduces transaction log activity, locking contention, and execution time.
* **Restoring SARGability:** Removing scalar functions from `WHERE` and `JOIN` predicates transforms full table scans into precise index seeks.
* **Execution Plan Stability:** Re-assigning parameters to local variables or utilizing `OPTION (RECOMPILE)` prevents performance regressions caused by parameter sniffing.
* **Defensive Guardrails:** Standardizing error handling with `BEGIN TRY ... BEGIN CATCH` ensures database state consistency during unexpected failures.
* **Repeatable Modernization:** Persisting verified refactoring patterns as Playbooks ensures consistent code quality across the entire engineering team.

---

# Day 3: 🔥 Crush Performance Bottlenecks — Real-Time Diagnostics from Wait Stats to Deadlock Graphs Using Devin AI

---
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/c76f1e90-f9a3-4398-abf5-db3734e744f0" />


## 3.1 Executive Overview & Core Objectives

When a critical production database slows down and management is demanding answers, performance tuning often degrades into reactive panic—throwing random indexes at the wall or restarting services in hopes of temporary relief. True database administration requires a scientific approach: systematically capturing wait statistics, evaluating query execution plans, inspecting plan cache bloat, and analyzing deadlock graphs.

In this chapter, you will leverage Devin AI to transform emergency performance troubleshooting into a calm, systematic diagnostic workflow. Rather than manually parsing thousands of lines of complex execution plan XML or dynamic management view (DMV) outputs, you will feed real-time diagnostic snapshots directly into Devin. Devin analyzes blocking chains, identifies non-SARGable predicates and implicit conversions, pinpoints parameter sniffing patterns, and delivers prioritized, non-production-tested remediation scripts.

```
+-----------------------------------+       Diagnostic Ingestion        +-----------------------+
|   Live Diagnostic Snapshots       | --------------------------------> |  Devin AI Workspace   |
|   - sp_WhoIsActive Outputs        |                                   |  - Root-Cause Engine  |
|   - Deadlock Graph XML            | <-------------------------------- |  - Wait Stat Analysis |
|   - Query Store Regression Data   |     Prioritized Fix & DDL         +-----------------------+
+-----------------------------------+                                               |
                                                                                    v
+-----------------------------------+       Validation & Test           +-----------------------+
|  SSMS Plan Verification           | <-------------------------------- | Remediation Output    |
|  - Reduced Logical Reads          |                                   | - SARGable Rewrites   |
|  - Eliminate Blocking & Locks     |                                   | - Targeted Index DDL  |
|  - Playbook Saved                 |                                   | - Parameter Hints     |
+-----------------------------------+                                   +-----------------------+
```

### Chapter Learning Objectives:
* **Master Systematic Performance Troubleshooting:** Replace reactive guessing with data-driven wait statistics and execution plan analysis.
* **Ingest & Parse Complex Diagnostics:** Feed `sp_WhoIsActive` outputs, execution plan XML, and deadlock graphs directly to Devin for automated root-cause analysis.
* **Identify & Eliminate Common Bottlenecks:** Pinpoint implicit conversions (`CONVERT_IMPLICIT`), parameter sniffing, blocking chains, and missing index recommendations.
* **Automate Query Store Regression Hunting:** Use Devin via the Model Context Protocol (MCP) to query historical execution metrics and flag query regressions over time.
* **Validate & Persist:** Test generated index DDL and query refactorings in a staging environment, compare baseline performance metrics in SSMS, and save the session as the **"Performance Tuning & Deadlock Resolution"** Playbook.

---

## 3.2 Architecture & Core Concepts (Theory & Plan)

### 1. Wait Statistics & Resource Bottlenecks
SQL Server uses a thread-queuing mechanism where tasks log their "waits" when forced to pause for resources. Analyzing wait statistics provides an immediate macro-level view of system health:
* **`PAGEIOLATCH_SH / PAGEIOLATCH_EX`:** Indicates disk I/O bottlenecks, often caused by missing indexes forcing full table scans.
* **`CXPACKET / CXCONSUMER`:** Indicates parallelism waits, frequently triggered by skewed data distribution or high-cost queries.
* **`LCK_M_X / LCK_M_U`:** Indicates lock contention where long-running transactions block other sessions.
* **`ASYNC_NETWORK_IO`:** Indicates that SQL Server is waiting for the application client to fetch and process returned data rows.

### 2. Execution Plan XML & Missing Index Heuristics
When SQL Server compiles a T-SQL query, it generates an execution plan stored internally as XML. This XML contains crucial diagnostic details, including:
* **Missing Index Warnings (`<MissingIndexes>`):** Heuristic index suggestions generated by the optimizer during query compilation.
* **Implicit Conversions (`CONVERT_IMPLICIT`):** Occurs when joining or filtering columns of incompatible data types (e.g., comparing `VARCHAR` to `NVARCHAR`), invalidating index seeks.
* **Estimate vs. Actual Row Discrepancies:** Signals stale column statistics or parameter sniffing issues.

### 3. Deadlock Graph Parsing
A deadlock occurs when two or more sessions hold locks on separate resources and each attempts to acquire an exclusive lock on the resource held by the other. SQL Server automatically terminates one session as the "deadlock victim." Analyzing the raw deadlock XML graph reveals the exact resource locks, T-SQL statements, and victim selection rules involved.

### The 4-Stage Performance Diagnostics Execution Plan:
1. **Capture Diagnostic Snapshot:** Execute `sp_WhoIsActive` or retrieve raw deadlock XML / Query Store top regression data.
2. **Ingest & Analyze:** Provide diagnostic XML and text outputs to Devin; request root-cause identification, blocking chain mapping, and wait stat classification.
3. **Generate Prioritized Fixes:** Direct Devin to rewrite queries to eliminate implicit conversions, formulate targeted index creation scripts (`CREATE INDEX`), and add parameter stability hints.
4. **Validation & Playbook Persistence:** Deploy fixes to staging, re-evaluate execution plans and wait stats in SSMS, and persist the workflow as a team Playbook.

---

## 3.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to diagnose and resolve a severe blocking and query performance bottleneck in your test environment.

### Step 1: Capturing Live Diagnostic Data with `sp_WhoIsActive`
During a simulated application workload, execute `sp_WhoIsActive` in SQL Server Management Studio (SSMS) with plan and lock capture flags enabled:

```sql
-- Capture active sessions, actual execution plans, and lock details
EXEC sp_WhoIsActive 
    @get_plans = 1,
    @get_locks = 1,
    @get_full_inner_text = 1;
GO
```

---

### Step 2: Ingesting Diagnostics into Devin
Copy the output table and the execution plan XML from `sp_WhoIsActive` and paste them into a new Devin session with the following prompt:

> **Prompt:** *"Analyze this live `sp_WhoIsActive` diagnostic snapshot and execution plan XML. Identify:
> 1. Top wait types and blocking chains (who is blocking whom).
> 2. Non-SARGable predicates or implicit data type conversions (`CONVERT_IMPLICIT`).
> 3. Parameter sniffing risks or stale statistics indicators.
> 4. Propose rewritten set-based queries, specific `CREATE INDEX` DDL statements, and rank recommendations by overall performance impact."*

---

### Step 3: Reviewing Devin's Root-Cause Analysis

#### Sample Output Analysis from Devin:
1. **Root Cause Identified:** Session ID `68` is holding an Exclusive Lock (`LCK_M_X`) on `dbo.CustomerOrders`, blocking Sessions `72`, `85`, and `91`.
2. **Performance Anti-Pattern:** Session `68` is running a query containing `WHERE UPPER(AccountCode) = @AccountCode` against an `NVARCHAR(50)` column using a `VARCHAR(50)` parameter. This causes a `CONVERT_IMPLICIT` operation and forces a full clustered index scan of 12,000,000 rows.
3. **Secondary Bottleneck:** High `PAGEIOLATCH_SH` wait times across secondary sessions due to excessive logical reads.

---

### Step 4: Generating Modernized Query & Targeted Index DDL
Devin produces the optimized, SARGable T-SQL code along with the corresponding covering index DDL:

```sql
-- Step 4A: Targeted Non-Clustered Covering Index
CREATE NONCLUSTERED INDEX IX_CustomerOrders_AccountCode_Inc_Totals
ON dbo.CustomerOrders (AccountCode)
INCLUDE (TotalAmount, OrderDate, OrderStatus)
WITH (ONLINE = ON, DATA_COMPRESSION = PAGE);
GO

-- Step 4B: Modernized, SARGable Query with Parameter Matching
DECLARE @LocalAccountCode NVARCHAR(50) = @AccountCode; -- Type alignment prevents implicit conversion

SELECT 
    OrderID,
    TotalAmount,
    OrderDate,
    OrderStatus
FROM dbo.CustomerOrders
WHERE AccountCode = @LocalAccountCode -- SARGable predicate enables Index Seek
OPTION (RECOMPILE); -- Prevents parameter sniffing plan degradation
GO
```

---

### Step 5: Hunting Query Store Regressions via MCP
If connected to your instance via the Model Context Protocol (MCP), ask Devin to inspect historical performance regressions directly from Query Store:

> **Prompt:** *"Using the connected SQL Server MCP server, query Query Store DMVs for the top 5 queries with the highest CPU execution variance over the last 7 days. Generate a summary table listing Query ID, Execution Count, Average Duration (ms), and Plan Count."*

#### Sample Query Store Output Table:

| Query ID | Object Name | Exec Count | Avg Duration (ms) | Duration Variance | Top Wait Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `142` | `usp_GetMonthlyRevenue` | 45,200 | 1,850.20 | +420% | `PAGEIOLATCH_SH` |
| `89` | `usp_SearchInventory` | 112,000 | 920.50 | +180% | `CXPACKET` |
| `305` | `usp_ProcessOrderBatch` | 8,400 | 4,110.00 | +310% | `LCK_M_X` |

---

### Step 6: SSMS Verification & Playbook Persistence
1. Apply the recommended non-clustered index DDL (`IX_CustomerOrders_AccountCode_Inc_Totals`) in your non-production environment.
2. Re-run the workload and capture updated metrics in SSMS using `SET STATISTICS IO, TIME ON;`:
   * **Pre-Optimization:** Logical reads: `145,200`, CPU time: `3,400 ms`, Duration: `3,850 ms` (Clustered Index Scan).
   * **Post-Optimization:** Logical reads: `12`, CPU time: `0 ms`, Duration: `2 ms` (Index Seek).
3. Confirm that all blocking chains (`LCK_M_X`) are resolved.
4. In Devin, select **Save as Playbook** and title it: **"Performance Tuning & Deadlock Resolution"**.

---

## 3.4 Chapter Summary & Key Takeaways

* **Systematic Diagnostics:** Replacing guesswork with structured wait statistics (`sp_WhoIsActive`, DMVs) ensures performance fixes target the true underlying bottleneck.
* **Eliminating Implicit Conversions:** Matching parameter data types and removing functions from `WHERE` predicates converts full table scans into lightning-fast index seeks.
* **Deadlock Resolution:** Ingesting raw deadlock XML into Devin allows DBAs to instantly trace locking conflicts and apply covering indexes or re-ordered transaction steps.
* **Query Store Insights:** Leveraging Devin over MCP to monitor Query Store enables proactive detection of query regressions before users report system slowdowns.
* **Team Empowerment:** Saving verified diagnostic and indexing workflows as Playbooks ensures consistent, rapid incident response across the entire IT team.

---

# Day 4: ⚙️ Automate Everything — Build Rock-Solid PowerShell Scripts, Fleet Health Checks & Maintenance Jobs Using Devin AI

---

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/3e432c8e-59d7-4cbb-8750-0e35670b49ac" />


## 4.1 Executive Overview & Core Objectives

Managing an enterprise SQL Server estate often devolves into "click-ops"—manually logging into individual instances to verify backup completion, check disk space, inspect Availability Group replication lag, and verify patch levels. As database environments grow to dozens or hundreds of servers, manual checks become unsustainable, error-prone, and a major cause of missed system warnings.

In this chapter, you will leverage Devin AI to construct production-ready PowerShell automation pipelines utilizing SQL Server Management Objects (SMO), `dbatools`, and `Invoke-Sqlcmd`. Rather than writing fragile, unhandled automation scripts from scratch, you will direct Devin to generate idempotent, self-healing PowerShell scripts equipped with robust `try/catch` error handling, structured CSV logging, automated email reporting, and `-WhatIf` safety execution modes.

```
+-----------------------------------+       CMS Discovery & Automation       +-----------------------+
|  Central Management Server (CMS)  | -------------------------------------> |  Devin AI Workspace   |
|  - Server Group Inventory         |                                        |  - PowerShell Engine  |
|  - Target Instance Fleet          | <------------------------------------- |  - dbatools & SMO     |
+-----------------------------------+        Fleet Health Execution          +-----------------------+
                                                                                         |
                                                                                         v
+-----------------------------------+       Validation & Alerts              +-----------------------+
|  Audited Fleet Output             | <------------------------------------- | Production Automation |
|  - Fleet Health CSV Report        |                                        | - Backup Age Audits   |
|  - Automated HTML Email Summary   |                                        | - AG Replica Lag      |
|  - Saved "Daily Fleet Health"     |                                        | - Patch & Version Check|
+-----------------------------------+                                        +-----------------------+
```

### Chapter Learning Objectives:
* **Master Multi-Server Fleet Automation:** Leverage Central Management Servers (CMS) and `dbatools` to execute standardized health checks across hundreds of SQL Server instances simultaneously.
* **Build Resilient, Idempotent PowerShell Scripts:** Instruct Devin to write self-healing scripts that survive network blips, retry transient failures, and support `-WhatIf` dry-run execution.
* **Automate Critical SLA Compliance Monitoring:** Audit database backup ages (Full, Differential, Transaction Log), AG secondary replication lag, and server patch levels in a single unified execution stream.
* **Generate Multi-Channel Alerts:** Configure Devin to output structured CSV audit logs alongside formatted HTML email summaries for IT operations teams.
* **Validate & Persist:** Test automation scripts safely in non-production environments using `-WhatIf`, verify output log integrity, and persist the session as the **"Daily Fleet Health"** Playbook.

---

## 4.2 Architecture & Core Concepts (Theory & Plan)

### 1. Central Management Servers (CMS) & `dbatools`
A Central Management Server (CMS) stores a hierarchy of registered SQL Server instances. When combined with the open-source `dbatools` PowerShell module, DBAs can execute parallel administrative commands across entire server groups without hardcoding individual server names or connection strings into scripts.

### 2. Idempotency & Defensive Script Design
A script is **idempotent** if running it multiple times yields the exact same outcome without causing unintended side effects, duplicate records, or script crashes. Devin builds resilience into PowerShell automation by implementing:
* **Structured Exception Handling (`try / catch / finally`):** Traps individual instance connection failures without halting execution across the rest of the server fleet.
* **Parametrized `-WhatIf` and `-Confirm` Safety Switches:** Allows DBAs to simulate script execution and review pending actions before making actual changes.
* **Retry Logic & Network Timeout Protections:** Prevents script failure during transient network spikes or temporary secondary node restarts.

### 3. Multi-Metric Health Inspection Architecture
A comprehensive fleet health check must evaluate multiple operational vectors simultaneously:
1. **Backup SLA Verification:** Flag any database where the last Full backup is older than 24 hours, Differential is older than 12 hours, or Transaction Log backup is older than 1 hour.
2. **Availability Group Lag Monitoring:** Inspect hardening LSNs and send queue sizes across secondary replicas to flag synchronization delays.
3. **Patch Level & OS Build Inventory:** Inspect target instance build numbers (`SERVERPROPERTY('ProductVersion')`) against corporate baseline patch requirements.

### The 4-Stage Automation Execution Plan:
1. **Define Fleet Target & SLA Criteria:** Identify the CMS group and establish exact SLA thresholds for backup age, AG lag, and disk thresholds.
2. **Generate PowerShell with Devin:** Prompt Devin to write a modular `dbatools` script incorporating error handling, CSV export, HTML email generation, and `-WhatIf` support.
3. **Expand & Refine Capabilities:** Request iterative additions for AG secondary lag monitoring and instance version inventorying.
4. **Validation & Playbook Persistence:** Dry-run the script in `-WhatIf` mode, verify output CSV reports against live SSMS metadata, and save the session as a team Playbook.

---

## 4.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to build and deploy your automated fleet health check script.

### Step 1: Preparing the Central Management Server (CMS) Context
Ensure your primary management workstation has the `dbatools` module installed and access to your Central Management Server group (e.g., `SQLMGMT01\CMS_GROUP` registered as `ProductionServers`):

```powershell
# Verify dbatools installation on management workstation
If (-not (Get-Module -ListAvailable -Name dbatools)) {
    Install-Module dbatools -Scope CurrentUser -AllowClobber
}
Import-Module dbatools
```

---

### Step 2: Formulating the Production Automation Prompt in Devin
Start a new session in Devin and issue the following automation requirement prompt:

> **Prompt:** *"Write a production-ready PowerShell script using `dbatools` that checks the last successful Full, Differential, and Transaction Log backup age across all SQL Server instances registered in a Central Management Server (CMS) group named 'ProductionServers' on CMS instance 'SQLMGMT01'. 
> Requirements:
> 1. Flag any database where Full backup > 24 hours or Log backup > 1 hour.
> 2. Include robust `try/catch` error handling per server so one offline host does not stop execution.
> 3. Support `-WhatIf` dry-run execution.
> 4. Export detailed audit results to a timestamped CSV file and generate an HTML email summary for out-of-SLA databases.
> 5. Include clear comment-based help and parameter declarations."*

---

### Step 3: Reviewing the Generated PowerShell Script
Devin generates the following modular, enterprise-grade PowerShell script (`Get-SqlFleetHealth.ps1`):

```powershell
<#
.SYNOPSIS
    Automated SQL Server Fleet Health Audit Script
.DESCRIPTION
    Queries CMS to audit backup SLA compliance, AG secondary replication lag, and patch levels.
.PARAMETER CmsInstance
    The Central Management Server instance hosting registered server groups.
.PARAMETER CmsGroupName
    The specific CMS group name to audit.
.PARAMETER SmtpServer
    SMTP Server for email alert delivery.
.EXAMPLE
    .\Get-SqlFleetHealth.ps1 -CmsInstance "SQLMGMT01" -CmsGroupName "ProductionServers" -WhatIf
#>
[CmdletBinding(SupportsShouldProcess = $true)]
param (
    [Parameter(Mandatory = $true)]
    [string]$CmsInstance = "SQLMGMT01",

    [Parameter(Mandatory = $true)]
    [string]$CmsGroupName = "ProductionServers",

    [string]$ReportPath = "C:\DBA_Reports\FleetHealth",
    [string]$SmtpServer = "smtp.corp.internal",
    [string]$EmailTo = "dba-alerts@corp.internal",
    [string]$EmailFrom = "devin-dba-automation@corp.internal"
)

# Ensure output directory exists
if (-not (Test-Path -Path $ReportPath)) {
    New-Item -ItemType Directory -Path $ReportPath -Force | Out-Null
}

$Timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
$CsvOutputFile = Join-Path -Path $ReportPath -ChildPath "FleetHealth_$Timestamp.csv"
$AuditResults = [System.Collections.Generic.List[PSCustomObject]]::new()

Write-Host "Fetching registered servers from CMS [$CmsInstance] group [$CmsGroupName]..." -ForegroundColor Cyan

try {
    $ServerList = Get-DbaRegisteredServer -SqlInstance $CmsInstance -Group $CmsGroupName -ErrorAction Stop
} catch {
    Write-Error "Failed to retrieve servers from CMS: $_"
    exit
}

foreach ($Server in $ServerList) {
    $InstanceName = $Server.DbaInstanceName
    Write-Host "Auditing Instance: [$InstanceName]..." -ForegroundColor Yellow

    if ($PSCmdlet.ShouldProcess($InstanceName, "Audit Backup SLA & Health Metrics")) {
        try {
            # Audit Backup Compliance via dbatools
            $Backups = Get-DbaDbBackupHistory -SqlInstance $InstanceName -SqlCredential $DbaCredentials -ErrorAction Stop | 
                       Group-Object Database | ForEach-Object {
                           $LastFull = ($_.Group | Where-Type Full | Sort-Object LastFullBackupDate -Descending | Select-Object -First 1).LastFullBackupDate
                           $LastLog  = ($_.Group | Where-Type Log  | Sort-Object LastLogBackupDate  -Descending | Select-Object -First 1).LastLogBackupDate
                           
                           $FullAgeHours = if ($LastFull) { (New-TimeSpan -Start $LastFull -End (Get-Date)).TotalHours } else { 999 }
                           $LogAgeHours  = if ($LastLog)  { (New-TimeSpan -Start $LastLog  -End (Get-Date)).TotalHours } else { 999 }

                           $SlaStatus = if ($FullAgeHours -gt 24 -or $LogAgeHours -gt 1) { "OUT_OF_SLA" } else { "HEALTHY" }

                           [PSCustomObject]@{
                               Timestamp     = Get-Date
                               InstanceName  = $InstanceName
                               DatabaseName  = $_.Name
                               LastFullBackup= $LastFull
                               FullAgeHours  = [math]::Round($FullAgeHours, 2)
                               LastLogBackup = $LastLog
                               LogAgeHours   = [math]::Round($LogAgeHours, 2)
                               SlaStatus     = $SlaStatus
                               ErrorMessage  = "None"
                           }
                       }
            $AuditResults.AddRange($Backups)
        } catch {
            Write-Warning "Failed to audit instance [$InstanceName]: $_"
            $AuditResults.Add([PSCustomObject]@{
                Timestamp     = Get-Date
                InstanceName  = $InstanceName
                DatabaseName  = "N/A"
                LastFullBackup= $null
                FullAgeHours  = 999
                LastLogBackup = $null
                LogAgeHours   = 999
                SlaStatus     = "CONNECTION_FAILED"
                ErrorMessage  = $_.Exception.Message
            })
        }
    }
}

# Export Results to CSV
$AuditResults | Export-Csv -Path $CsvOutputFile -NoTypeInformation
Write-Host "Audit completed. Report saved to: $CsvOutputFile" -ForegroundColor Green
```

---

### Step 4: Iterating & Expanding: Adding Availability Group Lag & Version Inventory
Refine the script by prompting Devin to incorporate Availability Group replica sync metrics and SQL Server build level checks:

> **Prompt:** *"Extend the PowerShell script to also check Availability Group secondary synchronization lag (redo queue size and log send queue size) and capture the SQL Server Product Version/Patch Level for every audited instance."*

Devin updates the script object model to append AG replication metrics:

```powershell
# Appended AG Synchronization Lag Inspection Module
if (Get-DbaAgReplica -SqlInstance $InstanceName) {
    $AgStatus = Get-DbaAgReplica -SqlInstance $InstanceName | Select-Object Name, Role, SynchronizationHealth, LogSendQueueSize, RedoQueueSize
    # Append AG metrics into the unified audit collector...
}
```

---

### Step 5: Testing in `-WhatIf` Mode & Executing Fleet Verification
1. Run the script in safe dry-run mode from your management console:

```powershell
.\Get-SqlFleetHealth.ps1 -CmsInstance "SQLMGMT01" -CmsGroupName "ProductionServers" -WhatIf
```

2. Confirm that `-WhatIf` lists target instances without sending premature alerts or writing log files.
3. Execute the full script without `-WhatIf` to perform the actual fleet audit.
4. Inspect the generated CSV report (`FleetHealth_20261003_090000.csv`) and verify HTML email rendering in your inbox.

---

### Step 6: Playbook Persistence
In Devin, select **Save as Playbook** and title the workflow: **"Daily Fleet Health"**.

---

## 4.4 Chapter Summary & Key Takeaways

* **Eliminating "Click-Ops":** Combining CMS server groups with `dbatools` allows DBAs to audit hundreds of database instances in seconds rather than hours.
* **Idempotent Automation:** Implementing `try/catch` error trapping ensures isolated host failures or network hiccups do not disrupt fleet-wide audit routines.
* **Safety First (`-WhatIf`):** Native parameter support for `-WhatIf` guarantees that DBAs can test complex automation routines safely prior to execution.
* **Unified Compliance Observability:** Consolidating backup SLA tracking, AG replication queue metrics, and version patch inventories into a single CSV/Email report guarantees total estate visibility.
* **Reusable Knowledge:** Saving validated automation routines as Playbooks standardizes daily operational checks across the entire IT team.

---

# Day 5: 🛡️ Always On Mastery — Map AGs, Generate Failover Runbooks & Automate Disaster Recovery with Devin AI

---
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/d9793477-7396-4df4-b50f-8b5eb660918f" />



## 5.1 Executive Overview & Core Objectives

High Availability (HA) and Disaster Recovery (DR) represent the most critical operational responsibilities of a SQL Server Database Administrator. Among enterprise HA solutions, SQL Server Always On Availability Groups (AGs) provide database-level redundancy across primary and secondary replicas. However, maintaining AG topologies, inspecting synchronization lag across replicas, and executing failovers during high-stress outages remain complex and error-prone tasks.

In this chapter, you will leverage Devin AI to automate Availability Group topology discovery, real-time health inspection, manual failover runbook generation, and disaster recovery testing. Rather than digging through complex Dynamic Management Views (DMVs) or attempting to execute unverified failover scripts during an emergency, you will use Devin to continuously map AG topologies, generate step-by-step markdown runbooks with pre- and post-failover checks, and build safe, automated PowerShell failover scripts.

```
+-----------------------------------+       DMV Topology Ingestion          +-----------------------+
|  Always On AG Cluster Replicas    | ------------------------------------> |  Devin AI Workspace   |
|  - Primary Node (Read-Write)      |                                       |  - Topology Mapper    |
|  - Secondary Node (Synchronized)  | <------------------------------------ |  - Runbook Generator  |
+-----------------------------------+         Real-Time State Mapping       +-----------------------+
                                                                                        |
                                                                                        v
+-----------------------------------+       Validation & Test DR            +-----------------------+
|  Validated DR Readiness           | <------------------------------------ | Production DR Assets  |
|  - Markdown AG Topology Diagram   |                                       | - Pre-Failover Checks |
|  - Step-by-Step Manual Runbook    |                                       | - T-SQL & PowerShell  |
|  - Playbook: AG Failover Runbook  |                                       | - Post-Failover Audit |
+-----------------------------------+                                       +-----------------------+
```

### Chapter Learning Objectives:
* **Master AG Topology Mapping:** Use live SQL Server DMVs via Devin to map Availability Group replicas, failover modes, availability modes, and synchronization states.
* **Monitor Hardened LSNs & Recovery Point Objectives (RPO):** Evaluate log send queue sizes, redo queue sizes, and last hardened Log Sequence Numbers (LSNs) to measure real-time data loss risks.
* **Generate Step-by-Step Emergency Runbooks:** Direct Devin to compile clear, numbered failover runbooks equipped with explicit pre-checks, manual T-SQL commands, and post-failover health validations.
* **Build Automated Failover PowerShell Scripts:** Construct idempotent PowerShell automation containing safety guards that prevent accidental failovers to unsynchronized or unhealthy secondary replicas.
* **Validate & Persist:** Execute simulated disaster recovery drills in a test Availability Group environment and save the verified workflow as the **"AG Failover Runbook Generator"** Playbook.

---

## 5.2 Architecture & Core Concepts (Theory & Plan)

### 1. Always On Availability Groups & Replication Mechanics
SQL Server Always On Availability Groups establish a failover environment for a set of user databases. Transaction log records generated on the primary replica are sent to each secondary replica via background database mirroring endpoints:
* **Synchronous-Commit Mode:** The primary replica waits for the secondary replica to harden transaction log records to disk before confirming transaction commit to the client application (Zero Data Loss / RPO = 0).
* **Asynchronous-Commit Mode:** The primary replica commits transactions without waiting for secondary log hardening, providing minimal latency impact over WANs at the cost of potential data loss during forced failover.

### 2. Log Sequence Numbers (LSN), Send Queue & Redo Queue Metrics
Monitoring AG health requires tracking specific DMV counters to verify that secondary replicas are caught up:
* **Log Send Queue Size (KB):** The amount of transaction log records on the primary waiting to be transmitted to the secondary.
* **Redo Queue Size (KB):** The amount of transaction log records hardened on the secondary waiting to be redone into the secondary database.
* **Last Hardened LSN & Time:** The exact transaction boundary hardened on the secondary disk, defining the exact Recovery Point Objective (RPO).

### 3. Disaster Recovery Runbooks & Defensive Failover Guardrails
A disaster recovery runbook must eliminate guesswork during late-night production outages. Devin generates structured runbooks that enforce strict operational gates:
1. **Pre-Failover Health Checks:** Verify that target secondary synchronization state is `SYNCHRONIZED` and `redo_queue_size == 0`.
2. **Quorum & WSFC Inspection:** Confirm Windows Server Failover Cluster (WSFC) quorum status.
3. **Execution Commands:** Issue controlled planned manual failovers (`ALTER AVAILABILITY GROUP ... FAILOVER`).
4. **Post-Failover Routing Validation:** Inspect listener routing, verify read-only intent redirection, and validate application connectivity.

### The 4-Stage DR Execution Plan:
1. **Discover & Query AG DMVs:** Query `sys.availability_groups`, `sys.availability_replicas`, and `sys.dm_hadr_database_replica_states`.
2. **Generate Topology & Runbook in Devin:** Prompt Devin to generate a visual ASCII/markdown topology map alongside a structured failover runbook.
3. **Build Automated Failover PowerShell Script:** Instruct Devin to write a `dbatools`-powered failover script featuring automated safety gates.
4. **Validation & Playbook Persistence:** Test the failover runbook against a staging Availability Group, confirm listener movement, and save the session as a team Playbook.

---

## 5.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to map your Availability Group topology and generate automated disaster recovery runbooks.

### Step 1: Querying AG Topology & Synchronization Health via DMVs
In SQL Server Management Studio (SSMS), execute the following T-SQL query to inspect the live status of your Availability Group cluster:

```sql
SELECT 
    ag.name AS [AG_Name],
    ar.replica_server_name AS [Replica_Server],
    ar.availability_mode_desc AS [Availability_Mode],
    ar.failover_mode_desc AS [Failover_Mode],
    drs.synchronization_state_desc AS [Sync_State],
    drs.synchronization_health_desc AS [Sync_Health],
    drs.log_send_queue_size AS [Log_Send_Queue_KB],
    drs.redo_queue_size AS [Redo_Queue_KB],
    drs.last_hardened_lsn AS [Last_Hardened_LSN],
    drs.last_hardened_time AS [Last_Hardened_Time]
FROM sys.availability_groups ag
INNER JOIN sys.availability_replicas ar 
    ON ag.group_id = ar.group_id
INNER JOIN sys.dm_hadr_database_replica_states drs 
    ON ar.replica_id = drs.replica_id AND ar.group_id = drs.group_id
ORDER BY ag.name, ar.replica_server_name;
GO
```

---

### Step 2: Formulating the Topology & Runbook Prompt in Devin
Start a new session in Devin (connected via MCP or provided with DMV output) and issue the following prompt:

> **Prompt:** *"Query the connected SQL Server Availability Group configuration using HADR DMVs. 
> Requirements:
> 1. List all AGs, replicas, current roles (Primary/Secondary), availability modes, synchronization states, and last hardened LSNs.
> 2. Generate a clean markdown topology diagram representing the primary/secondary relationship and listener endpoints.
> 3. Generate a step-by-step manual failover runbook containing pre-checks, exact T-SQL failover syntax, and post-failover verification scripts."*

---

### Step 3: Reviewing the Generated AG Topology & Markdown Runbook
Devin compiles the real-time cluster state into a structured Markdown document:

```markdown
# Availability Group Topology & Failover Runbook

## Cluster Topology Diagram
[AG_CoreData] (Listener: ag-core-listener.corp.internal:1433)
 ├── SQLPROD-AG01 (Primary | Synchronous | Automatic Failover) -> HEALTHY
 └── SQLPROD-AG02 (Secondary | Synchronous | Automatic Failover) -> SYNCHRONIZED (Log Queue: 0 KB)

---

## Emergency Manual Failover Runbook for AG_CoreData

### Phase 1: Pre-Failover Validation (Run on Target Secondary: SQLPROD-AG02)
Execute prior to initiating failover to ensure zero data loss:

```sql
-- Confirm Target Secondary is Synchronized
SELECT 
    ar.replica_server_name,
    drs.synchronization_state_desc,
    drs.log_send_queue_size,
    drs.redo_queue_size
FROM sys.dm_hadr_database_replica_states drs
JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id
WHERE ar.replica_server_name = @@SERVERNAME
  AND drs.synchronization_state_desc = 'SYNCHRONIZED'
  AND drs.redo_queue_size = 0;
-- IF NO ROWS RETURNED: DO NOT PROCEED WITH PLANNED FAILOVER!
```

### Phase 2: Controlled Manual Failover Execution (Run on Target Secondary)
```sql
-- Connect directly to Secondary Node (SQLPROD-AG02)
ALTER AVAILABILITY GROUP [AG_CoreData] FAILOVER;
GO
```

### Phase 3: Post-Failover Verification
```sql
-- Verify New Primary Status and Listener IP Routing
SELECT 
    ag.name AS AGName,
    ar.replica_server_name,
    hars.role_desc AS CurrentRole
FROM sys.dm_hadr_availability_replica_states hars
JOIN sys.availability_groups ag ON hars.group_id = ag.group_id
JOIN sys.availability_replicas ar ON hars.replica_id = ar.replica_id
WHERE hars.is_local = 1;
```
```

---

### Step 4: Generating Automated PowerShell AG Failover Script
Instruct Devin to generate a safety-enforced PowerShell failover script using `dbatools`:

> **Prompt:** *"Write a PowerShell script using `dbatools` named `Switch-DbaAgPrimary.ps1` that performs a planned failover of an Availability Group. 
> Include safety gates:
> 1. Check that the target secondary is 100% `SYNCHRONIZED` and `RedoQueueSize` is 0.
> 2. Abort immediately if data loss could occur.
> 3. Support `-WhatIf` dry-run mode and log all steps to a console transcript."*

Devin outputs the production-grade script:

```powershell
<#
.SYNOPSIS
    Automated Safety-Enforced AG Failover Script
.DESCRIPTION
    Performs a safe, zero-data-loss failover of a SQL Server Availability Group using dbatools.
#>
[CmdletBinding(SupportsShouldProcess = $true)]
param (
    [Parameter(Mandatory = $true)]
    [string]$AgName = "AG_CoreData",

    [Parameter(Mandatory = $true)]
    [string]$TargetSecondary = "SQLPROD-AG02"
)

Import-Module dbatools -ErrorAction Stop

Write-Host "Evaluating Failover Readiness for AG [$AgName] on Target [$TargetSecondary]..." -ForegroundColor Cyan

# Inspect Sync State
$ReplicaState = Get-DbaAgReplica -SqlInstance $TargetSecondary -AvailabilityGroup $AgName | 
                Where-Object Name -eq $TargetSecondary

if ($ReplicaState.SynchronizationState -ne "Synchronized" -or $ReplicaState.RedoQueueSize -gt 0) {
    Write-Error "CRITICAL SAFETY VIOLATION: Target Secondary [$TargetSecondary] is not fully synchronized! Redo Queue: $($ReplicaState.RedoQueueSize) KB. Aborting failover."
    exit
}

Write-Host "Target [$TargetSecondary] is HEALTHY and SYNCHRONIZED. Proceeding with failover..." -ForegroundColor Green

if ($PSCmdlet.ShouldProcess("AG [$AgName]", "Failover Primary Role to Target [$TargetSecondary]")) {
    try {
        Invoke-DbaAgFailover -SqlInstance $TargetSecondary -AvailabilityGroup $AgName -Confirm:$false -ErrorAction Stop
        Write-Host "SUCCESS: AG [$AgName] successfully failed over to [$TargetSecondary]." -ForegroundColor Green
    } catch {
        Write-Error "FAILOVER FAILED: $_"
    }
}
```

---

### Step 5: Validating Against Test AG & Executing Simulated Drills
1. Run `Switch-DbaAgPrimary.ps1` in safe `-WhatIf` mode against your test Availability Group:

```powershell
.\Switch-DbaAgPrimary.ps1 -AgName "AG_CoreData" -TargetSecondary "SQLPROD-AG02" -WhatIf
```

2. Perform a planned failover in your test environment and confirm that the listener (`ag-core-listener`) re-routes client connections to `SQLPROD-AG02` within seconds.
3. Re-run the DMV topology script to confirm that roles swapped cleanly.

---

### Step 6: Playbook Persistence
In Devin, select **Save as Playbook** and title the workflow: **"AG Failover Runbook Generator"**.

---

## 5.4 Chapter Summary & Key Takeaways

* **Automated Topology Mapping:** Using DMVs with Devin provides instant visibility into complex multi-node Availability Group clusters and listener states.
* **RPO & LSN Observability:** Continuously monitoring `log_send_queue_size` and `redo_queue_size` guarantees that failovers are executed with zero data loss.
* **Standardized DR Runbooks:** Eliminating ambiguity during high-stress outages with step-by-step markdown runbooks ensures any on-call team member can perform a safe failover.
* **Safety-Gated Automation:** Enforcing hard checks on secondary synchronization states in PowerShell scripts prevents accidental forced failovers and data corruption.
* **Team Readiness:** Persisting verified DR workflows as Playbooks allows IT teams to execute disaster recovery simulation drills with complete confidence.

---

# Day 6: 🔒 Lock the Doors — Automated Security Audits, Least-Privilege Remediation & Orphaned User Cleanup with Devin AI

---
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/59b3c3af-14f5-4a79-a99c-8e4538decdcb" />



## 6.1 Executive Overview & Core Objectives

Maintaining a secure database environment requires constant vigilance, yet security posture management is frequently neglected until a compliance audit or security incident forces immediate action. Over years of organizational growth, SQL Server instances accumulate permission bloat—temporary `sysadmin` assignments that were never revoked, service accounts with excessive permissions, and orphaned database users left behind after employees depart.

In this chapter, you will leverage Devin AI to automate comprehensive SQL Server security audits, enforce the Principle of Least Privilege, and remediate orphaned users without interrupting legitimate business applications. Rather than manually inspecting server principals and database role memberships across dozens of instances, you will direct Devin to execute automated security sweeps, generate granular role-based access control (RBAC) scripts, and maintain continuous compliance logging.

```
+-----------------------------------+       Security Audit Ingestion        +-----------------------+
|  SQL Server Instance Security     | ------------------------------------> |  Devin AI Workspace   |
|  - Server Logins (sys.server_principals)|                                 |  - Security Auditor   |
|  - Database Users (sys.database_principals)| <-------------------------- |  - RBAC Generator     |
+-----------------------------------+        Audited Permission Map         +-----------------------+
                                                                                        |
                                                                                        v
+-----------------------------------+       Remediation & Compliance        +-----------------------+
|  Audited Security Estate          | <------------------------------------ | Production Security   |
|  - Least-Privilege Role Scripts   |                                       | - Revoke Over-Privilege|
|  - Orphaned User Fix Scripts      |                                       | - Grant Minimal RBAC  |
|  - Playbook: Security Remediation |                                       | - Continuous Audit    |
+-----------------------------------+                                       +-----------------------+
```

### Chapter Learning Objectives:
* **Master Automated Security Posture Audits:** Leverage SQL Server catalog views (`sys.server_principals`, `sys.database_principals`) via Devin to inventory high-privilege logins (`sysadmin`, `CONTROL SERVER`, `db_owner`).
* **Identify & Remediate Orphaned Database Users:** Detect database users whose associated server logins have been dropped, mapping or dropping them safely using automated T-SQL scripts.
* **Implement the Principle of Least Privilege:** Replace broad administrative server roles with custom, highly scoped database roles that grant only the exact permissions required for application functionality.
* **Automate Compliance Auditing:** Configure Devin to generate automated security compliance reports for internal security teams and external auditors.
* **Validate & Persist:** Verify security remediation scripts in staging environments, confirm application connectivity under scoped credentials, and persist the workflow as the **"SQL Server Security Audit & Remediation"** Playbook.

---

## 6.2 Architecture & Core Concepts (Theory & Plan)

### 1. Server Principals vs. Database Principals
SQL Server separates instance-level authentication from database-level authorization:
* **Server Principals (Logins):** Authenticate users or services at the SQL Server instance level (e.g., Windows Logins, SQL Logins).
* **Database Principals (Users):** Authorize permissions inside individual databases.
* **Orphaned Users:** A database user becomes "orphaned" when its underlying Security Identifier (SID) no longer matches any active server login on the host instance. This commonly occurs following database restores or user deletions.

### 2. The Principle of Least Privilege & Permission Bloat
Granting administrative roles like `sysadmin` or `db_owner` to application service accounts introduces severe security vulnerabilities. Under the **Principle of Least Privilege**, principals must be granted only the minimum permissions necessary to perform their required tasks (e.g., `EXECUTE` on specific schemas or `SELECT`/`INSERT` on designated tables).

### 3. Continuous Audit Architecture
Static security reviews quickly become obsolete. An effective database security strategy combines:
1. **Inventory Audits:** Identifying all members of high-privilege roles (`sysadmin`, `serveradmin`, `db_owner`).
2. **Orphaned User Detection:** Scanning all databases for unmatched SIDs.
3. **Remediation Scripting:** Generating non-destructive T-SQL scripts that create explicit user-defined roles, reassign SIDs via `ALTER USER ... WITH LOGIN`, or drop stale accounts.

### The 4-Stage Security Audit Execution Plan:
1. **Capture Security Metadata:** Query instance and database catalog views to gather login, role, and permission data.
2. **Ingest & Analyze in Devin:** Feed security metadata into Devin; request a risk-ranked vulnerability analysis highlighting over-privileged accounts and orphaned users.
3. **Generate Remediation Scripts:** Instruct Devin to write T-SQL scripts that replace broad admin rights with custom granular roles and resolve orphaned SIDs.
4. **Validation & Playbook Persistence:** Test remediation scripts in a non-production environment, verify app functionality, and save the session as a team Playbook.

---

## 6.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to execute an enterprise security audit and remediate over-privileged logins.

### Step 1: Auditing High-Privilege Server & Database Roles via T-SQL
Execute the following query in SQL Server Management Studio (SSMS) to capture all members of `sysadmin`, `CONTROL SERVER`, and `db_owner` roles:

```sql
-- Audit High-Privilege Server Logins
SELECT 
    sp.name AS [Login_Name],
    sp.type_desc AS [Login_Type],
    sp.is_disabled AS [Is_Disabled],
    sro.name AS [Server_Role]
FROM sys.server_role_members srm
INNER JOIN sys.server_principals sp ON srm.member_principal_id = sp.principal_id
INNER JOIN sys.server_principals sro ON srm.role_principal_id = sro.principal_id
WHERE sro.name IN ('sysadmin', 'control server')
ORDER BY sp.name;

-- Audit Orphaned Users in Current Database
SELECT 
    dp.name AS [Orphaned_User],
    dp.type_desc AS [User_Type],
    dp.create_date AS [Created_Date]
FROM sys.database_principals dp
LEFT JOIN sys.server_principals sp ON dp.sid = sp.sid
WHERE sp.sid IS NULL 
  AND dp.type IN ('S', 'U', 'G') -- SQL, Windows, or Group users
  AND dp.name NOT IN ('dbo', 'guest', 'INFORMATION_SCHEMA', 'sys');
GO
```

---

### Step 2: Ingesting Security Metadata into Devin
Copy the output tables and issue the following audit prompt to Devin:

> **Prompt:** *"Analyze this SQL Server security audit snapshot. 
> Requirements:
> 1. Flag all logins with excessive `sysadmin` or `CONTROL SERVER` privileges.
> 2. List all orphaned users and identify their target databases.
> 3. Generate a security risk matrix categorized by High, Medium, and Low severity.
> 4. Provide T-SQL remediation scripts to safely revoke `sysadmin` status, create custom scoped database roles (Least Privilege), and remap or drop orphaned users."*

---

### Step 3: Reviewing Devin's Security Analysis & Risk Matrix

#### Sample Security Audit Report from Devin:

| Severity | Category | Principal / User | Issue Description | Recommended Action |
| :--- | :--- | :--- | :--- | :--- |
| **CRITICAL** | Over-Privileged | `svc_reporting` | App service account holds `sysadmin` privileges. | Revoke `sysadmin`; grant `db_datareader` on `SalesDB`. |
| **HIGH** | Orphaned User | `SalesUser_Old` | Database user in `SalesDB` has no matching server login. | Remap SID or drop user if inactive. |
| **MEDIUM** | Stale Login | `corp\jdoe_admin` | Disabled AD account retains `db_owner` membership. | Remove user from `db_owner` role. |

---

### Step 4: Reviewing Generated Least-Privilege Remediation T-SQL
Devin generates a production-ready remediation script to replace `sysadmin` access with a strictly scoped role (`db_reporting_exec`):

```sql
-- Step 4A: Revoke sysadmin from Application Service Account
ALTER SERVER ROLE [sysadmin] DROP MEMBER [svc_reporting];
GO

-- Step 4B: Create Scoped Custom Database Role in Target Database
USE [SalesDB];
GO

IF NOT EXISTS (SELECT * FROM sys.database_principals WHERE name = 'db_reporting_exec')
BEGIN
    CREATE ROLE [db_reporting_exec];
END;
GO

-- Grant Minimal Permissions Required for Reporting
GRANT SELECT ON SCHEMA::dbo TO [db_reporting_exec];
GRANT EXECUTE ON SCHEMA::dbo TO [db_reporting_exec];
GO

-- Map Service Account User to Custom Role
IF NOT EXISTS (SELECT * FROM sys.database_principals WHERE name = 'svc_reporting')
BEGIN
    CREATE USER [svc_reporting] FOR LOGIN [svc_reporting];
END;
GO

ALTER ROLE [db_reporting_exec] ADD MEMBER [svc_reporting];
GO
```

---

### Step 5: Remediating Orphaned Database Users
Devin provides the automated T-SQL script to resolve orphaned users by either remapping their SID to an existing login or dropping them safely:

```sql
USE [SalesDB];
GO

-- Script to Remap Orphaned User to Matching Server Login (If Login Exists)
IF EXISTS (SELECT * FROM sys.server_principals WHERE name = 'SalesUser_Old')
BEGIN
    ALTER USER [SalesUser_Old] WITH LOGIN = [SalesUser_Old];
    PRINT 'Successfully remapped orphaned user [SalesUser_Old] to server login.';
END
ELSE
BEGIN
    -- Drop Orphaned User if Server Login no longer exists
    DROP USER [SalesUser_Old];
    PRINT 'Dropped stale orphaned user [SalesUser_Old].';
END;
GO
```

---

### Step 6: SSMS Verification & Playbook Persistence
1. Execute the remediation script in your staging environment.
2. Verify that application connections using `svc_reporting` can still run reporting queries successfully while being blocked from executing administrative tasks (e.g., `CREATE DATABASE` or `ALTER SERVER CONFIGURATION`).
3. Re-run the security audit queries to verify zero orphaned users and zero unauthorized `sysadmin` memberships.
4. In Devin, select **Save as Playbook** and title the workflow: **"SQL Server Security Audit & Remediation"**.

---

## 6.4 Chapter Summary & Key Takeaways

* **Decoupling Logins & Users:** Understanding the relationship between instance logins and database users is essential for resolving orphaned user accounts.
* **Enforcing Least Privilege:** Replacing blanket `sysadmin` and `db_owner` roles with custom, schema-scoped database roles drastically reduces your security attack surface.
* **Safe Remediation:** Using automated, idempotent scripts to map or clean up stale principals prevents application breakages while satisfying security audits.
* **Audit Preparedness:** Generating structured risk reports and remediation scripts allows DBAs to satisfy compliance checks effortlessly.
* **Standardized Security Controls:** Persisting verified security audit routines as Playbooks ensures consistent security enforcement across the entire enterprise.

---

# Day 7: 🚀 Scale Like a Pro — Large-Scale Schema Migrations, Parallel Devin Agents & Building Team Playbooks for SQL Server DBAs

---
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/8312b16f-a534-49f0-afce-6e487ebca0c6" />



## 7.1 Executive Overview & Core Objectives

Large-scale database migrations—such as deprecating legacy data types (`TEXT`/`IMAGE` to `VARCHAR(MAX)`/`VARBINARY(MAX)`), refactoring hundreds of stored procedures, converting identity columns from `INT` to `BIGINT`, or moving schema objects across environments—are among the most daunting undertakings in database administration. These projects traditionally become "migration death marches": soul-crushing marathons of dependency tracing, repetitive find-and-replace editing, and manual error checking where a single overlooked object can break production applications.

In this final chapter, you will scale your AI database operations to the enterprise level by coordinating parallel Devin AI agents. Rather than executing migrations sequentially or risking manual typos, you will map complex database dependency webs, deploy Hierarchical and Auditable Multi-Agent Systems (HAMS) with specialized Writer and Auditor roles, execute parallel migration workstreams, and compile verified workflows into master team Playbooks.

```
+-----------------------------------+       Dependency Web Mapping         +-----------------------+
|  Legacy Database Schema           | -----------------------------------> |  Lead Devin Coordinator|
|  - 800+ Interconnected Objects    |                                      |  - Dependency Graph   |
|  - Deprecated Types / Legacy Syntax| <----------------------------------- |  - Staged Execution   |
+-----------------------------------+        Parallel Work Allocation      +-----------------------+
                                                                                       |
                                 +-----------------------------------------------------+-----------------------------------------------------+
                                 |                                                     |                                                     |
                                 v                                                     v                                                     v
                   +---------------------------+                         +---------------------------+                         +---------------------------+
                   |  Devin Agent 1 (Writer)   |                         |  Devin Agent 2 (Writer)   |                         |  Devin Agent 3 (Auditor)  |
                   |  - Stored Procedures 1-50 |                         |  - Stored Procedures 51-100|                         |  - Safety Verification    |
                   |  - T-SQL Modernization    |                         |  - Views & Functions      |                         |  - Rollback Validation    |
                   +---------------------------+                         +---------------------------+                         +---------------------------+
                                 |                                                     |                                                     |
                                 +-----------------------------------------------------+-----------------------------------------------------+
                                                                                       |
                                                                                       v
+-----------------------------------+       Consolidated Enterprise Output  +-----------------------+
|  Staging-Verified Target Estate   | <------------------------------------ | Enterprise Production |
|  - Zero-Downtime Rollback Script  |                                       | - 5x Migration Speedup|
|  - Master Playbook: Object Mig    |                                       | - Auditable Chain     |
|  - Knowledge Note Saved           |                                       | - Silent Pagers       |
+-----------------------------------+                                       +-----------------------+
```

### Chapter Learning Objectives:
* **Master Enterprise Object Migration:** Execute large-scale database schema and code modernizations across hundreds of interconnected database objects.
* **Map Complex Dependency Webs:** Trace object relationships (`sys.sql_expression_dependencies`) automatically to ensure change orders execute in correct topological sequence.
* **Deploy Parallel AI Multi-Agent Workstreams:** Orchestrate multiple concurrent Devin sessions to refactor independent object groups simultaneously.
* **Implement Hierarchical and Auditable Multi-Agent Systems (HAMS):** Establish strict Writer (builder) and Auditor (watchdog) agent roles governed by enterprise policy rules.
* **Compile Master Reusable Playbooks:** Save verified multi-agent migration patterns into institutional team Playbooks, empowering the entire engineering organization to execute enterprise migrations.

---

## 7.2 Architecture & Core Concepts (Theory & Plan)

### 1. Dependency Webs & Topological Execution Ordering
Database code objects rarely exist in isolation . Stored procedures depend on views, views depend on user-defined functions and tables, and triggers depend on table DDL. Attempting to modify or recompile a database object without updating its underlying dependencies causes compilation errors or runtime failures. Devin traces the dependency graph—mapping inter-object relationships like mycelium across a forest floor—to establish a strictly ordered, staged deployment sequence.

### 2. Hierarchical and Auditable Multi-Agent Systems (HAMS)
Operating autonomous AI agents at enterprise scale requires strict governance rather than unconstrained permissions. The HAMS framework divides operational responsibilities into discrete, specialized agent roles:
* **Writer Agents (Builders):** Dedicated agents equipped with staged write access in development/staging environments. They generate refactored T-SQL code, create unit-test verification scripts, and build rollback routines.
* **Auditor Agents (Watchdog Owls):** Strictly read-only agents that evaluate Writer outputs against corporate policy guidelines (e.g., prohibiting unindexed `DROP` statements, enforcing online index rebuilds, and ensuring schema changes match naming conventions).
* **Chain of Thought Audit Trails:** Every decision, query transformation, and hint selection is logged sequentially, providing complete traceability for enterprise compliance.

### 3. Enterprise Real-World Impact: The Itaú Case Study
Large-scale multi-agent execution is proven in enterprise production environments. Major institutions—such as Itaú Bank—utilized Devin’s multi-agent refactoring workflow to migrate over 800 SQL Server database objects 5 times faster than traditional manual engineering approaches, eliminating human syntax errors and reducing cutover risk to zero.

### The 4-Stage Migration Execution Plan:
1. **Define Scope & Audit Dependencies:** Inventory target objects, trace dependency chains using system views, and group objects into independent execution batches.
2. **Orchestrate Parallel Writer/Auditor Agents:** Launch 2 to 3 concurrent Devin worker sessions to refactor code batches simultaneously while an Auditor agent validates security and policy compliance.
3. **Generate Staging Deployments & Rollback Scripts:** Consolidate agent outputs into staged migration deployment files equipped with automated rollback guardrails.
4. **Validation & Master Playbook Persistence:** Execute cutover validation in staging, confirm 100% functional parity, and save the master workflow as the **"SQL Server Object Migration"** Playbook.

---

## 7.3 Hands-On Implementation Lab (Hot Implementation)

Follow these step-by-step lab instructions to execute a multi-agent parallel migration and compile your master team Playbook.

### Step 1: Ingesting Target Scope & Mapping Dependencies via T-SQL
Execute the following query in SQL Server Management Studio (SSMS) to map all dependencies for a batch of legacy stored procedures targeted for deprecation cleanup (converting deprecated `TEXT`/`NTEXT` data types to `VARCHAR(MAX)`/`NVARCHAR(MAX)`):

```sql
-- Trace Dependency Graph for Target Objects
SELECT 
    OBJECT_NAME(referencing_id) AS [Referencing_Object],
    o.type_desc AS [Referencing_Type],
    referenced_entity_name AS [Referenced_Object],
    o_ref.type_desc AS [Referenced_Type]
FROM sys.sql_expression_dependencies sed
INNER JOIN sys.objects o ON sed.referencing_id = o.object_id
LEFT JOIN sys.objects o_ref ON sed.referenced_id = o_ref.object_id
WHERE referenced_entity_name IN (
    SELECT name FROM sys.tables WHERE EXISTS (
        SELECT 1 FROM sys.columns c 
        WHERE c.object_id = tables.object_id 
          AND c.system_type_id IN (35, 99) -- TEXT, NTEXT
    )
)
ORDER BY [Referenced_Object], [Referencing_Object];
GO
```

---

### Step 2: Orchestrating Parallel Devin Sessions (Master Coordinator Prompt)
In your primary Devin workspace, initiate the Master Coordinator prompt to define the migration architecture and divide the workload into parallel worker batches:

> **Prompt:** *"We are executing a large-scale database modernization across 50 stored procedures to replace all deprecated `TEXT` and `NTEXT` parameters with `VARCHAR(MAX)` and `NVARCHAR(MAX)`. 
> Requirements:
> 1. Parse the provided dependency mapping and group the 50 objects into 3 independent workstream batches.
> 2. Establish a HAMS workflow: Writer agents generate modern set-based T-SQL, while an Auditor agent enforces enterprise rules (!sqlserver-core).
> 3. Generate a staged cutover script (`01_Schema_Changes.sql`, `02_Code_Refactor.sql`) and a comprehensive rollback script (`09_Rollback.sql`)."*

---

### Step 3: Executing Parallel Agent Workstreams
Launch 2 parallel Devin worker sessions (`Agent-Alpha` and `Agent-Beta`) to process Batch 1 and Batch 2 concurrently:

#### Prompt for Worker Agent-Alpha (Batch 1: Procedures 1–25):
> **Prompt:** *"You are Writer Agent Alpha. Modernize Stored Procedures 1 through 25 in Batch 1. Replace `TEXT`/`NTEXT` data types with `VARCHAR(MAX)`/`NVARCHAR(MAX)`, refactor local cursors into set-based CTEs, and include `TRY...CATCH` error handling. Provide unit-test verification queries for each object."*

#### Prompt for Worker Agent-Beta (Batch 2: Procedures 26–50):
> **Prompt:** *"You are Writer Agent Beta. Modernize Stored Procedures 26 through 50 in Batch 2. Replace `TEXT`/`NTEXT` data types with `VARCHAR(MAX)`/`NVARCHAR(MAX)`, make all `WHERE` clauses SARGable, and include `TRY...CATCH` error handling. Provide unit-test verification queries for each object."*

---

### Step 4: Auditor Agent Policy Review & Consolidated Output
The Auditor Agent session reviews the consolidated T-SQL output generated by `Agent-Alpha` and `Agent-Beta`, verifying that no forbidden commands were introduced:

```sql
-- Auditor Agent Policy Verification Check Passed:
-- [CHECK 1] No DROP DATABASE or TRUNCATE commands detected.
-- [CHECK 2] All modified stored procedures contain SET NOCOUNT ON and TRY...CATCH handling.
-- [CHECK 3] All schema alterations match corporate PascalCase naming conventions.

-- Consolidated Staged Migration Deployment Script (02_Code_Refactor.sql)
CREATE OR ALTER PROCEDURE dbo.usp_ProcessCustomerNotes_Modern
    @CustomerID INT,
    @NoteContent VARCHAR(MAX) -- Replaced deprecated TEXT with VARCHAR(MAX)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        -- Modern set-based insert/update
        UPDATE dbo.CustomerNotes
        SET NoteText = @NoteContent,
            LastUpdated = GETDATE()
        WHERE CustomerID = @CustomerID;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
        THROW;
    END CATCH;
END;
GO
```

---

### Step 5: Generating Automated Zero-Downtime Rollback Script
Devin automatically generates the matching rollback script (`09_Rollback.sql`) to restore original definitions if staging tests fail:

```sql
-- Automated Rollback Script (09_Rollback.sql)
-- Restores original procedure definitions from pre-migration backup metadata
CREATE OR ALTER PROCEDURE dbo.usp_ProcessCustomerNotes_Modern
    @CustomerID INT,
    @NoteContent TEXT -- Reverted to original signature for rollback safety
AS
BEGIN
    SET NOCOUNT ON;
    UPDATE dbo.CustomerNotes
    SET NoteText = @NoteContent
    WHERE CustomerID = @CustomerID;
END;
GO
```

---

### Step 6: SSMS Parity Verification & Master Playbook Persistence
1. Deploy the consolidated migration scripts (`01_Schema_Changes.sql` and `02_Code_Refactor.sql`) to your staging environment.
2. Run automated verification queries to confirm 100% data and logic parity across all 50 modernized procedures.
3. In Devin, select **Save as Playbook** and title the consolidated master workflow: **"SQL Server Object Migration"**.
4. Update your team Knowledge Note (`!sqlserver-core`) to record the completed migration baseline.

---

## 7.4 Chapter Summary & Key Takeaways

* **Scaling Database AI Operations:** Leveraging parallel Devin agents enables DBAs to execute large-scale object migrations 5 times faster than traditional manual methods.
* **Dependency Mapping First:** Tracing object relationships prior to code generation guarantees that cutover scripts execute in flawless topological order without runtime compilation failures.
* **Enterprise Governance via HAMS:** Separating responsibilities into Writer and Auditor agent roles ensures all generated code satisfies corporate safety policies and security guidelines.
* **Zero-Downtime Safety:** Always pairing migration cutover scripts with automated rollback routines provides complete operational confidence during production deployments.
* **Institutional Playbook Scaling:** Persisting complex multi-agent migration workflows into master Playbooks transforms individual AI wins into permanent organizational capabilities.

---

# Chapter 8: 🏆 The Golden Era of the AI-Empowered DBA — Retrospective, ROI & The Future of Database Engineering

---

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/478081d9-27d1-418b-b5a2-0db4c9a6ca0a" />


## 8.1 Executive Overview & The Mindset Shift

The integration of autonomous AI software engineers into database administration marks the end of an era defined by reactive, late-night firefighting. For decades, database administrators (DBAs) were forced to operate as human mechanics—woken up at all hours by vibrating pagers, manually untangling 2,000-line legacy scripts, and panic-flailing during system slowdowns.

By adopting autonomous AI agents like Devin, database engineering undergoes a fundamental paradigm shift: moving from simple text-autocomplete "copilots" to fully autonomous digital teammates that operate in sandboxed environments. Instead of spending entire afternoons writing dynamic XML parsers or clicking through dozens of servers individually, DBAs transition into strategic system architects. The AI agent handles the patient, repetitive, leaf-sorting labor—running diagnostics, testing recovery pipelines, and refactoring code—while human expertise sets the operational boundaries, reviews the generated outputs, and drives high-level infrastructure design.

```
+-----------------------------------------------------------------------------------+
|                            THE DBA MINDSET TRANSFORMATION                          |
+-----------------------------------------------------------------------------------+
|       TRADITIONAL "FIREFIGHTER" DBA         |         MODERN "AI ARCHITECT" DBA        |
+---------------------------------------------+-------------------------------------+
| • Reactive 2 AM pager alarms            | • Proactive, silent monitoring|
| • Manual "Click-Ops" across servers   | • Automated fleet-wide scripts |
| • Row-by-row cursor processing (RBAR)  | • High-performance set-based CTEs|
| • Blind panic during query slowdowns   | • Scientific wait stat analysis |
| • "Hope the backup holds" DR mindset | • Verified, self-healing pipelines|
+-----------------------------------------------------------------------------------+
```

---

## 8.2 The 7-Day Transformation Retrospective & Measurable ROI

Across the 7-day implementation roadmap, we established a complete, production-ready framework for AI-driven database administration. Each phase introduced targeted capabilities that eliminate operational friction and automate high-effort tasks:

| Day | Core Focus & Discipline | Key Technical Output | Measurable Business Impact |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Secure Connection & Onboarding** | `devin_ro` login, MCP Bridge, `!sqlserver-core` Knowledge | Least-privilege discovery; zero risk to production data. |
| **Day 2** | **T-SQL Refactoring & Code Review** | Set-based CTE rewrites, SARGable predicates, `TRY/CATCH` | Eliminates cursor loops; modernizes legacy code in seconds. |
| **Day 3** | **Performance Diagnostics** | Wait stat analysis, deadlock parsing, index recommendations | Resolves blocking chains and query slowdowns systematically. |
| **Day 4** | **PowerShell & Fleet Automation** | `dbatools` CMS scripts, backup SLA audits, email summaries | Replaces hours of manual checks with 2-second fleet audits. |
| **Day 5** | **Always On & Disaster Recovery** | AG topology maps, step-by-step failover runbooks | Guarantees RPO/RTO compliance with zero-data-loss safety. |
| **Day 6** | **Security & Compliance** | Least-privilege RBAC scripts, orphaned user cleanup | Eliminates permission bloat; passes security audits easily. |
| **Day 7** | **Parallel Agents & Migrations** | Multi-agent HAMS orchestration, master team Playbooks | **5x faster migrations** across 800+ database objects. |

### Quantifiable Return on Investment (ROI):
* **3x to 12x Velocity Improvement:** DBAs implementing AI-assisted workflows report productivity gains ranging from 3x to 12x on routine administrative, diagnostic, and scripting tasks.
* **Enterprise Migration Acceleration:** As demonstrated in real-world enterprise deployments (such as Itaú Bank), multi-agent Devin workflows can migrate over 800 database objects 5 times faster than traditional manual engineering.
* **Drastic Reduction in Mean-Time-To-Resolution (MTTR):** Diagnostic snapshots from `sp_WhoIsActive` and execution plan XML are analyzed in seconds, pinpointing implicit conversions and missing indexes instantly.
* **Quality of Life & Career Evolution:** Eliminating repetitive "click-ops" and late-night emergency interventions allows database professionals to reclaim their weekends, focus on high-value data architecture, and enjoy their morning coffee in peace.

---

## 8.3 The Golden Rule & Governance (The HAMS Framework)

While autonomous AI agents possess extraordinary processing speed and analytical depth, database administration requires strict adherence to corporate governance. An unconstrained AI agent executing unvetted DDL statements on production databases represents an unacceptable risk.

> 🔑 **The Golden Rule of AI Database Administration:**  
> *The AI agent is your tireless co-pilot, but **YOU are the captain**. Autonomous systems perform the heavy labor, but human judgment, contextual awareness, and final review remain non-negotiable.*

```
                     +-------------------------------------------------+
                     |           ENTERPRISE GOVERNANCE BOARD           |
                     |           (Human DBA / Lead Architect)          |
                     +-------------------------------------------------+
                                              |
                                              | Enforces House Rules (!sqlserver-core)
                                              v
      +-------------------------------------------------------------------------------+
      |             HIERARCHICAL AND AUDITABLE MULTI-AGENT SYSTEM (HAMS)              |
      +-------------------------------------------------------------------------------+
      |                                                                               |
      |   +-------------------------------+       +-------------------------------+   |
      |   |        WRITER AGENTS          |       |        AUDITOR AGENTS         |   |
      |   |       (The Builders)          |       |      (The Watchdog Owls)      |   |
      |   |                               |       |                               |   |
      |   | • Generates set-based T-SQL   | ----> | • Read-only inspection   |   |
      |   | • Builds PowerShell scripts   |       | • Verifies policy safety |   |
      |   | • Creates unit tests |       | • Blocks DROP/TRUNCATE   |   |
      |   +-------------------------------+       +-------------------------------+   |
      |                                                                               |
      +-------------------------------------------------------------------------------+
                                              |
                                              v
                     +-------------------------------------------------+
                     |            CHAIN OF THOUGHT AUDIT LOG           |
                     |  (Complete Traceability & Decision History) |
                     +-------------------------------------------------+
```

To maintain complete security and operational safety, enterprise deployments rely on **Hierarchical and Auditable Multi-Agent Systems (HAMS)**:
1. **Writer Agents (The Builders):** Equipped with sandboxed, development-level permissions, Writer agents generate refactored T-SQL code, build PowerShell scripts, and write verification tests.
2. **Auditor Agents (The Watchdog Owls):** Operating under strict read-only access, Auditor agents evaluate all generated scripts against corporate safety policies—verifying that no forbidden commands (`DROP DATABASE`, `TRUNCATE`) exist and that index maintenance conforms to approved windows.
3. **Chain of Thought Audit Logs:** Every query transformation, index recommendation, and execution plan analysis is recorded sequentially, establishing complete auditability for compliance teams.
4. **Least-Privilege Scoping:** All AI database interactions execute through dedicated, scoped credentials (`devin_ro`), ensuring the agent can never modify production state without explicit human approval and deployment.

---

## 8.4 The Future Outlook for AI-Driven Database Engineering

As database estates expand in volume, complexity, and distribution, the traditional model of manual database administration will continue to fade. The future of database engineering belongs to self-healing environments, continuous AI observability, and institutional Playbook ecosystems.

By establishing Database Knowledge bases (`!sqlserver-core`) and capturing verified AI workflows into team Playbooks, organizations digitize their institutional memory. When senior DBAs solve complex performance regressions or build disaster recovery pipelines, those solutions are preserved as executable templates that junior team members can run safely.

Let the AI agents handle the heavy lifting—the dam-building, the leaf-sorting, and the long, patient observation of wait statistics. Reclaim the best parts of your workday, lead your organization's data strategy, and step into the future of AI-powered database engineering.

*May your pagers stay silent and your coffee stay hot!*

---

# 📚 APPENDIX: Master References, Prompts & Configuration Guides

---

## Appendix A: Master Prompt Cheat Sheet & Macro Reference

This appendix provides ready-to-use Knowledge Note templates and master prompts across all 7 days of the tutorial series.

### 1. Master Knowledge Note Template (`!sqlserver-core`)
Copy and save this macro in your Devin workspace to establish persistent institutional rules:

```markdown
# !sqlserver-core: Enterprise Database House Rules

## Server Fleet & AG Topology
- Primary Production Cluster: SQLPROD-AG01.corp.internal
- Secondary Replica Cluster: SQLPROD-AG02.corp.internal
- Availability Group Name: AG_CoreData (Listener: ag-core-listener:1433)
- Central Management Server (CMS): SQLMGMT01\CMS_GROUP (Group: ProductionServers)

## Corporate Naming & Coding Standards
- Stored Procedures: usp_<Module>_<Action>
- Tables: Singular PascalCase (e.g., CustomerOrder)
- Indexes: IX_<TableName>_<ColumnNames> (Include PAGE compression)

## Strict Operational Boundaries
- READ-ONLY DISCOVERY: Always use devin_ro credentials for exploration.
- FORBIDDEN COMMANDS: Never issue DROP DATABASE, TRUNCATE TABLE, or ALTER AUTHORIZATION.
- PRODUCTION SAFETY: All schema edits must be generated as staging-verified scripts for human review.
```

---

### 2. Master Prompts for Days 1 through 7

```
+----------------------------------------------------------------------------------------------------+
|                                    MASTER PROMPT CHEAT SHEET                                       |
+----------------------------------------------------------------------------------------------------+
| DAY 1: SECURE DISCOVERY                                                                       |
| "List all databases, schemas, and top 10 largest tables by size on the connected SQL Server        |
| instance. Format output as a markdown table listing Total Rows, Data Size (MB), and Index Size."   |
+----------------------------------------------------------------------------------------------------+
| DAY 2: T-SQL REFACTORING                                                                      |
| "Explain this stored procedure in plain English. Identify anti-patterns (cursors, non-SARGable     |
| predicates). Rewrite it as pure set-based T-SQL using CTEs, add parameter sniffing protection      |
| (local variables or OPTION RECOMPILE), wrap in TRY/CATCH error handling, and provide unit tests."  |
+----------------------------------------------------------------------------------------------------+
| DAY 3: PERFORMANCE DIAGNOSTICS                                                                |
| "Analyze this sp_WhoIsActive snapshot and execution plan XML. Identify top waits, blocking chains, |
| and implicit conversions (CONVERT_IMPLICIT). Propose rewritten queries and CREATE INDEX DDL."     |
+----------------------------------------------------------------------------------------------------+
| DAY 4: POWERSHELL FLEET HEALTH                                                                |
| "Write a production PowerShell script using dbatools that audits backup SLA compliance across       |
| CMS group 'ProductionServers'. Flag Full backups > 24h or Log backups > 1h. Output CSV and HTML    |
| email summary. Include try/catch error handling and -WhatIf support."                              |
+----------------------------------------------------------------------------------------------------+
| DAY 5: ALWAYS ON FAILOVER RUNBOOK                                                             |
| "Query HADR DMVs to list AG replicas, sync states, and hardened LSNs. Generate a markdown topology |
| diagram and a step-by-step manual failover runbook with pre-checks, T-SQL, and post-verifications."|
+----------------------------------------------------------------------------------------------------+
| DAY 6: SECURITY & LEAST PRIVILEGE                                                             |
| "List all logins with sysadmin/db_owner rights and identify orphaned users. Generate a T-SQL       |
| remediation script to create custom scoped database roles and remap or drop orphaned users."       |
+----------------------------------------------------------------------------------------------------+
| DAY 7: PARALLEL MIGRATION & PLAYBOOK                                                          |
| "Plan a migration for these 50 stored procedures to replace deprecated TEXT/NTEXT with             |
| VARCHAR(MAX)/NVARCHAR(MAX). Map dependencies, execute parallel workstreams, generate staged       |
| deployment scripts with rollback plans, and save as Playbook 'SQL Server Object Migration'."      |
+----------------------------------------------------------------------------------------------------+
```

---

## Appendix B: Model Context Protocol (MCP) Configuration Reference

### 1. SQL Server `devin_ro` Provisioning Script
Run this script in SQL Server Management Studio (SSMS) to create the dedicated least-privilege login for Devin AI:

```sql
-- Create dedicated read-only login
CREATE LOGIN [devin_ro] WITH PASSWORD = N'SecurePassword123!', CHECK_EXPIRATION = OFF;
GO

-- Grant server state visibility for DMV diagnostics
GRANT VIEW SERVER STATE TO [devin_ro];
GO

-- Map login to target database with read-only rights
USE [SalesDB];
GO
CREATE USER [devin_ro] FOR LOGIN [devin_ro];
GO
ALTER ROLE [db_datareader] ADD MEMBER [devin_ro];
GO
```

### 2. Sample Devin `mcp.json` Configuration
When connecting Devin to SQL Server via the MCP Marketplace or local configuration file, use the following schema:

```json
{
  "mcpServers": {
    "sql-server": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sqlserver"
      ],
      "env": {
        "SQL_SERVER_HOST": "SQLPROD-AG01.corp.internal",
        "SQL_SERVER_PORT": "1433",
        "SQL_SERVER_DATABASE": "SalesDB",
        "SQL_SERVER_USER": "devin_ro",
        "SQL_SERVER_PASSWORD": "SecurePassword123!",
        "SQL_SERVER_ENCRYPT": "true",
        "SQL_SERVER_TRUST_CERTIFICATE": "true"
      }
    }
  }
}
```

---

## Appendix C: Essential `dbatools` & T-SQL DMV Diagnostic Quick Reference

### 1. Essential Dynamic Management Views (DMVs)

```sql
-- 1. Identify Top 5 High-CPU Queries from Plan Cache
SELECT TOP 5
    qs.execution_count,
    qs.total_worker_time / qs.execution_count AS avg_cpu_time,
    qs.total_elapsed_time / qs.execution_count AS avg_duration,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1, 
        ((CASE qs.statement_end_offset WHEN -1 THEN DATALENGTH(st.text) ELSE qs.statement_end_offset END - qs.statement_start_offset)/2) + 1) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY qs.total_worker_time DESC;

-- 2. Inspect Always On AG Synchronization Lag
SELECT 
    ar.replica_server_name,
    drs.synchronization_state_desc,
    drs.log_send_queue_size AS log_send_queue_kb,
    drs.redo_queue_size AS redo_queue_kb,
    drs.last_hardened_lsn
FROM sys.dm_hadr_database_replica_states drs
JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id;
```

### 2. Essential `dbatools` PowerShell Cmdlets

```powershell
# 1. Fetch all registered instances from CMS
Get-DbaRegisteredServer -SqlInstance "SQLMGMT01" -Group "ProductionServers"

# 2. Audit Backup History across Instance Fleet
Get-DbaDbBackupHistory -SqlInstance "SQLPROD-AG01" -Since (Get-Date).AddDays(-1)

# 3. Inspect Availability Group Replicas
Get-DbaAgReplica -SqlInstance "SQLPROD-AG01" -AvailabilityGroup "AG_CoreData"

# 4. Perform Safe Planned AG Failover
Invoke-DbaAgFailover -SqlInstance "SQLPROD-AG02" -AvailabilityGroup "AG_CoreData" -WhatIf
```

---

## Appendix D: Glossary of AI Agent & SQL Server DBA Terminology

* **Agentic Software Engineer:** An autonomous AI worker capable of executing multi-step complex tasks, using CLI environments, debugging code, testing solutions, and reporting outcomes independently (e.g., Devin).
* **Model Context Protocol (MCP):** An open standard protocol that connects AI models to external tools, databases, APIs, and file systems safely.
* **Hierarchical and Auditable Multi-Agent System (HAMS):** A governed AI architecture utilizing specialized Writer and Auditor agents to ensure code generation satisfies corporate security and operational rules.
* **Knowledge Note (`!sqlserver-core`):** Persistent documentation stored in the AI workspace containing house rules, cluster topologies, and coding standards that the agent reads before executing tasks.
* **Playbook:** A saved, reusable AI workflow template created from a successful session, allowing team members to execute complex tasks consistently.
* **SARGable (Search Argument Able):** A property of a query predicate that allows the SQL Server Query Optimizer to use index seek operations rather than full table scans.
* **RBAR (Row-By-Agonizing-Row):** A database anti-pattern where data is processed one row at a time (e.g., using cursors or loops) instead of using high-performance set-based operations.
* **Parameter Sniffing:** A performance issue where SQL Server caches an execution plan compiled for a specific parameter value that performs poorly for other values.
* **Least Privilege:** A security framework where users and AI logins (`devin_ro`) are granted only the minimum permissions necessary to perform their required duties.
* **Availability Group Listener:** A virtual network name and IP address that routes application traffic to the active primary or read-only secondary replicas in an Always On AG cluster.
