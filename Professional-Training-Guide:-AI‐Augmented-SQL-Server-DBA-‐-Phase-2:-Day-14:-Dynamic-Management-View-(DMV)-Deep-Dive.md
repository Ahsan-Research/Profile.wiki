# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 2: Day 14: Dynamic Management View (DMV) Deep Dive

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Days 1-13, familiarity with SQL Server wait statistics.
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

## 📋 Module & Learning Objectives

**Module Objective:** Empower DBAs to instantly generate complex, multi-layered diagnostic queries against SQL Server's Dynamic Management Views (DMVs) using natural language, enabling rapid triage of CPU, memory, and blocking bottlenecks.

By the end of this module, you will be able to:
1. **Articulate** the difference between instance-wide aggregate DMVs (`sys.dm_os_wait_stats`) and point-in-time session DMVs (`sys.dm_exec_requests`).
2. **Construct** sophisticated natural language prompts that force Copilot to correctly link relational DMVs using `CROSS APPLY` and DMFs (Dynamic Management Functions).
3. **Enforce** diagnostic best practices by instructing AI to automatically filter out benign system background processes (SPID < 50) and benign wait types.
4. **Diagnose** AI structural hallucinations, such as attempting to directly join incompatible DMV granularities.
5. **Validate** the generated diagnostic script against a live server to identify active high-CPU sessions and their associated blocking chains.

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Azure Data Studio (v1.48+) or SSMS v19+ |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **SQL Server Engine** | SQL Server 2012+ or Azure SQL Database |
| **Network** | Outbound HTTPS to `api.github.com` |
| **OS** | Windows, macOS, or Linux |

> 🇪🇺 **European Compliance Callout (GDPR):** When using DMVs like `sys.dm_exec_sql_text` to troubleshoot active queries, the output will contain the literal T-SQL text executed by users. This text often contains raw PII in the `WHERE` or `VALUES` clauses. **Never copy raw DMV output containing user data into an LLM prompt.** We only ask the AI to write the *diagnostic query*, we do not feed the *live user data* back to it.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** For incident response in highly regulated environments, diagnostic scripts should be standardized, peer-reviewed, and stored in source control. Today, we will use AI to draft these scripts, which you must then validate and commit to your enterprise repo. Ad-hoc "guessing" during a Sev-1 outage violates availability and change control standards.

## 📖 Section 1: Theory – The Database EKG

Welcome back, everyone. Take your seats. Today, we are learning how to read the vital signs of SQL Server using Dynamic Management Views (DMVs).

DMVs are in-memory views that expose the internal state of the SQL Server engine. They are our primary weapon during a Sev-1 outage. But there is a catch: the data is highly normalized. To get a clear picture of an active query, you have to join a session view, to a request view, to a SQL text function, to an execution plan function.

Memorizing these massive `CROSS APPLY` queries is tedious. This is exactly where AI shines. 

However, we must understand the *grain* of the data to catch the AI when it makes a mistake.

```text
┌─────────────────────────────────────────────────────────────┐
│ THE DMV HIERARCHY (What Copilot needs to navigate)          │
│                                                             │
│  [Who is connected?]                                        │
│  sys.dm_exec_sessions (SPID, Login, Status)                 │
│         │                                                   │
│         ▼ INNER JOIN                                        │
│  [What are they doing RIGHT NOW?]                           │
│  sys.dm_exec_requests (CPU_time, Wait_Type, sql_handle)     │
│         │                                                   │
│         ▼ CROSS APPLY                                       │
│  [What is the code?]                                        │
│  sys.dm_exec_sql_text(sql_handle)                           │
│         │                                                   │
│         ▼ CROSS APPLY                                       │
│  [What is the execution plan?]                              │
│  sys.dm_exec_query_plan(plan_handle)                        │
└─────────────────────────────────────────────────────────────┘
```

> 🎙 **Instructor Field Note:** Years ago, a junior DBA was investigating high CPU on our primary trading database. He wrote a quick DMV query, saw a session with massive wait times, and killed it. The problem? He didn't filter out system sessions. He killed the Log Writer thread. The entire database engine immediately shut down to protect data integrity. We were down for 45 minutes during peak trading. **Rule #1 of DMVs: Always filter `session_id > 50`!** Let's make sure our AI knows this rule.

## 🎯 Section 2: Copilot Focus – Natural Language to T-SQL Diagnostics

Generating DMV scripts with Copilot requires precise nouns. If you just ask, "Write a query to find slow things," it will write garbage. You must explicitly name the domains you want: "Sessions, Requests, SQL Text, and Wait Types."

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **DMF Invocation** | `"Extract the sql_text using the handle"` | Forcing Copilot to use `CROSS APPLY sys.dm_exec_sql_text` instead of just returning the binary handle. |
| **System Filtering** | `"Exclude background processes"` | Ensures the AI adds `WHERE session_id > 50`. |
| **Wait Type Exclusions** | `"Filter out benign waits like SLEEP_TASK"` | Prevents the diagnostic output from being flooded with idle connections. |

### Enterprise DBA Workspace Organization

```text
Diagnostics-Workspace/
├── Baselines/
│   └── 01_Index_Usage_Stats.sql   <-- AI-generated index audit
└── Active_Troubleshooting/
    ├── 02_Live_Blocking_Chain.sql <-- Real-time blocking analysis
    └── 03_High_CPU_Waits.sql      <-- Our Lab 14 script
```

## 🔬 Section 3: LAB 14 – Hands-on Laboratory

A massive spike in CPU has just triggered an alert on your monitoring dashboard. You need a script *immediately* to find out who is burning CPU, what their code is, and if they are blocking anyone else.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Use Copilot Chat to generate a highly complex, multi-layered DMV diagnostic query that correlates CPU usage, wait types, and blocking sessions. |
| **Target Instance** | Local Developer Edition or Azure SQL |
| **Duration** | 90 Minutes |
| **Deliverables** | A deployable, enterprise-grade T-SQL diagnostic script. |

### Step 1: The Panic Prompt

Open Copilot Chat (`Ctrl+Alt+I`). You are in a rush, so you feed it the exact business requirement. Type this exact prompt:

> *"Acting as a Senior SQL Server Escalation DBA, write a comprehensive DMV query that correlates active high-CPU sessions with their current wait types. The output MUST show: session_id, full query text, wait type, wait time in ms, total CPU time, and blocking session ID. Ignore sleeping sessions and system sessions (SPID <= 50). Sort by CPU time descending."*

### Step 2: Review the AI's Output

Copilot will generate a script. Do not execute it yet! Look closely at the code in the chat window.

> 🔍 **Pause & Inspect Checkpoint:**
> 1. Look at the `FROM` clause. Did it join `sys.dm_exec_requests` to `sys.dm_exec_sessions`? 
> 2. Look at how it retrieved the query text. Did it use `CROSS APPLY sys.dm_exec_sql_text(req.sql_handle)`? 
> 3. *The Hallucination Test:* Did the AI try to join `sys.dm_os_wait_stats`? If it did, it failed! `dm_os_wait_stats` is an instance-wide historical aggregate; you cannot join it directly to a live session ID. The live wait type is found directly inside `sys.dm_exec_requests.wait_type`. 
> 4. *Raise your hand if your AI hallucinated an invalid join.* (If it did, correct it in chat: *"Do not join to dm_os_wait_stats. Use the wait_type column inside dm_exec_requests."*)

### Step 3: Execute and Test the Script

Create a new file called `03_High_CPU_Waits.sql` and paste your validated code. It should look somewhat similar to this:

```sql
SELECT 
    r.session_id,
    s.login_name,
    r.status,
    t.text AS full_query_text,
    r.wait_type,
    r.wait_time,
    r.cpu_time,
    r.blocking_session_id
FROM sys.dm_exec_requests r
INNER JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE s.is_user_process = 1 -- Filters out system SPIDs (usually > 50)
  AND r.status <> 'sleeping'
ORDER BY r.cpu_time DESC;
```

Execute this against your test instance. Unless you have an active workload running, it might only return your current SPID. 

> ⚡ **Lab Micro-Challenge:** Let's upgrade this script. When a query is running, `sys.dm_exec_sql_text` returns the *entire* stored procedure, which might be 2,000 lines long. We only want the *exact statement* executing right now. Ask Copilot: *"Update this script to calculate and extract the exact statement executing using statement_start_offset and statement_end_offset from dm_exec_requests."* Watch the complex math it generates!

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Generating diagnostic scripts with AI is fast, but it requires deep architectural knowledge to verify.

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **AI joins `dm_os_wait_stats` to `dm_exec_requests`** | AI confuses historical instance waits with live session waits. | Correct the AI: *"Extract wait_type directly from dm_exec_requests, do not join to historical wait stats."* |
| **Output shows irrelevant background tasks** | AI forgot to filter system SPIDs. | Prompt: *"Ensure the script explicitly filters for is_user_process = 1 or session_id > 50."* |
| **Missing Blocking Context** | AI didn't include `blocking_session_id`. | Prompt: *"Ensure blocking_session_id is selected from dm_exec_requests to identify lead blockers."* |
| **Result is entirely NULL text** | Missing the DMF invocation. | Prompt: *"You must use CROSS APPLY sys.dm_exec_sql_text to resolve the sql_handle into plain text."* |

## ✅ Section 5: Day 14 Verification Checklist

Verify your mastery of AI-assisted DMV querying:

- [ ] I successfully prompted Copilot to generate a multi-DMV `SELECT` statement.
- [ ] I verified the AI correctly used `CROSS APPLY` for `sys.dm_exec_sql_text`.
- [ ] I ensured the script filtered out system background processes (`is_user_process = 1`).
- [ ] I identified whether the AI attempted to incorrectly join aggregate wait stats to live session requests.
- [ ] I successfully executed the diagnostic query on a live instance without syntax errors.

## 🔮 What's Next: Day 15 Preview

Tomorrow is the final day of Phase 2! We are going to tie everything we've learned about performance tuning, deadlocks, and DMVs together.

In **Day 15: Concurrency and Isolation Levels**, we will use Copilot to analyze our workload and recommend isolation level changes. We will safely refactor applications to use `READ COMMITTED SNAPSHOT ISOLATION (RCSI)` and learn how to have the AI write the rollback validation scripts.

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*