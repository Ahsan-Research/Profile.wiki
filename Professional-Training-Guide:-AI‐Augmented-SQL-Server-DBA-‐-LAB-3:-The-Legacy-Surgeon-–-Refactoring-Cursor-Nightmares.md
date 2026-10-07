# Professional Training Guide: AI-Augmented SQL Server DBA

## LAB 3: The Legacy Surgeon – Refactoring Cursor Nightmares

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1 & 2. Deep understanding of SQL Server `STATISTICS IO`, execution plans, Window Functions, and Common Table Expressions (CTEs).  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Empower senior DBAs to utilize AI to safely deconstruct, comprehend, and refactor monolithic, undocumented procedural T-SQL (cursors/loops) into highly optimized, set-based architectures.

By the end of this session, you will be able to:
- **Articulate** the performance penalties of RBAR (Row-By-Agonizing-Row) processing and how LLMs map procedural logic to declarative sets.
- **Construct** iterative Copilot prompts that first decipher legacy business logic in plain English before attempting code transformation.
- **Enforce** strict syntax standards by directing the AI to implement `TRY/CATCH` blocks, Window Functions, and CTEs.
- **Diagnose** functional regressions in AI-generated code by tracking data state changes step-by-step.
- **Validate** the physical engine benefits of the refactored code by benchmarking logical reads and CPU time using `SET STATISTICS IO, TIME ON`.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) or Azure Data Studio with GitHub Copilot extension installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise). |
| **SQL Server Engine** | SQL Server 2019/2022 (Developer Edition) or Azure SQL Database. |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com`. |
| **OS** | Windows 10/11 / Server 2022, or macOS/Linux for cross-platform DBAs. |

🇪🇺 **European Compliance Callout (GDPR):** Legacy stored procedures often contain hardcoded references to PII logic (e.g., `IF @EmployeeName = 'John Doe'`). Scrub your legacy procedures of hardcoded identities or specific financial thresholds before highlighting the code and sending it to the Copilot context window via `#selection`.

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Refactoring a SOX-in-scope financial calculation procedure changes the architectural execution, even if the math remains the same. You must retain the original Copilot chat transcripts ("Chain of Thought") as artifacts for your Change Advisory Board (CAB) to prove the transformation logic did not alter the intended financial output.

---

## 📖 Section 1: Theory – RBAR vs. Set-Based Reality

Welcome back to the classroom, everyone. Grab a seat. Today, we put on our surgical gloves. 

Raise your hand if you've ever inherited an undocumented, 1,000-line stored procedure written ten years ago by a developer who thought SQL was just C# with tables. You open it up and immediately see `DECLARE my_cursor CURSOR...` followed by 300 lines of `FETCH NEXT`, nested loops, and temporary table thrashing. 

We call this RBAR: Row-By-Agonizing-Row. The relational engine hates it. It saturates `tempdb`, spikes the CPU, and kills concurrency. But we are terrified to touch it because we don't understand the undocumented business logic buried inside the loop. 

This is where your AI Co-Pilot transitions from a "code generator" to an "architectural editor." We are going to use the AI to translate the loop into plain English, and then rewrite it into declarative, set-based T-SQL.

Here is the workflow:

```text
[ Legacy 1,000-Line Procedure ] -> Loaded in IDE
       |
       v
[ AI Context: #selection ] -> Highlight the Cursor Block
       |
       v
[ Prompt 1: /explain ] -> AI outputs business rules in plain English
       |
       v
[ Prompt 2: Refactor ] -> AI generates set-based CTE / Window Function
       |
       v
[ SSMS / ADS Execution ] -> Benchmark old vs new with STATISTICS IO
```

> 🎙️ **Instructor Field Note**  
> Three years ago, we had an "end-of-month billing calculation" that took 14 hours to run. It was a massive nested cursor. We fed it to an LLM, asked for a set-based rewrite, and it gave us a beautiful query utilizing `SUM() OVER(PARTITION BY...)`. The runtime dropped from 14 hours to 12 seconds. We felt like gods. Then accounting called. The AI had subtly mishandled a `NULL` coalescence rule deep in an `IF` statement inside the old cursor. We under-billed clients by $40,000. **Never, ever trust the AI's translation of business rules without rigorous A/B testing on boundary data.**

---

## 🎯 Section 2: Copilot Focus – Deconstruction & Translation

When dealing with massive legacy scripts, you cannot ask the AI to rewrite the whole file at once. You will hit token limits, and the AI will hallucinate. You must use the `#selection` marker.

### Copilot Context Markers & Keywords

| Feature / Marker | Syntax / Usage | DBA Practical Use Case |
| :--- | :--- | :--- |
| **Focus Highlight** | `#selection` | Forces Copilot to read only the highlighted 200 lines of the cursor, ignoring the 800 lines of parameters and logging around it. |
| **Code Comprehension** | `/explain` | Translates messy procedural T-SQL into a bulleted list of business requirements. |
| **Architectural Directives** | `Rewrite using Window Functions` | Explicitly bans the AI from writing a `WHILE` loop and forces modern T-SQL constructs. |

### Enterprise-Grade Workspace Structure

```text
📂 dba-legacy-refactor
 ┣ 📂 original_code
 ┃ ┗ 📜 sp_CalculateMonthlyTotals_Legacy.sql
 ┣ 📂 ai_translations
 ┃ ┗ 📜 logic_explanation.md
 ┗ 📂 refactored_code
   ┗ 📜 sp_CalculateMonthlyTotals_V2.sql
```

---

## 🔬 Section 3: LAB 3 – Hands-on Laboratory

Alright, open Azure Data Studio or VS Code. We are going to surgically remove a cursor. 

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| Deconstruct & Refactor Cursor | Sandbox Instance | 90 Minutes | 1 Plain-English Spec, 1 Set-Based Script, 1 I/O Benchmark |

### Step 1: Stage the Legacy Nightmare
Run this script in your sandbox to create our "legacy" table and populate it with dummy data. Then, review the awful cursor code below it.

```sql
-- The Setup (Run this)
CREATE TABLE AccountTransactions (
    TxID INT IDENTITY(1,1) PRIMARY KEY,
    AccountID INT,
    TxDate DATETIME,
    Amount DECIMAL(10,2)
);
GO
INSERT INTO AccountTransactions (AccountID, TxDate, Amount)
SELECT TOP (10000) 
    ABS(CHECKSUM(NEWID())) % 50, GETDATE() - (ABS(CHECKSUM(NEWID())) % 1000), (ABS(CHECKSUM(NEWID())) % 1000) - 500
FROM sys.all_columns c1 CROSS JOIN sys.all_columns c2;
GO

-- The Legacy Cursor (Save as legacy_cursor.sql)
-- GOAL: Calculate running total per account.
DECLARE @AccID INT, @TxAmt DECIMAL(10,2), @RunTotal DECIMAL(10,2)
DECLARE @CurrentAcc INT = -1
CREATE TABLE #TempTotals (AccountID INT, TxAmount DECIMAL(10,2), RunningTotal DECIMAL(10,2))

DECLARE cur CURSOR LOCAL FAST_FORWARD FOR 
SELECT AccountID, Amount FROM AccountTransactions ORDER BY AccountID, TxDate
OPEN cur
FETCH NEXT FROM cur INTO @AccID, @TxAmt
WHILE @@FETCH_STATUS = 0
BEGIN
    IF @CurrentAcc <> @AccID
    BEGIN
        SET @RunTotal = 0
        SET @CurrentAcc = @AccID
    END
    SET @RunTotal = @RunTotal + @TxAmt
    INSERT INTO #TempTotals VALUES (@AccID, @TxAmt, @RunTotal)
    FETCH NEXT FROM cur INTO @AccID, @TxAmt
END
CLOSE cur; DEALLOCATE cur;
SELECT * FROM #TempTotals;
DROP TABLE #TempTotals;
```

### Step 2: Extract the Business Logic
Highlight the entire cursor block in your IDE. Open Copilot Chat.

> **Prompt:** `@workspace Read the #selection. Explain the exact business logic this procedural T-SQL is attempting to accomplish in plain English. Break it down step-by-step so a non-technical project manager can understand it.`

Read the output. It should correctly identify that this is calculating a "running total partitioned by AccountID, ordered by Transaction Date."

### Step 3: The Surgical Rewrite
Now, keep the text highlighted and give the architectural directive.

> **Prompt:** `Based on the business logic you just identified, rewrite this #selection as a single, set-based T-SQL query. You must use modern Window Functions (e.g., SUM OVER). Do not use cursors, WHILE loops, or temporary tables. Wrap the final query in a standard TRY/CATCH block.`

🔍 **Pause & Inspect Checkpoint**
Before you hit Tab, pause for 5 seconds. Look at the code.
- Did the AI use `SUM(Amount) OVER (PARTITION BY AccountID ORDER BY TxDate)`?
- Did it remove the `#TempTotals` table completely?
- Did it wrap it cleanly in `BEGIN TRY...END TRY`?

### Step 4: Benchmark the Reality
Now, let's prove the AI is right. Open a new SSMS window. 

Run `SET STATISTICS IO, TIME ON;` at the top.
Execute the old cursor script. Look at the Messages tab. You will see thousands of logical reads.
Now, execute the AI's set-based rewrite:

```sql
BEGIN TRY
    SELECT 
        AccountID, 
        Amount AS TxAmount, 
        SUM(Amount) OVER (PARTITION BY AccountID ORDER BY TxDate ROWS UNBOUNDED PRECEDING) AS RunningTotal
    FROM AccountTransactions;
END TRY
BEGIN CATCH
    PRINT ERROR_MESSAGE();
END CATCH
```
Look at the Messages tab again. One scan, vastly fewer logical reads, and zero `tempdb` thrashing.

⚡ **Lab Micro-Challenge**
Finished early? Ask Copilot to refactor its own set-based query to use a Common Table Expression (CTE) to filter the results, showing *only* accounts where the final running total is negative.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **AI rewrite drops complex IF/ELSE logic** | Token truncation or deep nesting inside the cursor confused the LLM. | Ask Copilot to explicitly list all `IF` conditions from the cursor and map them to a `CASE` expression. |
| **"Windowed functions do not support..."** | AI hallucinated invalid syntax for `ORDER BY` inside an aggregate. | Remind the AI to strictly adhere to SQL Server 2022 Window Function compatibility guidelines. |
| **Massive tempdb bloat during rewrite execution** | The set-based query lacks supporting indexes for the `PARTITION BY` and `ORDER BY` clauses. | Prompt AI: "Generate the optimal supporting index for this window function query." |
| **Logic translation is completely wrong** | You highlighted 1,500 lines at once. | Break the procedure into smaller logical chunks. Use `/explain` on one block at a time. |
| **A/B Testing shows mismatched row counts** | The legacy cursor filtered `NULL` values silently; the set-based query includes them. | Always use `EXCEPT` clauses to compare old cursor outputs vs. new set-based outputs during testing. |

---

## ✅ Section 5: Day 3 Verification Checklist

- [ ] I can explain why Window Functions are architecturally superior to cursors for calculating running totals.
- [ ] I successfully used the `#selection` marker to focus Copilot on a specific block of bad code.
- [ ] I utilized the `/explain` command to verify business logic before attempting a code rewrite.
- [ ] I validated the performance improvements of the AI's code using `SET STATISTICS IO ON`.
- [ ] I understand the absolute necessity of boundary and A/B testing when replacing legacy business logic.

---

## 🔮 What's Next: Day 4 Preview

Tomorrow, we pivot to Disaster Recovery. In **Day 4: AI-Driven Corruption Analysis & Page Restores**, we will use Copilot to parse dense `DBCC CHECKDB` error logs, identify exactly which pages are torn, and auto-generate the exact, surgical page-level restore commands required to bring the database back online without a full file restore.

*Homework:* Familiarize yourself with the syntax for page-level restores in T-SQL, and ensure you have a full backup file ready in your sandbox.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*