# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 2: Day 13: Parameter Sniffing & Query Store Analysis

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1-12, understanding of execution plans and plan caching.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Master the diagnosis and remediation of Parameter Sniffing by leveraging SQL Server Query Store DMVs and Copilot Chat to analyze performance divergence, evaluate mitigation strategies, and safely refactor volatile stored procedures.

By the end of this module, you will be able to:
1. **Articulate** the mechanical difference between a compiled execution plan and runtime execution, and why SQL Server "sniffs" parameters.
2. **Construct** diagnostic queries against `sys.query_store_runtime_stats` to identify queries suffering from extreme execution variance.
3. **Diagnose** parameter sniffing by feeding raw Query Store divergence data and stored procedure definitions into Copilot.
4. **Enforce** the correct architectural mitigation by having AI compare `OPTION (RECOMPILE)`, `OPTIMIZE FOR UNKNOWN`, and Local Variable Masking.
5. **Validate** the applied fix by analyzing the stabilization of logical reads and execution duration within Query Store.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Azure Data Studio (v1.48+) or SSMS v19+ |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **SQL Server Engine** | SQL Server 2016+ or Azure SQL Database (Query Store must be enabled) |
| **Network** | Outbound HTTPS to `api.github.com` |
| **OS** | Windows, macOS, or Linux |

> 🇪🇺 **European Compliance Callout (GDPR):** Query Store tracks the exact parameter values passed during execution (unless explicitly configured otherwise). When extracting data from `sys.query_store_plan` or runtime stats, ensure you do not copy actual user search terms or IDs into the LLM. Replace PII parameter values with generic tokens like `@Param1 = 'HighVolumeCategory'`.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Remediating parameter sniffing often involves forcing plans via Query Store or altering core stored procedures. For SOX-regulated financial databases, these changes must be traceable. Always use Copilot to generate a commented script explaining *why* a specific hint or plan-force was applied, linking it back to the incident ticket.

---

## 📖 Section 1: Theory – The "Runs Fast on My Machine" Syndrome

Welcome back, everyone. Grab your coffee, because today we are tackling the ghost in the machine: **Parameter Sniffing**.

Raise your hand if you have ever heard a developer say: *"The stored procedure takes 10 minutes to run in the application, but when I run it in SSMS with the same parameters, it takes 1 second!"* 

That is parameter sniffing. When a stored procedure is compiled for the very first time, SQL Server looks (sniffs) at the parameters passed to it. It builds an execution plan perfectly tailored to *those specific parameters* and caches it. 

If the first execution is for a customer with 2 records, it caches an Index Seek with a Key Lookup. If the next execution is for a customer with 5 million records, SQL Server blindly reuses that cached plan. The engine attempts 5 million Key Lookups, and your CPUs catch on fire.

```text
┌─────────────────────────────────────────────────────────────┐
│ THE PARAMETER SNIFFING TRAP                                 │
│                                                             │
│ Execution 1: EXEC GetOrders @Cust = 'SmallClient' (5 rows)  │
│ └── Optimizer builds Plan A (Index Seek + Nested Loop)      │
│ └── PLAN A IS CACHED.                                       │
│                                                             │
│ Execution 2: EXEC GetOrders @Cust = 'BigClient' (5M rows)   │
│ └── Optimizer blindly reuses CACHED PLAN A                  │
│ └── Result: 5,000,000 Nested Loop Iterations. (Outage)      │
└─────────────────────────────────────────────────────────────┘
```

> 🎙 **Instructor Field Note:** I once dealt with a logistics database where a route calculation procedure usually took 20 milliseconds. One morning, it started taking 45 seconds, bringing the warehouse to a standstill. Why? Maintenance ran overnight and cleared the plan cache. The very first person to use the system in the morning ran a bizarre, edge-case query that pulled data for an entire continent. SQL Server cached that massive "Scan Everything" plan, and every normal user after them suffered. Query Store is our time machine to catch these divergences.

---

## 🎯 Section 2: Copilot Focus – Query Store Triage

Query Store holds the historical runtime statistics of our queries. By feeding this variance data into Copilot alongside the T-SQL, we can bypass hours of manual plan analysis.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **Divergence Analysis** | Paste DMV output into Chat | "Look at this Query Store output. Why does Plan A have an avg_duration of 10ms and a max_duration of 5000ms?" |
| **Mitigation Comparison** | "Compare RECOMPILE vs Local Variables" | Asking AI to evaluate the tradeoffs of parameter masking versus compile-time CPU hits. |
| **Hint Generation** | "Generate Query Store Hint" | Having Copilot write the `sp_query_store_set_hints` syntax to force a specific behavior. |

### Enterprise DBA Workspace Organization

```text
Param-Sniffing-Workspace/
├── 01_Data_Skew_Setup.sql         <-- The skewed data generator
├── 02_QueryStore_Extract.sql      <-- DMV queries for Copilot
└── 03_AI_Mitigation_Options.sql   <-- Refactored SPs and Hints
```

---

## 🔬 Section 3: LAB 13 – Hands-on Laboratory

Today, we are going to intentionally build a table with heavily skewed data, create a stored procedure, trigger parameter sniffing, and then use Copilot to solve the riddle.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Simulate parameter sniffing, extract the performance divergence, and evaluate mitigation strategies with AI. |
| **Target Instance** | Local Developer Edition (SQL 2016+) with Query Store Enabled. |
| **Duration** | 90 Minutes |
| **Deliverables** | A detailed AI comparison of fixes and a remediated stored procedure. |

### Step 1: Create the Skewed Data & Procedure

In a new query window, execute this script to build our skewed table and enable Query Store.

```sql
ALTER DATABASE CURRENT SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE);
GO

CREATE TABLE dbo.Transactions_Skewed (
    TxID INT IDENTITY(1,1) PRIMARY KEY,
    TenantID INT NOT NULL,
    Amount DECIMAL(10,2) NOT NULL,
    Filler CHAR(100) DEFAULT 'X'
);
GO
CREATE NONCLUSTERED INDEX IX_Tenant ON dbo.Transactions_Skewed(TenantID);
GO

-- Insert 1 "Rare" record (Tenant 1)
INSERT INTO dbo.Transactions_Skewed (TenantID, Amount) VALUES (1, 100.00);

-- Insert 99,999 "Common" records (Tenant 99)
WITH CTE AS (SELECT TOP 99999 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS n FROM sys.all_objects a CROSS JOIN sys.all_objects b CROSS JOIN sys.all_objects c)
INSERT INTO dbo.Transactions_Skewed (TenantID, Amount) SELECT 99, 50.00 FROM CTE;
GO

CREATE OR ALTER PROCEDURE dbo.usp_GetTenantTransactions
    @TenantID INT
AS
BEGIN
    SELECT TxID, TenantID, Amount, Filler 
    FROM dbo.Transactions_Skewed 
    WHERE TenantID = @TenantID;
END;
GO
```

### Step 2: Simulate the Sniffing

Run the following block. We clear the cache, run it for the "Rare" tenant (caching a Seek), and then run it for the "Common" tenant (forcing a terrible plan).

```sql
-- Clear procedure cache to force a fresh compile
DBCC FREEPROCCACHE;
GO

SET STATISTICS IO ON;
-- Execution 1: Sniffs Tenant 1 (1 row). Caches a perfect Seek + Key Lookup.
EXEC dbo.usp_GetTenantTransactions @TenantID = 1;

-- Execution 2: Uses the cached plan for Tenant 99 (99,999 rows).
-- It will perform 99,999 Key Lookups instead of a simple Clustered Index Scan!
EXEC dbo.usp_GetTenantTransactions @TenantID = 99;
SET STATISTICS IO OFF;
```

> 🔍 **Pause & Inspect Checkpoint:** 
> Look at your Messages tab. The first execution had maybe 3-5 logical reads. The second execution likely had **over 100,000 logical reads**! You have successfully reproduced Parameter Sniffing.

### Step 3: Extract the Diagnostic Data

Let's pretend we found this in Query Store. We have a procedure that sometimes reads 3 pages, and sometimes reads 100,000. 

Highlight the `CREATE OR ALTER PROCEDURE` code from Step 1. Open Copilot Chat.

### Step 4: Prompt Copilot for Triage

Type the following prompt into Copilot Chat:

> *"Acting as a Senior Database Performance Tuner, review the T-SQL stored procedure in my #selection. According to Query Store runtime stats, this procedure suffers from severe Parameter Sniffing due to skewed data distribution (TenantID 1 has 1 row, TenantID 99 has 99,000 rows). Compare the architectural tradeoffs of fixing this using: 1) OPTION (RECOMPILE), 2) OPTIMIZE FOR UNKNOWN, and 3) Local Variable Reassignment (Parameter Masking). Recommend the best approach for a high-frequency OLTP environment."*

### Step 5: Evaluate the AI's Response

Read the AI's comparison carefully. 
*   **RECOMPILE:** Perfect plans every time, but burns CPU compiling the plan on every single execution. Bad for high-frequency OLTP.
*   **OPTIMIZE FOR UNKNOWN:** Uses statistical averages. Good compromise, but might yield a mediocre plan for *everyone*.
*   **Local Variables:** Hides the parameter from the optimizer at compile time, forcing it to use density vectors (similar to UNKNOWN).

> ⚡ **Lab Micro-Challenge:** Copilot likely recommended `OPTIMIZE FOR UNKNOWN` or `OPTIMIZE FOR (@TenantID = 99)` as the safest OLTP bet. Ask Copilot: *"Rewrite the stored procedure using the OPTIMIZE FOR UNKNOWN query hint."* Deploy the AI's rewritten procedure, clear the cache, and re-run the tests from Step 2. Notice how the execution plan stabilizes into a Scan for *both*, eliminating the 100,000-read disaster.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Fixing parameter sniffing is an art. Don't let AI use a sledgehammer when a scalpel is needed.

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **AI suggests `OPTION (RECOMPILE)` everywhere** | LLMs know this solves sniffing, but they ignore the CPU compilation tax. | Challenge the AI: *"This proc executes 500 times a second. Recompile will cause CPU starvation. Suggest an alternative."* |
| **Local Variables kill Cardinality Estimates** | Masking parameters (`DECLARE @LocalID = @ParamID`) blinds the optimizer, causing it to guess row counts. | Prompt AI: *"Explain the impact of local variable masking on Cardinality Estimation in SQL Server 2014+."* |
| **Query Store Plan Forcing Fails** | You try to force Plan A, but the schema changed, making the plan invalid. | Ensure your prompt includes: *"Check if the forced plan is still valid after the recent index changes."* |

---

## ✅ Section 5: Day 13 Verification Checklist

Verify your mastery of parameter sniffing:
- [ ] I successfully generated a dataset with heavy cardinality skew.
- [ ] I demonstrated parameter sniffing by caching an inappropriate execution plan.
- [ ] I observed the massive logical read inflation (`STATISTICS IO`) caused by the bad plan.
- [ ] I utilized Copilot to contrast three different parameter sniffing mitigation techniques.
- [ ] I successfully applied a Query Hint (`OPTIMIZE FOR` or `RECOMPILE`) generated by AI to stabilize the execution.

---

## 🔮 What's Next: Day 14 Preview

We have optimized the queries, fixed the deadlocks, and tamed the optimizer. But how do we deploy all this code safely?

In **Day 14: Infrastructure as Code (IaC) & Database Migrations**, we will use Copilot to bridge the gap between DBAs and DevOps. You will learn how to generate `dbatools` PowerShell scripts, automate schema deployments, and write YAML pipelines to take our optimized code from Dev, to Staging, and safely into Production.

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*