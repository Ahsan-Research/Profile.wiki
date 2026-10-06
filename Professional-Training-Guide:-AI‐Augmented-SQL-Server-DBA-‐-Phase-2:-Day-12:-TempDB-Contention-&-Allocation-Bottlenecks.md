# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 2: Day 12: TempDB Contention & Allocation Bottlenecks

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Days 1-11, solid understanding of temporary tables (`#table`) vs table variables (`@table`).
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

## 📋 Module & Learning Objectives

**Module Objective:** Equip DBAs to diagnose and remediate instance-wide TempDB bottlenecks (PFS/GAM contention and sort spills) by using AI to analyze complex DMV output and automatically generate memory-optimized mitigation scripts.

By the end of this module, you will be able to:

1. **Articulate** the physical architecture of TempDB allocation pages (PFS, GAM, SGAM) and why rapid temporary object creation causes system-wide latch contention.
2. **Construct** diagnostic queries against `sys.dm_os_waiting_tasks` and `sys.dm_db_task_space_usage` to capture TempDB resource hogs in real-time.
3. **Diagnose** cryptic wait resource codes (e.g., `2:1:1`, `2:1:3`) by feeding DMV data into Copilot for instant translation.
4. **Enforce** best practices by prompting AI to refactor disk-bound `#temp` tables into Memory-Optimized temp tables or inline table variables.
5. **Validate** the reduction in `PAGEIOLATCH_UP` and `PAGELATCH_EX` waits following the deployment of AI-suggested TempDB optimizations.

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Azure Data Studio (v1.48+) or SSMS v19+ |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **SQL Server Engine** | SQL Server 2019+ (Required for Memory-Optimized TempDB metadata features) |
| **Network** | Outbound HTTPS to `api.github.com` |
| **OS** | Windows, macOS, or Linux |

> 🇪🇺 **European Compliance Callout (GDPR):** When using `sys.dm_exec_sql_text` to find which queries are hogging TempDB, the raw T-SQL text will be exposed. If a user is performing a massive `ORDER BY` on customer data causing a TempDB spill, the literal PII values may be in the query text. Always scrub `sql_text` before pasting into Copilot Chat.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** TempDB is a shared instance-level resource. A bad query from an ad-hoc reporting user can crash TempDB, bringing down a SOX-compliant financial application running on the same instance. Resolving TempDB contention is a critical availability control.

## 📖 Section 1: Theory – The TempDB Bottleneck

Welcome back, everyone. Today we are talking about the public restroom of SQL Server: **TempDB**. Everyone uses it, no one cleans up after themselves, and there is always a line for the door.

When you create a temporary table (`#MyTempTable`), SQL Server must allocate pages on disk. It checks the PFS (Page Free Space) page, the GAM (Global Allocation Map), and the SGAM (Shared Global Allocation Map). 

If you have 500 concurrent connections all creating and dropping `#temp` tables thousands of times a second, they all have to update page `2:1:1` (Database 2, File 1, Page 1). This is a physical hotspot on disk. 

```text
┌─────────────────────────────────────────────────────────────┐
│ PFS / GAM LATCH CONTENTION (The TempDB Funnel)              │
│                                                             │
│ SPID 55 (Create #T) ──┐                                     │
│ SPID 56 (Create #T) ──┼─▶ [ LATCH WAIT: PAGELATCH_EX ]      │
│ SPID 57 (Drop #T)   ──┤     File: 2:1:1 (PFS Page)          │
│ SPID 58 (Create #T) ──┘                                     │
│                                                             │
│ Result: The CPUs are idle, but the application is frozen    │
│ because everyone is waiting in line to write to one page.   │
└─────────────────────────────────────────────────────────────┘
```

> 🎙 **Instructor Field Note:** I once got a Sev-1 call at 3 AM. The entire production database was unresponsive. CPU was at 2%, disk IO was low, but no queries were completing. We checked `sys.dm_os_waiting_tasks` and saw 800 sessions waiting on `PAGELATCH_EX` on resource `2:1:3` (the SGAM page). A developer had deployed an ORM update that fired a massive query with a wildly inaccurate `ORDER BY`, causing gigabytes of data to "spill" to TempDB. The allocation bottleneck froze the instance. We killed the SPID and the server instantly recovered. Today, we use AI to identify and fix these before they cause an outage.

## 🎯 Section 2: Copilot Focus – Deciphering DMVs

DMV output is just raw tabular data. Copilot is excellent at interpreting this data, identifying the offending SPID, and writing the T-SQL to mitigate the architectural flaw.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **DMV Translation** | `"Analyze this waiting_tasks output."` | Having Copilot decode what `2:1:1` or `2:1:3` means without Googling it. |
| **Mitigation Scripting** | `"Rewrite this to avoid TempDB spills."` | Generating the exact T-SQL to convert standard `#temp` tables to Memory-Optimized structures. |
| **Diagnostic Gen** | `"Write a DMV query to find TempDB hogs."` | Asking Copilot to write the complex joins between `sys.dm_db_task_space_usage` and `sys.dm_exec_requests`. |

### Enterprise DBA Workspace Organization

```text
TempDB-Tuning-Workspace/
├── Diagnostics/
│   ├── 01_Simulate_Contention.sql <-- The stress test
│   └── 02_Capture_DMVs.sql        <-- AI-generated diagnostic queries
└── Mitigation/
    └── 03_Memory_Optimized_Fix.sql <-- The architectural fix
```

## 🔬 Section 3: LAB 12 – Hands-on Laboratory

Let's generate some pain. We are going to simulate heavy TempDB usage, capture the raw DMV data, feed it to Copilot, and have it generate a modern memory-optimized solution.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Simulate TempDB allocation contention, capture DMV state, and use Copilot to generate a Memory-Optimized table variable rewrite. |
| **Target Instance** | Local Developer Edition (SQL 2019+) |
| **Duration** | 90 Minutes |
| **Deliverables** | Diagnostic DMV script and a refactored T-SQL block using `MEMORY_OPTIMIZED = ON`. |

### Step 1: Prompt AI for the Diagnostic Query

Instead of giving you the diagnostic query, let's ask Copilot to write it. Open Copilot Chat (`Ctrl+Alt+I`) and type:

> *"Acting as a Senior SQL Server DBA, write a diagnostic T-SQL query that joins `sys.dm_db_task_space_usage`, `sys.dm_exec_requests`, and `sys.dm_exec_sql_text`. I need to identify which active SPID is currently consuming the most space (internal_objects_alloc_page_count) in TempDB."*

Copy the resulting query into a new file named `02_Capture_DMVs.sql`.

### Step 2: Simulate TempDB Contention

Open a **new query window** and paste this code. This simulates a poorly written procedure that uses massive temporary tables in a loop. **Do not run it yet.**

```sql
SET NOCOUNT ON;
DECLARE @i INT = 0;

WHILE @i < 10000
BEGIN
    -- Heavy TempDB allocation
    CREATE TABLE #TempHog (ID INT, DummyData CHAR(8000));
    
    INSERT INTO #TempHog (ID, DummyData)
    SELECT TOP 100 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)), 'FILLER'
    FROM sys.all_objects;
    
    DROP TABLE #TempHog;
    SET @i = @i + 1;
END
```

Execute this script. While it is running (it will take a few seconds/minutes depending on your machine), quickly switch to your `02_Capture_DMVs.sql` window and execute the AI-generated diagnostic query.

> 🔍 **Pause & Inspect Checkpoint:** 
> Look at the results of your diagnostic query. 
> 1. Did it capture the SPID running the `WHILE` loop? 
> 2. Look at the `alloc_page_count`. You should see thousands of pages being assigned to that session.
> *Raise your hand if you successfully caught the query red-handed!*

### Step 3: Analyze and Mitigate with Copilot

Highlight the `WHILE` loop script from Step 2. Open Copilot Chat and prompt:

> *"This T-SQL code is causing massive PFS contention in TempDB due to high-frequency creation and dropping of disk-bound temporary tables. Rewrite this script. Replace the #TempHog table with a modern SQL Server Memory-Optimized Table Type (assuming SQL Server 2019+) or an inline table variable to entirely bypass physical TempDB allocation."*

### Step 4: Execute the Mitigation

Copilot will likely suggest creating a User-Defined Table Type with `MEMORY_OPTIMIZED = ON`, or swapping the `#TempHog` for a `@TempHog` table variable. 

Paste the AI's rewritten code into a new window and execute it. 

> 🔍 **Pause & Inspect Checkpoint:**
> Execute the new script. Notice the speed difference. Run your diagnostic DMV query again. The TempDB `alloc_page_count` for this new SPID should be zero (or drastically lower), because memory-optimized temp objects do not write to the physical TempDB data files!

> ⚡ **Lab Micro-Challenge:** SQL Server 2019 introduced a game-changing feature for this exact problem. Ask Copilot Chat: *"What is SQL Server 2019 Memory-Optimized TempDB Metadata? Provide the ALTER SERVER CONFIGURATION command to enable it, and explain how it solves PFS contention without rewriting application code."*

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Dealing with TempDB is dealing with the core of the engine. AI sometimes misses the nuance of instance-level configurations.

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **AI suggests adding data files** | True, adding TempDB data files (up to the # of logical cores) helps PFS contention. But you can't do this via a single query rewrite. | Prompt: *"I cannot change server configuration. Rewrite the T-SQL query itself to avoid TempDB."* |
| **"Memory Optimized Filegroup not found"** | If the AI suggests `MEMORY_OPTIMIZED = ON` for a table variable, your database must have a memory-optimized filegroup. | Prompt Copilot to: *"Provide the prerequisite DDL to add a memory-optimized filegroup to the current database."* |
| **Table Variable Spills** | AI swaps `#table` for `@table`, but table variables don't have column statistics, causing terrible query plans later. | Prompt: *"If the dataset is larger than 100 rows, ensure you include OPTION (RECOMPILE) so the optimizer doesn't guess 1 row for the table variable."* |

## ✅ Section 5: Day 12 Verification Checklist

Check these off before we close out for the day:

- [ ] I successfully used Copilot to write a complex DMV join for TempDB analysis.
- [ ] I simulated a TempDB allocation bottleneck using a rapid `#temp` table loop.
- [ ] I caught the offending session in real-time using my diagnostic script.
- [ ] I used AI to refactor the procedural loop into a Memory-Optimized Table Type or Table Variable.
- [ ] I understand the physical difference between a disk-bound temp table and a memory-optimized one.

## 🔮 What's Next: Day 13 Preview

We have conquered schemas, indexes, deadlocks, and now TempDB. But what if the data itself is the problem? 

In **Day 13: Data Type Optimization & Page Compression**, we will use Copilot to analyze table footprints. We will hunt down bloated `NVARCHAR(MAX)` columns, unnecessary `BIGINT`s, and ask AI to calculate the exact storage savings of applying Row and Page Compression. Bring your largest tables!

---
*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*