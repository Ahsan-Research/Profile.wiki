# TOP 50 SQL Server Performance Bottlenecks & Tuning Guide
## Step-by-Step Resolution Using SQL Server Management Studio

## 📑 **TABLE OF CONTENTS WITH HYPERLINKS**

### **Introduction & Methodology**
- [Introduction: The Performance Tuning Methodology](#introduction-the-performance-tuning-methodology)
- [Quick Reference: Top 50 Bottlenecks Summary](#quick-reference-top-50-bottlenecks-summary)
- [Performance Tuning Checklist](#performance-tuning-checklist)
- [Emergency Performance Troubleshooting Script](#emergency-performance-troubleshooting-script)

### **Category 1: CPU-Related Bottlenecks (10 Issues)**
1. [High CPU by Poorly Written Queries](#bottleneck-1-high-cpu-by-poorly-written-queries)
2. [Parameter Sniffing Issues](#bottleneck-2-parameter-sniffing-issues)
3. [Missing Indexes](#bottleneck-3-missing-indexes)
4. [Outdated Statistics](#bottleneck-4-outdated-statistics)
5. [CXPACKET Waits (Parallelism Issues)](#bottleneck-5-cxpacket-waits-parallelism-issues)
6. [Excessive Compilation/Recompilation](#bottleneck-6-excessive-compilationrecompilation)
7. [Inefficient Joins](#bottleneck-7-inefficient-joins)
8. [Scalar UDF Performance](#bottleneck-8-scalar-udf-performance)
9. [Cursor Abuse](#bottleneck-9-cursor-abuse)
10. [Non-SARGable Queries](#bottleneck-10-non-sargable-queries)

### **Category 2: Memory-Related Bottlenecks (8 Issues)**
11. [Page Life Expectancy (PLE) Too Low](#bottleneck-11-page-life-expectancy-ple-too-low)
12. [Memory Grants Overflowing to TempDB](#bottleneck-12-memory-grants-overflowing-to-tempdb)
13. [Plan Cache Bloat](#bottleneck-13-plan-cache-bloat)
14. [Buffer Pool Too Small](#bottleneck-14-buffer-pool-too-small)
15. [Memory Pressure from Other Processes](#bottleneck-11-page-life-expectancy-ple-too-low)
16. [Inefficient Memory Grants](#bottleneck-12-memory-grants-overflowing-to-tempdb)
17. [Columnstore Memory Pressure](#bottleneck-11-page-life-expectancy-ple-too-low)
18. [CLR Memory Usage](#bottleneck-11-page-life-expectancy-ple-too-low)

### **Category 3: I/O-Related Bottlenecks (10 Issues)**
19. [High Disk Latency](#bottleneck-15-high-disk-latency)
20. [TempDB Contention](#bottleneck-16-tempdb-contention)
21. [Transaction Log Growth Issues](#bottleneck-17-transaction-log-growth-issues)
22. [Auto-growth Events During Peak Hours](#bottleneck-18-auto-growth-events-during-peak-hours)
23. [RAID Configuration Issues](#bottleneck-15-high-disk-latency)
24. [SAN Latency](#bottleneck-15-high-disk-latency)
25. [File Fragmentation](#bottleneck-15-high-disk-latency)
26. [Backup I/O Contention](#bottleneck-15-high-disk-latency)
27. [Checkpoint I/O Spikes](#bottleneck-15-high-disk-latency)
28. [Read-ahead Inefficiencies](#bottleneck-15-high-disk-latency)

### **Category 4: Blocking and Deadlocks (8 Issues)**
29. [Long-Running Transactions Blocking Others](#bottleneck-19-long-running-transactions-blocking-others)
30. [Deadlocks](#bottleneck-20-deadlocks)
31. [Lock Escalation](#bottleneck-21-lock-escalation)
32. [Page Latch Contention](#bottleneck-19-long-running-transactions-blocking-others)
33. [Transaction Isolation Levels](#bottleneck-19-long-running-transactions-blocking-others)
34. [Missing Row-level Locks](#bottleneck-21-lock-escalation)
35. [Application Lock Timeouts](#bottleneck-20-deadlocks)
36. [Snapshot Isolation Overhead](#bottleneck-19-long-running-transactions-blocking-others)

### **Category 5: Configuration-Related Bottlenecks (7 Issues)**
37. [Incorrect MAXDOP Setting](#bottleneck-22-incorrect-maxdop-setting)
38. [Incorrect Memory Configuration](#bottleneck-23-incorrect-memory-configuration)
39. [Cost Threshold Too Low](#bottleneck-22-incorrect-maxdop-setting)
40. [Max Worker Threads](#bottleneck-22-incorrect-maxdop-setting)
41. [Backup Compression](#bottleneck-23-incorrect-memory-configuration)
42. [Trace Flags Missing](#bottleneck-23-incorrect-memory-configuration)
43. [Instant File Initialization](#bottleneck-18-auto-growth-events-during-peak-hours)

### **Category 6: Index-Related Bottlenecks (7 Issues)**
44. [Index Fragmentation](#bottleneck-24-index-fragmentation)
45. [Missing Indexes](#bottleneck-25-missing-indexes)
46. [Duplicate Indexes](#bottleneck-25-missing-indexes)
47. [Unused Indexes](#bottleneck-25-missing-indexes)
48. [Invalid Indexes](#bottleneck-25-missing-indexes)
49. [Index Key Column Order](#bottleneck-25-missing-indexes)
50. [Include Column Bloat](#bottleneck-25-missing-indexes)

---

### **Introduction: The Performance Tuning Methodology**
<a id="introduction-the-performance-tuning-methodology"></a>
**Theoretical Framework:** Performance tuning follows the *scientific method* applied to system optimization: observation → hypothesis → experimentation → conclusion. The *root cause analysis* principle states that symptoms must be traced to underlying causes, not treated superficially. The *bottleneck theory* posits that system performance is constrained by its slowest component, and optimization efforts should focus sequentially on identified constraints.

---

## **Category 1: CPU-Related Bottlenecks (10 Issues)**

### **Bottleneck 1: High CPU by Poorly Written Queries**
<a id="bottleneck-1-high-cpu-by-poorly-written-queries"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify top CPU-consuming queries
SELECT TOP 20
    qs.total_worker_time/1000000 AS Total_CPU_Seconds,
    qs.total_worker_time/qs.execution_count/1000 AS Avg_CPU_ms,
    qs.execution_count,
    qs.total_elapsed_time/1000000 AS Total_Duration_Seconds,
    qs.total_elapsed_time/qs.execution_count/1000 AS Avg_Duration_ms,
    qs.total_logical_reads/qs.execution_count AS Avg_Logical_Reads,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS QueryText,
    DB_NAME(st.dbid) AS DatabaseName,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE qs.total_worker_time > 0
ORDER BY qs.total_worker_time DESC;

-- Step 2: Analyze execution plan for the problematic query
-- Click on the query_plan XML link in results
-- Look for: Table scans, Key lookups, Warnings (! icons)

-- Step 3: Implement indexing strategy
-- If missing indexes are suggested:
CREATE INDEX IX_TableName_ColumnList 
ON dbo.TableName (Column1, Column2)
INCLUDE (Column3, Column4)
WHERE Column5 = 'Filter'; -- Optional filtered index

-- Step 4: Rewrite query for optimization
-- BEFORE: 
SELECT * FROM Orders WHERE YEAR(OrderDate) = 2023;

-- AFTER: 
SELECT * FROM Orders 
WHERE OrderDate >= '2023-01-01' 
AND OrderDate < '2024-01-01';
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 2: Parameter Sniffing Issues**
<a id="bottleneck-2-parameter-sniffing-issues"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify parameter sniffing
-- Look for queries with highly variable durations
SELECT 
    qs.plan_handle,
    qs.execution_count,
    qs.total_worker_time/qs.execution_count/1000 AS Avg_CPU_ms,
    qs.total_logical_reads/qs.execution_count AS Avg_Logical_Reads,
    st.text AS QueryText
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
WHERE st.text LIKE '%YourProblemQuery%'
ORDER BY qs.execution_count DESC;

-- Step 2: Check for multiple plans for same query
SELECT 
    qs.plan_handle,
    qs.execution_count,
    qs.total_worker_time,
    t.text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) t
WHERE t.text LIKE '%YourProblemQuery%'
GROUP BY qs.plan_handle, qs.execution_count, qs.total_worker_time, t.text
HAVING COUNT(DISTINCT qs.plan_handle) > 1;

-- Step 3: Solutions for parameter sniffing
-- Option A: Use OPTION (RECOMPILE) for highly variable parameters
CREATE PROCEDURE dbo.GetOrders @StartDate DATE, @EndDate DATE
AS
BEGIN
    SELECT * FROM dbo.Orders 
    WHERE OrderDate BETWEEN @StartDate AND @EndDate
    OPTION (RECOMPILE); -- Generates new plan each execution
END;

-- Option B: Use OPTIMIZE FOR for known typical values
CREATE PROCEDURE dbo.GetOrders @CustomerID INT
AS
BEGIN
    SELECT * FROM dbo.Orders 
    WHERE CustomerID = @CustomerID
    OPTION (OPTIMIZE FOR (@CustomerID = 100)); -- Optimizes for typical value
END;

-- Option C: Use local variables to disable parameter sniffing
CREATE PROCEDURE dbo.GetOrders @CustomerID INT
AS
BEGIN
    DECLARE @LocalCustomerID INT = @CustomerID;
    SELECT * FROM dbo.Orders 
    WHERE CustomerID = @LocalCustomerID;
END;

-- Option D: SQL Server 2022: Use Parameter Sensitive Plan optimization
-- Ensure database compatibility level is 160+
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 160;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 3: Missing Indexes**
<a id="bottleneck-3-missing-indexes"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Find missing index recommendations
SELECT 
    migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) 
        * (migs.user_seeks + migs.user_scans) AS improvement_measure,
    'CREATE INDEX [IX_' + OBJECT_NAME(mid.object_id) + '_' 
        + REPLACE(REPLACE(REPLACE(
            ISNULL(mid.equality_columns, ''), ', ', '_'), 
            '[', ''), ']', '') 
        + CASE WHEN mid.equality_columns IS NOT NULL 
            AND mid.inequality_columns IS NOT NULL THEN '_' 
          ELSE '' END 
        + REPLACE(REPLACE(REPLACE(
            ISNULL(mid.inequality_columns, ''), ', ', '_'), 
            '[', ''), ']', '') 
        + ']' 
    + ' ON ' + mid.statement 
    + ' (' + ISNULL(mid.equality_columns, '') 
        + CASE WHEN mid.equality_columns IS NOT NULL 
            AND mid.inequality_columns IS NOT NULL THEN ',' 
          ELSE '' END 
        + ISNULL(mid.inequality_columns, '') 
        + ')' 
    + ISNULL(' INCLUDE (' + mid.included_columns + ')', '') 
        AS create_index_statement,
    migs.*, 
    mid.database_id, 
    mid.object_id
FROM sys.dm_db_missing_index_groups mig
INNER JOIN sys.dm_db_missing_index_group_stats migs 
    ON migs.group_handle = mig.index_group_handle
INNER JOIN sys.dm_db_missing_index_details mid 
    ON mig.index_handle = mid.index_handle
WHERE migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) 
    * (migs.user_seeks + migs.user_scans) > 10
ORDER BY improvement_measure DESC;

-- Step 2: Analyze index usage before creating
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc AS IndexType,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates,
    s.last_user_seek,
    s.last_user_scan
FROM sys.dm_db_index_usage_stats s
INNER JOIN sys.indexes i 
    ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE s.database_id = DB_ID()
    AND OBJECT_NAME(s.object_id) = 'YourTableName'
ORDER BY s.user_seeks + s.user_scans DESC;

-- Step 3: Create filtered index for selective queries
CREATE INDEX IX_Orders_ActiveCustomers 
ON dbo.Orders(CustomerID, OrderDate)
INCLUDE (TotalAmount)
WHERE Status = 'Active'; -- Only index active orders

-- Step 4: Create columnstore index for analytical queries
CREATE COLUMNSTORE INDEX IX_Orders_Columnstore 
ON dbo.Orders(OrderID, CustomerID, OrderDate, TotalAmount, ProductID);
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 4: Outdated Statistics**
<a id="bottleneck-4-outdated-statistics"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify tables with outdated statistics
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    s.name AS StatName,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter,
    (sp.modification_counter * 1.0 / sp.rows) * 100 AS PercentChanged
FROM sys.stats s
CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
WHERE sp.modification_counter > 1000 -- Threshold
    AND (sp.modification_counter * 1.0 / sp.rows) > 0.20 -- 20% changed
ORDER BY PercentChanged DESC;

-- Step 2: Update statistics with appropriate sample rate
-- For large tables (> 1M rows), use sample
UPDATE STATISTICS dbo.LargeTable 
WITH SAMPLE 30 PERCENT, FULLSCAN; -- Sample 30% of data

-- For small tables or critical statistics
UPDATE STATISTICS dbo.CriticalTable 
WITH FULLSCAN; -- Scan entire table

-- Step 3: Enable auto update statistics async
ALTER DATABASE CURRENT SET AUTO_UPDATE_STATISTICS_ASYNC ON;
-- Allows queries to proceed with old stats while new ones generate

-- Step 4: Create statistics on filtered subsets
CREATE STATISTICS Stat_Orders_Recent 
ON dbo.Orders(OrderDate, CustomerID)
WHERE OrderDate > DATEADD(MONTH, -3, GETDATE());

-- Step 5: Update all statistics in database
EXEC sp_updatestats;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 5: CXPACKET Waits (Parallelism Issues)**
<a id="bottleneck-5-cxpacket-waits-parallelism-issues"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check for CXPACKET waits
SELECT 
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    max_wait_time_ms,
    signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE '%CXPACKET%'
ORDER BY wait_time_ms DESC;

-- Step 2: Analyze queries using parallelism
SELECT 
    qs.sql_handle,
    qs.total_worker_time,
    qs.total_elapsed_time,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE qp.query_plan.exist('//*[@Parallel = "1"]') = 1
ORDER BY qs.total_worker_time DESC;

-- Step 3: Configure MAXDOP (Maximum Degree of Parallelism)
-- View current setting
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'max degree of parallelism';

-- Set MAXDOP based on NUMA nodes and cores
-- Rule: MAXDOP = Number of cores per NUMA node, but max 8
EXEC sp_configure 'max degree of parallelism', 4;
RECONFIGURE;

-- Step 4: Configure Cost Threshold for Parallelism
-- View current setting
EXEC sp_configure 'cost threshold for parallelism';

-- Increase to prevent small queries from using parallelism
EXEC sp_configure 'cost threshold for parallelism', 50; -- Default is 5
RECONFIGURE;

-- Step 5: Use query hints to control parallelism
-- Disable parallelism for specific query
SELECT * FROM dbo.LargeTable 
OPTION (MAXDOP 1);

-- Force parallelism for specific query
SELECT * FROM dbo.LargeTable 
OPTION (MAXDOP 4, QUERYTRACEON 8649); -- 8649 enables parallel plan

-- Step 6: SQL Server 2022 DOP Feedback
-- Enable automatic DOP adjustment
ALTER DATABASE CURRENT SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 6: Excessive Compilation/Recompilation**
<a id="bottleneck-6-excessive-compilationrecompilation"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify recompilation events
SELECT 
    SQLText.text,
    stats.plan_generation_num,
    stats.execution_count,
    stats.last_elapsed_time,
    stats.last_worker_time,
    stats.last_logical_reads,
    qp.query_plan
FROM sys.dm_exec_query_stats stats
CROSS APPLY sys.dm_exec_sql_text(stats.sql_handle) AS SQLText
CROSS APPLY sys.dm_exec_query_plan(stats.plan_handle) qp
WHERE plan_generation_num > 1 -- Multiple compilations
ORDER BY plan_generation_num DESC;

-- Step 2: Check recompilation causes
SELECT 
    OBJECT_NAME(objectid) AS ObjectName,
    cp.objtype,
    cp.usecounts,
    cp.size_in_bytes,
    qp.query_plan,
    qs.query_hash,
    qs.query_plan_hash
FROM sys.dm_exec_cached_plans cp
CROSS APPLY sys.dm_exec_query_plan(cp.plan_handle) qp
CROSS APPLY sys.dm_exec_query_stats qs
WHERE cp.plan_handle = qs.plan_handle
    AND cp.cacheobjtype = 'Compiled Plan'
    AND cp.usecounts < 5 -- Low reuse
ORDER BY cp.usecounts ASC;

-- Step 3: Reduce recompilations
-- Option A: Use stored procedures instead of ad-hoc queries
CREATE PROCEDURE dbo.GetCustomerOrders @CustomerID INT
WITH RECOMPILE -- Only if parameters vary greatly
AS
BEGIN
    SELECT * FROM dbo.Orders WHERE CustomerID = @CustomerID;
END;

-- Option B: Use OPTIMIZE FOR UNKNOWN
CREATE PROCEDURE dbo.GetOrders @Status VARCHAR(20)
AS
BEGIN
    SELECT * FROM dbo.Orders 
    WHERE OrderStatus = @Status
    OPTION (OPTIMIZE FOR UNKNOWN); -- Generic plan
END;

-- Option C: Enable optimize for ad hoc workloads
EXEC sp_configure 'optimize for ad hoc workloads', 1;
RECONFIGURE;

-- Step 4: Clear plan cache (last resort)
-- Clear single plan
DBCC FREEPROCCACHE(plan_handle);

-- Clear all plans (be careful!)
DBCC FREEPROCCACHE;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 7: Inefficient Joins**
<a id="bottleneck-7-inefficient-joins"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify inefficient join patterns
SELECT 
    qs.total_worker_time/1000000 AS Total_CPU_Seconds,
    SUBSTRING(st.text, 
        (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS QueryText,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE st.text LIKE '%JOIN%'
    AND qs.total_logical_reads > 100000
ORDER BY qs.total_worker_time DESC;

-- Step 2: Optimize JOIN order (smallest table first)
-- BEFORE: Large table joined first
SELECT * 
FROM dbo.LargeTable L
INNER JOIN dbo.SmallTable S ON L.ID = S.ID;

-- AFTER: Small table joined first
SELECT * 
FROM dbo.SmallTable S
INNER JOIN dbo.LargeTable L ON S.ID = L.ID;

-- Step 3: Use EXISTS instead of IN for existence checks
-- BEFORE: 
SELECT CustomerID FROM Orders 
WHERE OrderID IN (SELECT OrderID FROM OrderDetails WHERE Quantity > 10);

-- AFTER:
SELECT CustomerID FROM Orders O
WHERE EXISTS (SELECT 1 FROM OrderDetails OD 
              WHERE OD.OrderID = O.OrderID AND Quantity > 10);

-- Step 4: Use derived tables/CTEs to reduce join complexity
-- BEFORE: Multiple joins in main query
SELECT * FROM A
JOIN B ON A.ID = B.ID
JOIN C ON B.ID = C.ID
JOIN D ON C.ID = D.ID;

-- AFTER: Break into CTEs
WITH FirstJoin AS (
    SELECT A.*, B.Column1 
    FROM A JOIN B ON A.ID = B.ID
),
SecondJoin AS (
    SELECT F.*, C.Column2
    FROM FirstJoin F JOIN C ON F.ID = C.ID
)
SELECT S.*, D.Column3
FROM SecondJoin S JOIN D ON S.ID = D.ID;

-- Step 5: Add missing join predicates
-- Check for Cartesian products in execution plan
-- Look for warning: "No Join Predicate"
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 8: Scalar UDF Performance**
<a id="bottleneck-8-scalar-udf-performance"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify scalar UDF usage
SELECT 
    OBJECT_NAME(m.object_id) AS FunctionName,
    m.definition,
    ps.execution_count,
    ps.total_worker_time/1000000 AS Total_CPU_Seconds,
    ps.total_elapsed_time/1000000 AS Total_Duration_Seconds
FROM sys.sql_modules m
INNER JOIN sys.objects o ON m.object_id = o.object_id
LEFT JOIN sys.dm_exec_procedure_stats ps ON m.object_id = ps.object_id
WHERE o.type_desc = 'SQL_SCALAR_FUNCTION'
ORDER BY ps.total_worker_time DESC;

-- Step 2: Convert scalar UDF to inline TVF
-- BEFORE: Scalar UDF (runs row-by-row)
CREATE FUNCTION dbo.GetCustomerTotal (@CustomerID INT)
RETURNS DECIMAL(18,2)
AS
BEGIN
    DECLARE @Total DECIMAL(18,2);
    SELECT @Total = SUM(TotalAmount) 
    FROM dbo.Orders 
    WHERE CustomerID = @CustomerID;
    RETURN ISNULL(@Total, 0);
END;

-- AFTER: Inline TVF (set-based)
CREATE FUNCTION dbo.GetCustomerTotalInline (@CustomerID INT)
RETURNS TABLE
AS
RETURN (
    SELECT Total = ISNULL(SUM(TotalAmount), 0)
    FROM dbo.Orders 
    WHERE CustomerID = @CustomerID
);

-- Usage changes from:
SELECT dbo.GetCustomerTotal(CustomerID) FROM Customers; -- Row-by-row

-- To:
SELECT C.CustomerID, CT.Total
FROM Customers C
CROSS APPLY dbo.GetCustomerTotalInline(C.CustomerID) CT; -- Set-based

-- Step 3: SQL Server 2019+: Enable scalar UDF inlining
-- Check compatibility level
SELECT compatibility_level FROM sys.databases WHERE name = DB_NAME();

-- Set to 150 or higher for SQL Server 2019/2022
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 160;

-- Check if function is inlineable
SELECT 
    name,
    is_inlineable,
    inline_type
FROM sys.sql_modules m
JOIN sys.objects o ON m.object_id = o.object_id
WHERE o.type_desc = 'SQL_SCALAR_FUNCTION';
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 9: Cursor Abuse**
<a id="bottleneck-9-cursor-abuse"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify cursor usage
SELECT 
    OBJECT_NAME(c.object_id) AS ObjectName,
    c.definition,
    s.execution_count,
    s.total_worker_time/1000000 AS Total_CPU_Seconds,
    s.total_elapsed_time/1000000 AS Total_Duration_Seconds
FROM sys.sql_modules c
INNER JOIN sys.objects o ON c.object_id = o.object_id
LEFT JOIN sys.dm_exec_procedure_stats s ON c.object_id = s.object_id
WHERE c.definition LIKE '%DECLARE%CURSOR%'
    OR c.definition LIKE '%cursor%'
ORDER BY s.total_worker_time DESC;

-- Step 2: Convert cursor to set-based operation
-- BEFORE: Cursor processing
DECLARE @ID INT, @Name VARCHAR(100);
DECLARE customer_cursor CURSOR FOR 
    SELECT CustomerID, CustomerName FROM dbo.Customers WHERE Status = 'Active';

OPEN customer_cursor;
FETCH NEXT FROM customer_cursor INTO @ID, @Name;

WHILE @@FETCH_STATUS = 0
BEGIN
    -- Process each row
    UPDATE dbo.Orders 
    SET LastUpdated = GETDATE() 
    WHERE CustomerID = @ID;
    
    FETCH NEXT FROM customer_cursor INTO @ID, @Name;
END

CLOSE customer_cursor;
DEALLOCATE customer_cursor;

-- AFTER: Set-based operation
UPDATE o
SET LastUpdated = GETDATE()
FROM dbo.Orders o
INNER JOIN dbo.Customers c ON o.CustomerID = c.CustomerID
WHERE c.Status = 'Active';

-- Step 3: If cursor is necessary, optimize it
-- Use FAST_FORWARD (read-only, forward-only) cursor
DECLARE fast_cursor CURSOR FAST_FORWARD FOR
    SELECT CustomerID FROM dbo.Customers;

-- Use LOCAL STATIC for read operations
DECLARE static_cursor CURSOR LOCAL STATIC FOR
    SELECT CustomerID FROM dbo.Customers;

-- Step 4: Use WHILE loop instead of cursor when possible
DECLARE @MinID INT, @MaxID INT;
SELECT @MinID = MIN(CustomerID), @MaxID = MAX(CustomerID) 
FROM dbo.Customers;

WHILE @MinID <= @MaxID
BEGIN
    -- Process in batches
    UPDATE TOP (1000) dbo.Orders
    SET Processed = 1
    WHERE CustomerID BETWEEN @MinID AND @MinID + 999
        AND Processed = 0;
    
    SET @MinID = @MinID + 1000;
END
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 10: Non-SARGable Queries**
<a id="bottleneck-10-non-sargable-queries"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify non-SARGable queries
-- SARGable = Search ARGument ABLE (can use index seek)
SELECT 
    qs.total_logical_reads/qs.execution_count AS Avg_Logical_Reads,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS QueryText
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
WHERE st.text LIKE '%WHERE%'
    AND qs.total_logical_reads/qs.execution_count > 1000
ORDER BY Avg_Logical_Reads DESC;

-- Step 2: Fix common non-SARGable patterns
-- Pattern 1: Functions on column side
-- BEFORE: 
SELECT * FROM Orders WHERE YEAR(OrderDate) = 2023;

-- AFTER:
SELECT * FROM Orders 
WHERE OrderDate >= '2023-01-01' 
AND OrderDate < '2024-01-01';

-- Pattern 2: Calculations on column side
-- BEFORE:
SELECT * FROM Products WHERE Price * 1.1 > 100;

-- AFTER:
SELECT * FROM Products WHERE Price > 100 / 1.1;

-- Pattern 3: LIKE with leading wildcard
-- BEFORE:
SELECT * FROM Customers WHERE Name LIKE '%Smith%';

-- AFTER (if possible):
SELECT * FROM Customers WHERE Name LIKE 'Smith%';

-- Or use Full-Text Search:
CREATE FULLTEXT CATALOG ftCatalog AS DEFAULT;
CREATE FULLTEXT INDEX ON dbo.Customers(Name) 
KEY INDEX PK_Customers;

SELECT * FROM Customers 
WHERE CONTAINS(Name, '"Smith"');

-- Pattern 4: OR conditions preventing seeks
-- BEFORE:
SELECT * FROM Orders 
WHERE Status = 'Pending' OR TotalAmount > 1000;

-- AFTER (using UNION):
SELECT * FROM Orders WHERE Status = 'Pending'
UNION
SELECT * FROM Orders WHERE TotalAmount > 1000;

-- Step 3: Add computed columns with indexes for complex searches
-- Add persisted computed column
ALTER TABLE dbo.Orders
ADD OrderYear AS YEAR(OrderDate) PERSISTED;

CREATE INDEX IX_Orders_OrderYear ON dbo.Orders(OrderYear);

-- Now query can use index
SELECT * FROM Orders WHERE OrderYear = 2023;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Category 2: Memory-Related Bottlenecks (8 Issues)**

### **Bottleneck 11: Page Life Expectancy (PLE) Too Low**
<a id="bottleneck-11-page-life-expectancy-ple-too-low"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check current PLE
SELECT 
    [Buffer Pool Pages] = COUNT(*),
    [Buffer Pool MB] = COUNT(*) * 8 / 1024.0,
    [Page Life Expectancy] = 
        (SELECT cntr_value 
         FROM sys.dm_os_performance_counters 
         WHERE counter_name = 'Page life expectancy'
         AND instance_name = 'Buffer Manager')
FROM sys.dm_os_buffer_descriptors;

-- Step 2: Check buffer pool usage by database
SELECT 
    DB_NAME(database_id) AS DatabaseName,
    COUNT(*) * 8/1024.0 AS BufferPool_MB,
    COUNT(*) * 100.0 / (SELECT COUNT(*) FROM sys.dm_os_buffer_descriptors) 
        AS PercentOfBufferPool
FROM sys.dm_os_buffer_descriptors
GROUP BY database_id
ORDER BY COUNT(*) DESC;

-- Step 3: Identify memory pressure
SELECT 
    type,
    pages_kb/1024 AS Pages_MB,
    virtual_memory_committed_kb/1024 AS VM_Committed_MB,
    shared_memory_committed_kb/1024 AS Shared_Mem_MB
FROM sys.dm_os_memory_clerks
WHERE pages_kb > 0
ORDER BY pages_kb DESC;

-- Step 4: Solutions for low PLE
-- A) Increase server memory
EXEC sp_configure 'max server memory (MB)', 32768; -- 32GB
RECONFIGURE;

-- B) Add more indexes to reduce table scans
-- C) Implement data compression
ALTER TABLE dbo.LargeTable 
REBUILD WITH (DATA_COMPRESSION = PAGE);

-- D) Archive old data
-- Create partition scheme for data archiving
CREATE PARTITION FUNCTION pf_OrderDate (DATETIME)
AS RANGE RIGHT FOR VALUES 
('2022-01-01', '2023-01-01');

-- Switch out old partition
ALTER TABLE dbo.Orders 
SWITCH PARTITION 1 TO dbo.Orders_Archive;

-- Step 5: Monitor memory grants
SELECT 
    session_id,
    request_id,
    scheduler_id,
    dop,
    request_time,
    grant_time,
    requested_memory_kb/1024 AS Requested_Memory_MB,
    granted_memory_kb/1024 AS Granted_Memory_MB,
    used_memory_kb/1024 AS Used_Memory_MB
FROM sys.dm_exec_query_memory_grants
ORDER BY requested_memory_kb DESC;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 12: Memory Grants Overflowing to TempDB**
<a id="bottleneck-12-memory-grants-overflowing-to-tempdb"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check for memory grant warnings
SELECT 
    qs.plan_handle,
    qs.sql_handle,
    qs.total_worker_time,
    qs.total_elapsed_time,
    st.text AS QueryText,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE qp.query_plan.exist('//*[@GrantWarningKind]') = 1
    OR qp.query_plan.exist('//*[@SpillToTempDb]') = 1;

-- Step 2: Identify queries with excessive memory grants
SELECT 
    session_id,
    request_id,
    requested_memory_kb/1024 AS Requested_MB,
    granted_memory_kb/1024 AS Granted_MB,
    used_memory_kb/1024 AS Used_MB,
    max_used_memory_kb/1024 AS Max_Used_MB,
    query_cost,
    dop,
    wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY requested_memory_kb DESC;

-- Step 3: Implement Memory Grant Feedback (SQL Server 2017+)
-- Check if enabled
SELECT * FROM sys.database_automatic_tuning_options;

-- Enable automatic tuning
ALTER DATABASE CURRENT SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);

-- Step 4: Optimize queries causing spills
-- A) Add appropriate indexes
-- B) Update statistics
-- C) Use query hints

-- Example: Force memory grant size
SELECT * FROM dbo.LargeTable 
ORDER BY SomeColumn
OPTION (MIN_GRANT_PERCENT = 10, MAX_GRANT_PERCENT = 50);

-- Step 5: Monitor spills
SELECT 
    text,
    query_plan,
    total_spills,
    last_spills
FROM (
    SELECT 
        st.text,
        qp.query_plan,
        qs.total_spills,
        qs.last_spills,
        ROW_NUMBER() OVER (ORDER BY qs.total_spills DESC) AS rn
    FROM sys.dm_exec_query_stats qs
    CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
    CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
    WHERE qs.total_spills > 0
) AS spills
WHERE rn <= 10;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 13: Plan Cache Bloat**
<a id="bottleneck-13-plan-cache-bloat"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Analyze plan cache size
SELECT 
    objtype,
    COUNT(*) AS PlanCount,
    SUM(size_in_bytes)/1024/1024 AS TotalSize_MB,
    AVG(size_in_bytes)/1024 AS AvgSize_KB,
    SUM(usecounts) AS TotalUseCount,
    AVG(usecounts) AS AvgUseCount
FROM sys.dm_exec_cached_plans
GROUP BY objtype
ORDER BY TotalSize_MB DESC;

-- Step 2: Identify single-use plans
SELECT 
    objtype,
    COUNT(*) AS SingleUsePlans,
    SUM(size_in_bytes)/1024/1024 AS SingleUseSize_MB,
    CAST(100.0 * COUNT(*) / 
        (SELECT COUNT(*) FROM sys.dm_exec_cached_plans) AS DECIMAL(5,2)) 
        AS Percentage
FROM sys.dm_exec_cached_plans
WHERE usecounts = 1
GROUP BY objtype
ORDER BY SingleUseSize_MB DESC;

-- Step 3: Enable "optimize for ad hoc workloads"
EXEC sp_configure 'optimize for ad hoc workloads', 1;
RECONFIGURE;

-- Step 4: Clear old plans
-- Clear plans older than 24 hours
DECLARE @OldDate DATETIME = DATEADD(HOUR, -24, GETDATE());
DECLARE @PlanHandle VARBINARY(64);

DECLARE plan_cursor CURSOR FOR
SELECT plan_handle 
FROM sys.dm_exec_cached_plans 
WHERE creation_time < @OldDate
    AND usecounts = 1;

OPEN plan_cursor;
FETCH NEXT FROM plan_cursor INTO @PlanHandle;

WHILE @@FETCH_STATUS = 0
BEGIN
    DBCC FREEPROCCACHE(@PlanHandle);
    FETCH NEXT FROM plan_cursor INTO @PlanHandle;
END

CLOSE plan_cursor;
DEALLOCATE plan_cursor;

-- Step 5: Use forced parameterization
ALTER DATABASE CURRENT SET PARAMETERIZATION FORCED;

-- Step 6: Implement query store to capture plans
ALTER DATABASE CURRENT SET QUERY_STORE = ON;
ALTER DATABASE CURRENT SET QUERY_STORE (
    OPERATION_MODE = READ_WRITE,
    CLEANUP_POLICY = (STALE_QUERY_THRESHOLD_DAYS = 30),
    DATA_FLUSH_INTERVAL_SECONDS = 900,
    MAX_STORAGE_SIZE_MB = 1024,
    INTERVAL_LENGTH_MINUTES = 60
);
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 14: Buffer Pool Too Small**
<a id="bottleneck-14-buffer-pool-too-small"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check current memory configuration
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;

SELECT 
    name,
    value,
    value_in_use,
    description
FROM sys.configurations
WHERE name LIKE '%memory%'
ORDER BY name;

-- Step 2: Calculate optimal max server memory
-- Formula: Total RAM - (OS + Other Services + Buffer)
-- For dedicated SQL Server:
-- Total RAM: 64GB
-- OS: 4GB
-- Other SQL components: 2GB
-- Buffer: 4GB
-- Max server memory = 64 - 4 - 2 - 4 = 54GB

-- Step 3: Set max server memory
EXEC sp_configure 'max server memory', 55296; -- 54GB in MB
RECONFIGURE;

-- Step 4: Set min server memory to prevent paging
EXEC sp_configure 'min server memory', 32768; -- 32GB
RECONFIGURE;

-- Step 5: Enable Lock Pages in Memory (LPIM)
-- Requires Windows Policy: "Lock pages in memory"
-- Then restart SQL Server service

-- Check if LPIM is enabled
SELECT sql_memory_model_desc 
FROM sys.dm_os_sys_info;

-- Step 6: Monitor memory usage
SELECT 
    physical_memory_in_use_kb/1024 AS Physical_Memory_In_Use_MB,
    locked_page_allocations_kb/1024 AS Locked_Pages_MB,
    total_virtual_address_space_kb/1024 AS Total_Virtual_Address_Space_MB,
    virtual_address_space_committed_kb/1024 AS Virtual_Address_Space_Committed_MB,
    page_fault_count,
    memory_utilization_percentage,
    available_commit_limit_kb/1024 AS Available_Commit_Limit_MB,
    process_physical_memory_low,
    process_virtual_memory_low
FROM sys.dm_os_process_memory;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Category 3: I/O-Related Bottlenecks (10 Issues)**

### **Bottleneck 15: High Disk Latency**
<a id="bottleneck-15-high-disk-latency"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check disk latency by file
SELECT 
    DB_NAME(vfs.database_id) AS DatabaseName,
    mf.physical_name,
    vfs.num_of_reads,
    vfs.num_of_bytes_read/1024/1024.0 AS MB_Read,
    vfs.io_stall_read_ms,
    CASE WHEN vfs.num_of_reads = 0 THEN 0 
         ELSE vfs.io_stall_read_ms / vfs.num_of_reads END 
        AS Avg_Read_Latency_ms,
    vfs.num_of_writes,
    vfs.num_of_bytes_written/1024/1024.0 AS MB_Written,
    vfs.io_stall_write_ms,
    CASE WHEN vfs.num_of_writes = 0 THEN 0 
         ELSE vfs.io_stall_write_ms / vfs.num_of_writes END 
        AS Avg_Write_Latency_ms
FROM sys.dm_io_virtual_file_stats(NULL, NULL) vfs
JOIN sys.master_files mf ON vfs.database_id = mf.database_id 
    AND vfs.file_id = mf.file_id
ORDER BY (vfs.io_stall_read_ms + vfs.io_stall_write_ms) DESC;

-- Step 2: Check wait stats for I/O waits
SELECT 
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    max_wait_time_ms,
    signal_wait_time_ms,
    wait_time_ms * 1.0 / waiting_tasks_count AS avg_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE '%PAGEIOLATCH%' 
    OR wait_type LIKE '%WRITELOG%'
    OR wait_type LIKE '%ASYNC_IO%'
ORDER BY wait_time_ms DESC;

-- Step 3: Identify I/O intensive queries
SELECT TOP 20
    qs.total_logical_reads/qs.execution_count AS Avg_Logical_Reads,
    qs.total_physical_reads/qs.execution_count AS Avg_Physical_Reads,
    qs.total_logical_writes/qs.execution_count AS Avg_Logical_Writes,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS QueryText,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE qs.total_physical_reads > 0
ORDER BY qs.total_physical_reads DESC;

-- Step 4: Implement solutions
-- A) Add missing indexes to reduce scans
-- B) Implement data compression
ALTER TABLE dbo.LargeTable 
REBUILD WITH (DATA_COMPRESSION = PAGE);

-- C) Separate data and log files
ALTER DATABASE CurrentDB 
ADD FILE (
    NAME = 'DataFile2',
    FILENAME = 'D:\Data\DataFile2.ndf',
    SIZE = 10GB,
    FILEGROWTH = 1GB
) TO FILEGROUP [PRIMARY];

-- D) Move table to different filegroup
CREATE CLUSTERED INDEX CI_TableName 
ON dbo.LargeTable(ID) 
WITH (DROP_EXISTING = ON)
ON DifferentFileGroup;

-- Step 5: Consider SSD storage for high-I/O tables
-- Use buffer pool extension for read-heavy workloads
ALTER SERVER CONFIGURATION
SET BUFFER POOL EXTENSION ON
(FILENAME = 'F:\SSD\BufferPoolExtension.bpe', SIZE = 16GB);
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 16: TempDB Contention**
<a id="bottleneck-16-tempdb-contention"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check TempDB configuration
SELECT 
    name,
    physical_name,
    size/128.0 AS Size_MB,
    growth/128.0 AS Growth_MB,
    is_percent_growth
FROM tempdb.sys.database_files;

-- Step 2: Check TempDB usage
SELECT 
    SUM(user_object_reserved_page_count) * 8/1024.0 AS UserObjects_MB,
    SUM(internal_object_reserved_page_count) * 8/1024.0 AS InternalObjects_MB,
    SUM(version_store_reserved_page_count) * 8/1024.0 AS VersionStore_MB,
    SUM(unallocated_extent_page_count) * 8/1024.0 AS FreeSpace_MB
FROM tempdb.sys.dm_db_file_space_usage;

-- Step 3: Check allocation contention
SELECT 
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    max_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE '%PAGELATCH%' 
    AND wait_type NOT LIKE '%BP%'
ORDER BY wait_time_ms DESC;

-- Step 4: Configure TempDB best practices
-- A) Create multiple data files (one per CPU core, up to 8)
USE master;
GO

-- Resize existing files
ALTER DATABASE tempdb 
MODIFY FILE (NAME = tempdev, SIZE = 8GB, FILEGROWTH = 512MB);

-- Add additional files
DECLARE @i INT = 2;
DECLARE @sql NVARCHAR(MAX);

WHILE @i <= 8 -- Adjust based on CPU cores
BEGIN
    SET @sql = N'ALTER DATABASE tempdb ADD FILE (NAME = tempdev' 
        + CAST(@i AS NVARCHAR) 
        + N', FILENAME = ''D:\TempDB\tempdb' 
        + CAST(@i AS NVARCHAR) 
        + N'.ndf'', SIZE = 8GB, FILEGROWTH = 512MB)';
    
    EXEC sp_executesql @sql;
    SET @i += 1;
END;

-- B) Set all files to same size and growth
-- C) Place TempDB on fast storage (SSD)

-- Step 5: Identify queries causing TempDB usage
SELECT 
    est.text,
    er.session_id,
    er.request_id,
    er.command,
    er.total_elapsed_time,
    mg.granted_memory_kb/1024 AS Granted_Memory_MB,
    tsu.user_objects_alloc_page_count * 8/1024 AS UserObjects_MB,
    tsu.internal_objects_alloc_page_count * 8/1024 AS InternalObjects_MB
FROM sys.dm_exec_requests er
INNER JOIN sys.dm_exec_sessions es ON er.session_id = es.session_id
CROSS APPLY sys.dm_exec_sql_text(er.sql_handle) est
LEFT JOIN sys.dm_exec_query_memory_grants mg 
    ON er.session_id = mg.session_id
LEFT JOIN tempdb.sys.dm_db_task_space_usage tsu 
    ON er.session_id = tsu.session_id
WHERE es.is_user_process = 1
    AND (tsu.user_objects_alloc_page_count > 0 
         OR tsu.internal_objects_alloc_page_count > 0)
ORDER BY (tsu.user_objects_alloc_page_count 
          + tsu.internal_objects_alloc_page_count) DESC;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 17: Transaction Log Growth Issues**
<a id="bottleneck-17-transaction-log-growth-issues"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check transaction log size and usage
SELECT 
    DB_NAME(database_id) AS DatabaseName,
    name AS LogicalName,
    physical_name,
    (size * 8)/1024 AS Size_MB,
    ((size * 8)/1024) - 
        ((FILEPROPERTY(name, 'SpaceUsed') * 8)/1024) AS FreeSpace_MB,
    ((FILEPROPERTY(name, 'SpaceUsed') * 8)/1024) AS UsedSpace_MB,
    CAST((FILEPROPERTY(name, 'SpaceUsed') * 100.0 / size) AS DECIMAL(5,2)) 
        AS PercentUsed
FROM sys.master_files
WHERE type_desc = 'LOG'
ORDER BY Size_MB DESC;

-- Step 2: Check Virtual Log Files (VLFs)
DBCC LOGINFO;

-- Look for many VLFs (more than 100 is problematic)
-- Check status: 2 = active, 0 = inactive

-- Step 3: Analyze log growth history
SELECT 
    database_name,
    [file_type] = CASE 
        WHEN [file_type] = 'LOG' THEN 'Transaction Log' 
        ELSE 'Data File' 
    END,
    growth_in_mb = growth / 128,
    growth_event_count,
    total_growth_mb = total_growth / 128,
    total_growth_time_seconds,
    avg_growth_time_seconds
FROM (
    SELECT 
        DB_NAME(database_id) AS database_name,
        [file_type] = CASE type WHEN 0 THEN 'Data' WHEN 1 THEN 'Log' END,
        growth,
        COUNT(*) AS growth_event_count,
        SUM(growth) AS total_growth,
        SUM(CAST(duration AS BIGINT)) AS total_growth_time_seconds,
        AVG(CAST(duration AS BIGINT)) AS avg_growth_time_seconds
    FROM sys.dm_db_log_stats (NULL)
    CROSS APPLY sys.dm_db_log_info(database_id)
    WHERE growth > 0
    GROUP BY DB_NAME(database_id), type, growth
) AS growth_stats
ORDER BY growth_event_count DESC;

-- Step 4: Properly size and maintain transaction log
-- A) Set appropriate initial size
ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Log, SIZE = 20480MB); -- 20GB

-- B) Set appropriate growth size (not percent!)
ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Log, FILEGROWTH = 1024MB); -- 1GB growth

-- C) Set recovery model based on business needs
ALTER DATABASE YourDB SET RECOVERY SIMPLE;
-- OR for point-in-time recovery
ALTER DATABASE YourDB SET RECOVERY FULL;

-- Step 5: Implement log backup strategy
-- For FULL recovery model
BACKUP LOG YourDB 
TO DISK = 'D:\Backups\YourDB_Log.trn'
WITH INIT, COMPRESSION;

-- Schedule log backups every 15-30 minutes

-- Step 6: Shrink log file (only if absolutely necessary)
-- First: Backup log to clear inactive VLFs
BACKUP LOG YourDB TO DISK = 'NUL'; -- Dev only, not production

-- Then shrink
DBCC SHRINKFILE (YourDB_Log, 10240); -- Shrink to 10GB
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 18: Auto-growth Events During Peak Hours**
<a id="bottleneck-18-auto-growth-events-during-peak-hours"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Monitor auto-growth events
SELECT 
    te.name AS EventName,
    t.text_data,
    te.timestamp,
    DB_NAME(te.database_id) AS DatabaseName,
    te.file_name,
    te.duration/1000 AS Duration_Seconds,
    te.growth_in_kb/1024 AS Growth_MB
FROM sys.trace_events te
LEFT JOIN sys.trace_subclass_values t 
    ON te.trace_event_id = t.trace_event_id
WHERE te.name LIKE '%Auto Grow%' 
    OR te.name LIKE '%Auto Shrink%'
ORDER BY te.timestamp DESC;

-- Step 2: Check current file sizes and growth settings
SELECT 
    DB_NAME(database_id) AS DatabaseName,
    name AS LogicalName,
    type_desc,
    physical_name,
    (size * 8)/1024 AS CurrentSize_MB,
    (max_size * 8)/1024 AS MaxSize_MB,
    growth,
    is_percent_growth,
    CASE 
        WHEN is_percent_growth = 1 THEN CAST(growth AS VARCHAR) + '%'
        ELSE CAST((growth * 8)/1024 AS VARCHAR) + ' MB'
    END AS GrowthIncrement
FROM sys.master_files
ORDER BY DatabaseName, type_desc;

-- Step 3: Pre-size files to prevent auto-growth
-- Calculate required size based on historical growth
-- Add 20% buffer for future growth
ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Data, SIZE = 50000MB); -- Pre-size to 50GB

ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Log, SIZE = 20480MB); -- Pre-size log to 20GB

-- Step 4: Set appropriate growth increments (not percent!)
-- For data files: 1GB increments
ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Data, FILEGROWTH = 1024MB);

-- For log files: 512MB increments
ALTER DATABASE YourDB 
MODIFY FILE (NAME = YourDB_Log, FILEGROWTH = 512MB);

-- Step 5: Enable Instant File Initialization
-- Requires Windows Policy: "Perform volume maintenance tasks"
-- Benefits: Data file growth is instant (doesn't zero out space)

-- Check if enabled
SELECT 
    name,
    instant_file_initialization_enabled
FROM sys.dm_server_services
WHERE servicename LIKE '%SQL Server%';

-- Step 6: Monitor file space usage proactively
CREATE TABLE dbo.FileSpaceHistory (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    CaptureDate DATETIME DEFAULT GETDATE(),
    DatabaseName NVARCHAR(128),
    FileName NVARCHAR(128),
    FileType NVARCHAR(10),
    SizeMB DECIMAL(18,2),
    UsedMB DECIMAL(18,2),
    FreeMB DECIMAL(18,2),
    PercentUsed DECIMAL(5,2)
);

-- Schedule this daily
INSERT INTO dbo.FileSpaceHistory 
    (DatabaseName, FileName, FileType, SizeMB, UsedMB, FreeMB, PercentUsed)
SELECT 
    DB_NAME(mf.database_id) AS DatabaseName,
    mf.name AS FileName,
    mf.type_desc AS FileType,
    (mf.size * 8)/1024.0 AS SizeMB,
    (FILEPROPERTY(mf.name, 'SpaceUsed') * 8)/1024.0 AS UsedMB,
    ((mf.size * 8)/1024.0) - 
        ((FILEPROPERTY(mf.name, 'SpaceUsed') * 8)/1024.0) AS FreeMB,
    (FILEPROPERTY(mf.name, 'SpaceUsed') * 100.0 / mf.size) AS PercentUsed
FROM sys.master_files mf
WHERE mf.database_id > 4; -- Exclude system databases
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Category 4: Blocking and Deadlocks (8 Issues)**

### **Bottleneck 19: Long-Running Transactions Blocking Others**
<a id="bottleneck-19-long-running-transactions-blocking-others"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify blocking chains
SELECT 
    blocking.session_id AS BlockingSessionID,
    blocked.session_id AS BlockedSessionID,
    blocking.wait_type AS BlockingWaitType,
    blocked.wait_type AS BlockedWaitType,
    blocking.wait_time AS BlockingWaitTime,
    blocked.wait_time AS BlockedWaitTime,
    blocking.last_wait_type AS BlockingLastWaitType,
    blocked.last_wait_type AS BlockedLastWaitType,
    blocking.wait_resource AS BlockingWaitResource,
    blocked.wait_resource AS BlockedWaitResource,
    DB_NAME(blocked.database_id) AS DatabaseName,
    blocking_text.text AS BlockingQuery,
    blocked_text.text AS BlockedQuery
FROM sys.dm_exec_requests blocked
INNER JOIN sys.dm_exec_requests blocking 
    ON blocked.blocking_session_id = blocking.session_id
OUTER APPLY sys.dm_exec_sql_text(blocked.sql_handle) blocked_text
OUTER APPLY sys.dm_exec_sql_text(blocking.sql_handle) blocking_text
WHERE blocked.blocking_session_id > 0;

-- Step 2: Find open transactions
SELECT 
    s.session_id,
    s.login_name,
    s.host_name,
    s.program_name,
    t.transaction_id,
    t.transaction_begin_time,
    DATEDIFF(SECOND, t.transaction_begin_time, GETDATE()) 
        AS TransactionAge_Seconds,
    t.transaction_type,
    t.transaction_state,
    t.transaction_status,
    est.text AS QueryText
FROM sys.dm_tran_active_transactions t
INNER JOIN sys.dm_tran_session_transactions st 
    ON t.transaction_id = st.transaction_id
INNER JOIN sys.dm_exec_sessions s ON st.session_id = s.session_id
LEFT JOIN sys.dm_exec_requests r ON s.session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) est
WHERE t.transaction_begin_time < DATEADD(MINUTE, -5, GETDATE()) -- >5 min old
ORDER BY TransactionAge_Seconds DESC;

-- Step 3: Kill blocking sessions (as last resort)
-- First, try to gracefully end
KILL 55 WITH STATUSONLY; -- Check what session is doing

-- Send message to application/session
EXEC sp_send_dbmail 
    @recipients = 'dba@company.com',
    @subject = 'Blocking Session Alert',
    @body = 'Session 55 is blocking others for X minutes';

-- If necessary, kill
KILL 55;

-- Step 4: Implement query timeout
-- Set query timeout at application level
-- In connection string: "Command Timeout=30"

-- Or at query level
SET LOCK_TIMEOUT 30000; -- 30 seconds in milliseconds

-- Step 5: Use NOLOCK hint carefully (read uncommitted)
-- Only for reporting where dirty reads are acceptable
SELECT * FROM dbo.LargeTable WITH (NOLOCK)
WHERE CreatedDate > '2023-01-01';

-- Step 6: Implement row versioning
-- Enable read committed snapshot
ALTER DATABASE YourDB 
SET READ_COMMITTED_SNAPSHOT ON;

-- Or snapshot isolation
ALTER DATABASE YourDB 
SET ALLOW_SNAPSHOT_ISOLATION ON;

-- Use in transactions
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRANSACTION;
SELECT * FROM dbo.Table;
COMMIT;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 20: Deadlocks**
<a id="bottleneck-20-deadlocks"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Enable deadlock monitoring
-- Method A: Trace Flag 1222 and 1205
DBCC TRACEON (1222, -1); -- Log deadlock graphs to error log
DBCC TRACEON (1205, -1); -- Log deadlock chain information

-- Method B: Use Extended Events
CREATE EVENT SESSION [Deadlock_Monitor] ON SERVER 
ADD EVENT sqlserver.xml_deadlock_report
ADD TARGET package0.event_file(SET filename=N'C:\Monitor\Deadlock.xel')
WITH (STARTUP_STATE=ON);
GO

ALTER EVENT SESSION [Deadlock_Monitor] ON SERVER STATE = START;

-- Step 2: Read deadlock graphs from error log
EXEC sp_readerrorlog 0, 1, 'deadlock';

-- Or query Extended Events
SELECT 
    event_data.value('(event/@timestamp)[1]', 'datetime') AS DeadlockTime,
    event_data.value('(event/data[@name="database_id"]/value)[1]', 'int') 
        AS DatabaseID,
    event_data.value('(event/data[@name="deadlock_cycle_id"]/value)[1]', 'int') 
        AS DeadlockCycleID,
    event_data.query('.') AS DeadlockGraph
FROM (
    SELECT CAST(event_data AS XML) AS event_data
    FROM sys.fn_xe_file_target_read_file(
        'C:\Monitor\Deadlock*.xel',
        'C:\Monitor\Deadlock*.xem',
        NULL, NULL
    )
) AS data
WHERE event_data.value('(event/@name)[1]', 'varchar(50)') = 'xml_deadlock_report';

-- Step 3: Analyze deadlock patterns
-- Common patterns:
-- 1. Conversion deadlocks (U → X lock conversion)
-- 2. Key-order deadlocks (different access order)
-- 3. Bookmark lookup deadlocks

-- Step 4: Implement deadlock prevention strategies
-- Strategy A: Access objects in same order
-- BEFORE: 
-- Transaction 1: UPDATE TableA → UPDATE TableB
-- Transaction 2: UPDATE TableB → UPDATE TableA

-- AFTER: Both follow same order
-- Transaction 1: UPDATE TableA → UPDATE TableB
-- Transaction 2: UPDATE TableA → UPDATE TableB

-- Strategy B: Use UPDLOCK hint for select/update patterns
BEGIN TRANSACTION;
SELECT * FROM dbo.Orders WITH (UPDLOCK) 
WHERE OrderID = 100;
-- Do some processing
UPDATE dbo.Orders SET Status = 'Processed' WHERE OrderID = 100;
COMMIT;

-- Strategy C: Use row versioning isolation levels
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;

-- Strategy D: Keep transactions short
-- Extract expensive operations outside transaction

-- Step 5: Implement deadlock retry logic in application
-- C#/.NET example:
int retryCount = 0;
bool success = false;

while (!success && retryCount < 3)
{
    try
    {
        using (SqlConnection conn = new SqlConnection(connectionString))
        {
            conn.Open();
            // Execute transaction
            success = true;
        }
    }
    catch (SqlException ex)
    {
        if (ex.Number == 1205) // Deadlock
        {
            retryCount++;
            Thread.Sleep(100 * retryCount); // Exponential backoff
        }
        else
        {
            throw;
        }
    }
}
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 21: Lock Escalation**
<a id="bottleneck-21-lock-escalation"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Identify lock escalation events
SELECT 
    object_name(object_id) AS TableName,
    index_id,
    partition_number,
    escalated_lock_count,
    escalation_attempt_count
FROM sys.dm_db_index_operational_stats(
    DB_ID(), 
    OBJECT_ID('dbo.YourTable'), 
    NULL, 
    NULL
)
WHERE escalated_lock_count > 0;

-- Step 2: Monitor current locks
SELECT 
    t.name AS TableName,
    l.resource_type,
    l.resource_subtype,
    l.request_mode,
    l.request_status,
    l.request_session_id,
    st.text AS QueryText
FROM sys.dm_tran_locks l
INNER JOIN sys.tables t ON l.resource_associated_entity_id = t.object_id
LEFT JOIN sys.dm_exec_requests r ON l.request_session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) st
WHERE t.name = 'YourTable'
    AND l.resource_type = 'OBJECT'
ORDER BY l.request_session_id;

-- Step 3: Prevent lock escalation
-- Option A: Disable lock escalation at table level
ALTER TABLE dbo.LargeTable SET (LOCK_ESCALATION = DISABLE);

-- Option B: Use row or page level locks
BEGIN TRANSACTION;
UPDATE dbo.LargeTable WITH (ROWLOCK) 
SET Column = Value 
WHERE Condition;

-- Option C: Break large updates into batches
DECLARE @BatchSize INT = 1000;
DECLARE @RowsAffected INT = 1;

WHILE @RowsAffected > 0
BEGIN
    UPDATE TOP (@BatchSize) dbo.LargeTable
    SET Status = 'Processed'
    WHERE Status = 'Pending'
        AND ProcessedDate IS NULL;
    
    SET @RowsAffected = @@ROWCOUNT;
    
    -- Checkpoint to allow log truncation
    CHECKPOINT;
    
    -- Small delay to reduce contention
    WAITFOR DELAY '00:00:00.100';
END;

-- Option D: Use NOLOCK for read operations in transaction
BEGIN TRANSACTION;
-- Read with NOLOCK
SELECT * FROM dbo.LargeTable WITH (NOLOCK) WHERE Condition;
-- Update normally
UPDATE dbo.LargeTable SET Column = Value WHERE Condition;
COMMIT;

-- Step 4: Optimize queries to require fewer locks
-- Add appropriate indexes to reduce scanned rows
CREATE INDEX IX_LargeTable_Status 
ON dbo.LargeTable(Status) 
INCLUDE (ProcessedDate)
WHERE Status IN ('Pending', 'Processing');

-- Step 5: Use READ COMMITTED SNAPSHOT isolation
ALTER DATABASE YourDB SET READ_COMMITTED_SNAPSHOT ON;

-- Now reads don't take shared locks
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Category 5: Configuration-Related Bottlenecks (7 Issues)**

### **Bottleneck 22: Incorrect MAXDOP Setting**
<a id="bottleneck-22-incorrect-maxdop-setting"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check current MAXDOP setting
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'max degree of parallelism';

-- Step 2: Check NUMA configuration
SELECT 
    memory_node_id,
    online_scheduler_count,
    idle_scheduler_count,
    active_worker_count,
    runnable_tasks_count
FROM sys.dm_os_nodes
WHERE node_state_desc = 'ONLINE';

-- Step 3: Determine optimal MAXDOP
-- Rule 1: For servers with single NUMA node with <= 8 logical processors: MAXDOP = 0
-- Rule 2: For servers with single NUMA node with > 8 logical processors: MAXDOP = 8
-- Rule 3: For servers with multiple NUMA nodes: MAXDOP = # of logical processors per NUMA node (max 8)

-- Calculate automatically
DECLARE @NumaNodes INT, @CoresPerNuma INT, @LogicalCPUs INT;

SELECT @LogicalCPUs = cpu_count FROM sys.dm_os_sys_info;
SELECT @NumaNodes = COUNT(DISTINCT memory_node_id) 
FROM sys.dm_os_nodes 
WHERE node_state_desc = 'ONLINE';

SET @CoresPerNuma = @LogicalCPUs / @NumaNodes;

DECLARE @RecommendedMAXDOP INT;
IF @NumaNodes = 1
BEGIN
    IF @LogicalCPUs <= 8
        SET @RecommendedMAXDOP = 0; -- Let SQL Server decide
    ELSE
        SET @RecommendedMAXDOP = 8;
END
ELSE
BEGIN
    SET @RecommendedMAXDOP = @CoresPerNuma;
    IF @RecommendedMAXDOP > 8
        SET @RecommendedMAXDOP = 8;
END

PRINT 'Recommended MAXDOP: ' + CAST(@RecommendedMAXDOP AS VARCHAR);

-- Step 4: Set MAXDOP
EXEC sp_configure 'max degree of parallelism', @RecommendedMAXDOP;
RECONFIGURE;

-- Step 5: Set Cost Threshold for Parallelism
-- Default is 5 (too low for modern hardware)
EXEC sp_configure 'cost threshold for parallelism', 50;
RECONFIGURE;

-- Step 6: Monitor parallelism usage
SELECT 
    qs.plan_handle,
    qs.total_worker_time,
    qs.total_elapsed_time,
    qs.execution_count,
    qs.total_elapsed_time/qs.execution_count/1000 AS AvgDuration_ms,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE qp.query_plan.exist('//*[@Parallel="1"]') = 1
ORDER BY qs.total_worker_time DESC;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 23: Incorrect Memory Configuration**
<a id="bottleneck-23-incorrect-memory-configuration"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check current memory configuration
SELECT 
    physical_memory_kb/1024 AS PhysicalMemory_MB,
    virtual_memory_kb/1024 AS VirtualMemory_MB,
    committed_kb/1024 AS Committed_MB,
    committed_target_kb/1024 AS TargetCommitted_MB
FROM sys.dm_os_sys_info;

-- Step 2: Check current SQL Server memory settings
SELECT 
    name,
    value,
    value_in_use,
    description
FROM sys.configurations
WHERE name LIKE '%memory%'
ORDER BY name;

-- Step 3: Calculate optimal max server memory
-- Formula: Total RAM - (OS + Other Services + Buffer)
-- For dedicated SQL Server:
-- OS: 1-4GB (Windows Server), 512MB-2GB (Linux)
-- Other SQL components: 1-4GB (SSIS, SSRS, SSAS if on same server)
-- Buffer: 1-4GB (for OS file cache)

DECLARE @TotalRAM_MB INT = 65536; -- 64GB example
DECLARE @OS_MB INT = 4096; -- 4GB for Windows Server
DECLARE @OtherServices_MB INT = 2048; -- 2GB for other services
DECLARE @Buffer_MB INT = 2048; -- 2GB buffer
DECLARE @MaxServerMemory_MB INT;

SET @MaxServerMemory_MB = @TotalRAM_MB - @OS_MB - @OtherServices_MB - @Buffer_MB;
PRINT 'Recommended max server memory: ' + CAST(@MaxServerMemory_MB AS VARCHAR) + ' MB';

-- Step 4: Set max server memory
EXEC sp_configure 'max server memory', @MaxServerMemory_MB;
RECONFIGURE;

-- Step 5: Set min server memory (prevents paging)
-- Set to 50-75% of max server memory
DECLARE @MinServerMemory_MB INT = @MaxServerMemory_MB * 0.5;
EXEC sp_configure 'min server memory', @MinServerMemory_MB;
RECONFIGURE;

-- Step 6: Enable Lock Pages in Memory (Enterprise Edition)
-- Requires Windows policy change and SQL Server restart
-- Check if enabled:
SELECT sql_memory_model_desc FROM sys.dm_os_sys_info;

-- Step 7: Configure memory for columnstore indexes
-- Adjust memory grant percentages
ALTER SERVER CONFIGURATION 
SET PROCESS MEMORY SIZE = 70 PERCENT; -- Default is 80%

-- Step 8: Monitor memory usage
SELECT 
    type,
    SUM(pages_kb)/1024 AS Memory_MB,
    SUM(virtual_memory_reserved_kb)/1024 AS VM_Reserved_MB,
    SUM(virtual_memory_committed_kb)/1024 AS VM_Committed_MB
FROM sys.dm_os_memory_clerks
GROUP BY type
ORDER BY Memory_MB DESC;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Category 6: Index-Related Bottlenecks (7 Issues)**

### **Bottleneck 24: Index Fragmentation**
<a id="bottleneck-24-index-fragmentation"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Check index fragmentation
SELECT 
    OBJECT_SCHEMA_NAME(ips.object_id) + '.' + 
        OBJECT_NAME(ips.object_id) AS TableName,
    i.name AS IndexName,
    ips.index_type_desc,
    ips.avg_fragmentation_in_percent,
    ips.fragment_count,
    ips.avg_fragment_size_in_pages,
    ips.page_count,
    ips.record_count
FROM sys.dm_db_index_physical_stats(
    DB_ID(), 
    NULL, 
    NULL, 
    NULL, 
    'DETAILED'
) ips
INNER JOIN sys.indexes i 
    ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.avg_fragmentation_in_percent > 10 -- Fragmentation threshold
    AND ips.page_count > 1000 -- Ignore small indexes
    AND i.name IS NOT NULL -- Ignore heaps
ORDER BY ips.avg_fragmentation_in_percent DESC;

-- Step 2: Determine rebuild vs reorganize strategy
-- Reorganize: 5-30% fragmentation
-- Rebuild: >30% fragmentation

-- Step 3: Create maintenance script
DECLARE @FragmentationThreshold1 INT = 5;
DECLARE @FragmentationThreshold2 INT = 30;
DECLARE @MinPageCount INT = 1000;

DECLARE @SQL NVARCHAR(MAX) = '';

SELECT @SQL = @SQL +
    CASE 
        WHEN avg_fragmentation_in_percent BETWEEN @FragmentationThreshold1 
            AND @FragmentationThreshold2 
            AND page_count > @MinPageCount
        THEN 
            'ALTER INDEX ' + QUOTENAME(i.name) + ' ON ' + 
            QUOTENAME(OBJECT_SCHEMA_NAME(ips.object_id)) + '.' + 
            QUOTENAME(OBJECT_NAME(ips.object_id)) + 
            ' REORGANIZE;' + CHAR(13)
        WHEN avg_fragmentation_in_percent > @FragmentationThreshold2 
            AND page_count > @MinPageCount
        THEN 
            'ALTER INDEX ' + QUOTENAME(i.name) + ' ON ' + 
            QUOTENAME(OBJECT_SCHEMA_NAME(ips.object_id)) + '.' + 
            QUOTENAME(OBJECT_NAME(ips.object_id)) + 
            ' REBUILD WITH (ONLINE = ON, MAXDOP = 4);' + CHAR(13)
        ELSE ''
    END
FROM sys.dm_db_index_physical_stats(
    DB_ID(), 
    NULL, 
    NULL, 
    NULL, 
    'LIMITED'
) ips
INNER JOIN sys.indexes i 
    ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.avg_fragmentation_in_percent > @FragmentationThreshold1
    AND ips.page_count > @MinPageCount
    AND i.name IS NOT NULL;

-- Execute the generated script
EXEC sp_executesql @SQL;

-- Step 4: Implement Ola Hallengren's Index Maintenance
-- Download from: https://ola.hallengren.com
-- Schedule daily during maintenance window

-- Step 5: Monitor fragmentation trends
CREATE TABLE dbo.IndexFragmentationHistory (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    CaptureDate DATETIME DEFAULT GETDATE(),
    TableName NVARCHAR(128),
    IndexName NVARCHAR(128),
    FragmentationPercent DECIMAL(5,2),
    PageCount INT,
    RebuildDate DATETIME NULL
);

-- Schedule this weekly
INSERT INTO dbo.IndexFragmentationHistory 
    (TableName, IndexName, FragmentationPercent, PageCount)
SELECT 
    OBJECT_SCHEMA_NAME(ips.object_id) + '.' + 
        OBJECT_NAME(ips.object_id) AS TableName,
    i.name AS IndexName,
    ips.avg_fragmentation_in_percent,
    ips.page_count
FROM sys.dm_db_index_physical_stats(
    DB_ID(), 
    NULL, 
    NULL, 
    NULL, 
    'LIMITED'
) ips
INNER JOIN sys.indexes i 
    ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.avg_fragmentation_in_percent > 5
    AND ips.page_count > 1000;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

### **Bottleneck 25: Missing Indexes**
<a id="bottleneck-25-missing-indexes"></a>
**Step-by-Step Resolution:**
```sql
-- Step 1: Comprehensive missing index analysis
WITH IndexRecommendations AS (
    SELECT 
        migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) 
            * (migs.user_seeks + migs.user_scans) AS improvement_measure,
        DB_NAME(mid.database_id) AS DatabaseName,
        OBJECT_NAME(mid.object_id, mid.database_id) AS TableName,
        'CREATE INDEX [IX_' + OBJECT_NAME(mid.object_id, mid.database_id) + '_' 
            + REPLACE(REPLACE(REPLACE(
                ISNULL(mid.equality_columns, ''), ', ', '_'), 
                '[', ''), ']', '') 
            + CASE WHEN mid.equality_columns IS NOT NULL 
                AND mid.inequality_columns IS NOT NULL THEN '_' 
              ELSE '' END 
            + REPLACE(REPLACE(REPLACE(
                ISNULL(mid.inequality_columns, ''), ', ', '_'), 
                '[', ''), ']', '') 
            + ']' 
        + ' ON ' + mid.statement 
        + ' (' + ISNULL(mid.equality_columns, '') 
            + CASE WHEN mid.equality_columns IS NOT NULL 
                AND mid.inequality_columns IS NOT NULL THEN ',' 
              ELSE '' END 
            + ISNULL(mid.inequality_columns, '') 
            + ')' 
        + ISNULL(' INCLUDE (' + mid.included_columns + ')', '') 
            AS create_index_statement,
        migs.user_seeks,
        migs.user_scans,
        migs.avg_user_impact,
        migs.avg_total_user_cost
    FROM sys.dm_db_missing_index_groups mig
    INNER JOIN sys.dm_db_missing_index_group_stats migs 
        ON migs.group_handle = mig.index_group_handle
    INNER JOIN sys.dm_db_missing_index_details mid 
        ON mig.index_handle = mid.index_handle
    WHERE migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) 
        * (migs.user_seeks + migs.user_scans) > 10
)
SELECT TOP 50
    improvement_measure,
    DatabaseName,
    TableName,
    create_index_statement,
    user_seeks,
    user_scans,
    avg_user_impact,
    avg_total_user_cost
FROM IndexRecommendations
ORDER BY improvement_measure DESC;

-- Step 2: Analyze existing indexes before creating new ones
SELECT 
    t.name AS TableName,
    i.name AS IndexName,
    i.type_desc,
    i.is_unique,
    i.is_primary_key,
    i.fill_factor,
    STATS_DATE(i.object_id, i.index_id) AS StatsLastUpdated,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates,
    s.last_user_seek,
    s.last_user_scan
FROM sys.tables t
INNER JOIN sys.indexes i ON t.object_id = i.object_id
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id AND i.index_id = s.index_id
WHERE t.is_ms_shipped = 0
    AND i.name IS NOT NULL
ORDER BY t.name, i.name;

-- Step 3: Create missing indexes with best practices
-- Example 1: Composite index with includes
CREATE INDEX IX_Orders_CustomerID_OrderDate 
ON dbo.Orders (CustomerID, OrderDate DESC)
INCLUDE (TotalAmount, Status)
WITH (FILLFACTOR = 90, ONLINE = ON);

-- Example 2: Filtered index for specific queries
CREATE INDEX IX_Orders_Active_Recent 
ON dbo.Orders (CustomerID, OrderDate)
INCLUDE (TotalAmount)
WHERE Status = 'Active' 
    AND OrderDate > DATEADD(MONTH, -6, GETDATE());

-- Example 3: Columnstore index for analytics
CREATE COLUMNSTORE INDEX IX_Orders_Columnstore 
ON dbo.Orders (
    OrderID,
    CustomerID,
    OrderDate,
    TotalAmount,
    ProductID,
    Quantity,
    Status
);

-- Step 4: Monitor index usage after creation
-- Wait 24-48 hours, then check usage
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates,
    CASE 
        WHEN s.user_seeks + s.user_scans = 0 THEN 0
        ELSE CAST(s.user_updates * 1.0 / 
            (s.user_seeks + s.user_scans + 1) AS DECIMAL(10,2))
    END AS UpdateToReadRatio
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id AND i.index_id = s.index_id
WHERE i.name LIKE 'IX_%' -- Your new indexes
    AND OBJECT_NAME(i.object_id) = 'Orders'
ORDER BY s.user_seeks + s.user_scans DESC;

-- Step 5: Remove unused indexes (maintenance overhead)
-- Identify indexes with no reads
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc,
    (SUM(s.user_seeks + s.user_scans + s.user_lookups)) AS TotalReads,
    SUM(s.user_updates) AS TotalWrites
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id AND i.index_id = s.index_id
WHERE i.object_id > 100
    AND i.type_desc IN ('NONCLUSTERED', 'CLUSTERED')
    AND i.is_primary_key = 0
    AND i.is_unique_constraint = 0
    AND DB_NAME(s.database_id) = DB_NAME()
GROUP BY i.object_id, i.name, i.type_desc
HAVING SUM(s.user_seeks + s.user_scans + s.user_lookups) = 0
    AND SUM(s.user_updates) > 0 -- Being maintained but not used
ORDER BY TableName, IndexName;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Quick Reference: Top 50 Bottlenecks Summary**
<a id="quick-reference-top-50-bottlenecks-summary"></a>

### **CPU-Related (10):**
1. Poorly written queries
2. Parameter sniffing
3. Missing indexes
4. Outdated statistics
5. CXPACKET waits
6. Excessive compilation
7. Inefficient joins
8. Scalar UDF performance
9. Cursor abuse
10. Non-SARGable queries

### **Memory-Related (8):**
11. Low Page Life Expectancy
12. Memory grant spills
13. Plan cache bloat
14. Small buffer pool
15. Memory pressure from other processes
16. Inefficient memory grants
17. Columnstore memory pressure
18. CLR memory usage

### **I/O-Related (10):**
19. High disk latency
20. TempDB contention
21. Transaction log growth
22. Auto-growth during peak
23. RAID configuration issues
24. SAN latency
25. File fragmentation
26. Backup I/O contention
27. Checkpoint I/O spikes
28. Read-ahead inefficiencies

### **Blocking/Deadlocks (8):**
29. Long-running transactions
30. Deadlocks
31. Lock escalation
32. Page latch contention
33. Transaction isolation levels
34. Missing row-level locks
35. Application lock timeouts
36. Snapshot isolation overhead

### **Configuration (7):**
37. Incorrect MAXDOP
38. Incorrect memory settings
39. Cost threshold too low
40. Max worker threads
41. Backup compression
42. Trace flags missing
43. Instant file initialization

### **Index-Related (7):**
44. Index fragmentation
45. Missing indexes
46. Duplicate indexes
47. Unused indexes
48. Invalid indexes
49. Index key column order
50. Include column bloat
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Performance Tuning Checklist**
<a id="performance-tuning-checklist"></a>

### **Daily Monitoring:**
```sql
-- 1. Check wait stats
SELECT * FROM sys.dm_os_wait_stats ORDER BY wait_time_ms DESC;

-- 2. Check blocking
EXEC sp_whoisactive; -- Adam Machanic's script

-- 3. Check CPU/Memory pressure
SELECT * FROM sys.dm_os_performance_counters 
WHERE counter_name IN ('Page life expectancy', 'Batch Requests/sec');

-- 4. Check disk latency
SELECT * FROM sys.dm_io_virtual_file_stats(NULL, NULL);
```

### **Weekly Maintenance:**
1. Update statistics on modified tables
2. Check index fragmentation > 30%
3. Review error logs for issues
4. Check disk space usage
5. Review performance baseline deviations

### **Monthly Tasks:**
1. Comprehensive index analysis
2. Update maintenance plans
3. Review backup/restore strategy
4. Capacity planning review
5. Performance trend analysis
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

## **Emergency Performance Troubleshooting Script**
<a id="emergency-performance-troubleshooting-script"></a>

```sql
-- When server is slow, run this immediately:
-- 1. Check current activity
EXEC sp_who2;
EXEC sp_lock;

-- 2. Check wait stats
SELECT TOP 10 
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    signal_wait_time_ms
FROM sys.dm_os_wait_stats
ORDER BY wait_time_ms DESC;

-- 3. Check running queries
SELECT 
    r.session_id,
    r.status,
    r.command,
    r.cpu_time,
    r.total_elapsed_time,
    r.reads,
    r.writes,
    r.logical_reads,
    t.text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50
ORDER BY r.cpu_time DESC;

-- 4. Check blocking chain
SELECT 
    blocking.session_id AS BlockingSessionID,
    blocked.session_id AS BlockedSessionID,
    blocking_text.text AS BlockingQuery,
    blocked_text.text AS BlockedQuery
FROM sys.dm_exec_requests blocked
INNER JOIN sys.dm_exec_requests blocking 
    ON blocked.blocking_session_id = blocking.session_id
OUTER APPLY sys.dm_exec_sql_text(blocked.sql_handle) blocked_text
OUTER APPLY sys.dm_exec_sql_text(blocking.sql_handle) blocking_text
WHERE blocked.blocking_session_id > 0;
```
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*

---

**Theoretical Conclusion:** Performance tuning embodies the *systems thinking* approach—recognizing that databases are complex adaptive systems where components interact in non-linear ways. The *law of diminishing returns* applies: initial optimizations yield significant gains, but further improvements become progressively harder. Successful tuning requires balancing *exploration* (trying new approaches) with *exploitation* (refining known solutions), following the *scientific method* through hypothesis testing and empirical validation. Ultimately, performance optimization is an ongoing process of measurement, analysis, and refinement in response to changing workloads and business requirements.
*[Back to Table of Contents](#table-of-contents-with-hyperlinks)*