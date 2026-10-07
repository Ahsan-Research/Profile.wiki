# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 29: Taking the Backlog to Zero

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Familiarity with Deadlock XML graphs, Execution Plans, stored procedure tuning, and Jira/ServiceNow queue management.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Equip senior DBAs to systematically annihilate chronic technical debt using a multi-prompt AI orchestration workflow, safely transforming weeks of backlog tickets into a few hours of supervised, high-yield engineering.

By the end of this session, you will be able to:
- **Articulate** the AI Orchestrator workflow (Context Injection -> Writer Agent -> Auditor Agent -> Human Review) for complex database troubleshooting.
- **Construct** specialized Copilot prompts that isolate root causes within dense Deadlock XML graphs and obfuscated legacy SSRS procedures.
- **Enforce** the "Auditor Agent" pattern, forcing the LLM to critique its own generated solutions before you ever test them.
- **Diagnose** multi-layered performance issues by linking missing index requests directly to the underlying workload execution plans.
- **Validate** the cost/benefit ratio of AI-assisted technical debt reduction by tracking elapsed resolution time and compute impact.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) or Azure Data Studio with GitHub Copilot extension installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise preferred). |
| **SQL Server Engine** | SQL Server 2019/2022 or Azure SQL Database. |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com`. |
| **OS** | Windows 11 / Server 2022, or macOS/Linux for cross-platform DBAs. |

🇪🇺 **European Compliance Callout (GDPR):** Deadlock XMLs and SSRS report parameters are notorious for capturing live PII (e.g., `@PatientID`, `@CreditCardHash`). You must aggressively scrub these parameter values from your `*.xdl` and `*.sql` files before passing them into the Copilot context window. 

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Closing a backlog ticket with AI-generated code still requires standard Change Advisory Board (CAB) approval for SOX-in-scope databases. Ensure your commit messages clearly document that an AI-assisted analysis was performed, accompanied by the human DBA's validation checklist.

---

## 📖 Section 1: Theory – Systematically Clearing Technical Debt

Alright folks, settle in. Today we are tackling the monster under the bed: the DBA Backlog. 

Every enterprise data team has one. It's the graveyard of "good intentions"—the low-priority deadlocks that happen at 2 AM on Sundays, the missing index requests from developers that lack context, and the legacy SSRS reports that take 45 seconds to render. We ignore them because analyzing them takes hours, and we barely have time to keep the lights on.

Today, we change the math. We are going to use AI to process these tickets in bulk. But we aren't just going to ask Copilot to "fix it." We are going to employ the **AI Orchestrator Workflow**. This means you simulate a two-person team inside the LLM: a Junior DBA (Writer Agent) who proposes the fix, and a Senior DBA (Auditor Agent) who attempts to tear the fix apart. 

Here is the deterministic flow:

```text
[ Jira/ServiceNow Backlog ] -> Export Ticket Data (XML, SQL, Logs)
       |
       v
[ Context Injection ] -> Clean files loaded into VS Code Workspace
       |
       v
[ 1. Writer Agent Prompt ] -> "Analyze this deadlock XML and propose a fix."
       |
       v
[ 2. Auditor Agent Prompt ] -> "Act as a Senior DBA. Critique the proposed fix. 
                                What are the negative side effects on tempdb or locks?"
       |
       v
[ Human Review ] -> You make the final call, apply the fix, and track the time saved.
```

> 🎙️ **Instructor Field Note**  
> Early in my AI journey, a developer submitted a ticket for a missing index. I blindly fed the dynamic management view (DMV) recommendation to an LLM and told it to write the `CREATE INDEX` script. It did. I deployed it. What the LLM didn't know—because I didn't enforce the Auditor Agent step—was that the table had 4 billion rows and 600 inserts a second. The new index caused massive PAGEIOLATCH_EX contention and brought the app down. **Never let the Writer Agent deploy code without the Auditor Agent cross-examining it first.**

---

## 🎯 Section 2: Copilot Focus – Multi-Agent Prompting

To clear the backlog effectively, you must master role-playing within the Copilot chat. 

### Copilot Context Markers & Keywords

| Feature / Syntax | DBA Practical Use Case |
| :--- | :--- |
| `#file:deadlock_graph.xdl` | Injecting raw XML directly into the context window for lock analysis. |
| `@workspace /explain` | Asking Copilot to break down a 2,000-line legacy SSRS stored procedure. |
| `Act as a critical Senior DBA...` | The "Auditor" prompt. Forces the LLM out of "helpful" mode and into "skeptical" mode. |

### Enterprise-Grade Backlog Workspace

```text
📂 dba-backlog-zero
 ┣ 📂 ticket_1044_deadlock
 ┃ ┗ 📜 graph.xdl
 ┣ 📂 ticket_1045_slow_report
 ┃ ┗ 📜 sp_MonthlySales_Legacy.sql
 ┗ 📂 ticket_1046_missing_index
   ┗ 📜 query_and_plan.sql
```

---

## 🔬 Section 3: LAB 29 – Hands-on Laboratory

Open your IDE. We are going to process three simulated backlog tickets in record time. Raise your hand if you don't have the lab files extracted.

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| Resolve 3 Chronic Tickets | VS Code Local Workspace | 90 Minutes | 3 Audited Fixes, 1 ROI Tracker |

### Step 1: Stage the Backlog Tickets
Ensure you have three files ready. For this lab, load a sample Deadlock XML (`graph.xdl`), a messy stored procedure (`sp_MonthlySales.sql`), and a query with a missing index request.

### Step 2: The Deadlock Workflow (Ticket 1044)
Open the `graph.xdl` file. Look at the raw XML—it's unreadable. Let's use the Orchestrator workflow.

**Prompt 1 (Writer Agent):** 
> `@workspace Read #file:graph.xdl. Identify the victim process and the survivor process. Explain the exact sequence of events that led to the cyclic dependency (e.g., Process A held X, requested Y; Process B held Y, requested X). Propose two different T-SQL solutions to prevent this deadlock from recurring.`

Pause and read the output. Now, challenge it.

**Prompt 2 (Auditor Agent):** 
> `Act as a Senior Database Architect. Review the two solutions you just proposed. What are the operational downsides of each? Will adding the `NOLOCK` hint cause dirty reads that violate financial reporting standards? Will changing the isolation level impact `tempdb` version store sizing?`

🔍 **Pause & Inspect Checkpoint**
Look closely at the Auditor's response. Did it catch the fact that adding `NOLOCK` to a financial report is a compliance violation? If you just accepted the Writer Agent's code, you would have introduced a data integrity bug. This is why human review is mandatory.

### Step 3: The Slow SSRS Report (Ticket 1045)
Open your legacy 1,000-line stored procedure.

**Prompt:** 
> `@workspace Read #file:sp_MonthlySales.sql. This procedure suffers from severe parameter sniffing. Rewrite the core execution block using local variables or the `OPTIMIZE FOR UNKNOWN` hint. Strip out all deprecated syntax (e.g., old JOIN styles).`

⚡ **Lab Micro-Challenge**
Finished early? Take the rewritten SSRS procedure and ask Copilot to generate a suite of `EXEC` statements that test the procedure with edge-case parameters (NULLs, dates out of bounds, massive data ranges) so you can validate the new execution plans.

### Step 4: Track Your ROI
In a real enterprise, you must prove the value of AI. Open a markdown file and document:
1. **Ticket ID:** 1044
2. **Traditional Resolution Time:** ~2.5 hours (XML parsing, testing).
3. **AI-Assisted Resolution Time:** 15 minutes.
4. **Time Saved:** 2.25 hours. 

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **Copilot refuses to read the Deadlock XML** | File extension `.xdl` not recognized or file is too large. | Rename to `.xml` or paste the specific `<deadlock>` nodes directly into chat. |
| **Auditor Agent just agrees with the Writer** | Prompt was too polite. LLMs default to sycophancy. | Use aggressive phrasing: "Critique this brutally," "Find 3 reasons this will fail." |
| **Missing Index fix ignores existing indexes** | You didn't provide schema context. | Always include `#file:table_schema.sql` so the AI can suggest composite modifications, not just brand new indexes. |
| **"Token length exceeded" on SSRS proc** | The legacy procedure is 5,000+ lines long. | Break the proc into chunks, or ask Copilot to focus exclusively on the specific `SELECT` statement causing the bottleneck. |
| **Accidental PII leak in prompt** | XML parameters contained real emails/names. | Use a quick RegEx find/replace in VS Code to obfuscate parameters before opening Copilot. |

---

## ✅ Section 5: Day 29 Verification Checklist

- [ ] I can articulate the difference between the Writer Agent and Auditor Agent prompts.
- [ ] I successfully parsed a Deadlock XML graph using Copilot and identified the root cyclic dependency.
- [ ] I actively pushed back on a generated solution by asking Copilot to evaluate negative side-effects on the SQL engine.
- [ ] I scrubbed all PII from my backlog artifacts before injecting them into the AI context window.
- [ ] I have begun tracking the "time saved per ticket" to report FinOps/efficiency metrics to management.

---

## 🔮 What's Next: Day 30 Preview

Tomorrow is the big one: **Day 30: The Capstone – Automated Enterprise Migration & Code Conversion**. We will take everything we’ve learned over the last 29 days and use AI to convert a legacy, on-prem Oracle database schema and workload directly into Azure SQL Database, including automated testing pipelines. 

*Homework:* Rest up, review your notes on context window management, and make sure your Azure CLI is authenticated.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*