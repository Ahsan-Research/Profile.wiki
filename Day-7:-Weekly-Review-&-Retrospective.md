# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 7: Weekly Review & Retrospective

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1–6, accumulated T-SQL scripts from previous labs.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Consolidate Week 1 learnings by auditing AI-generated artifacts for security and performance, identifying model hallucinations, and codifying successful interactions into a standardized, reusable enterprise Prompt Bank.

By the end of this module, you will be able to:
1. **Articulate** the difference between a high-value AI interaction and a net-negative interaction (where review time exceeds generation time).
2. **Construct** a centralized `Prompt_Bank.md` containing highly engineered, parameterized prompts for daily DBA tasks.
3. **Enforce** internal DBA security baselines by performing a retrospective audit on all code generated during the week.
4. **Diagnose** structural hallucinations in AI output (e.g., fabricated DMVs, deprecated syntax, or impossible execution plan operators).
5. **Validate** the operational time savings achieved by comparing pre-AI and post-AI workflow durations for tasks like data modeling and testing.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Azure Data Studio (v1.48+) or Visual Studio Code (v1.85+) |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **Workspace** | The combined workspace files generated in Labs 1 through 6 |
| **Network** | Offline-capable for the audit; outbound HTTPS for prompt refinement |
| **OS** | Windows, macOS, or Linux |

> 🇪🇺 **European Compliance Callout (GDPR):** As we build our Prompt Bank today, ensure that your saved prompt templates contain zero live data. Use placeholder tokens like `[CUSTOMER_ID]` or `<TableName>`. A Prompt Bank is often shared across teams; hardcoding PII into a shared template violates data minimization principles.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Auditing AI-generated code against security baselines is a mandatory control. You must be able to demonstrate that AI is acting as a *drafting* tool, not an *approving* authority. The DBA remains the final control gate for SOX financial schemas or HIPAA data pipelines.

---

## 📖 Section 1: Theory – Evaluating the Copilot Partnership

Welcome to the end of Week 1, everyone. Take a breath. We’ve covered a massive amount of ground—from setting up secure AI workspaces to building physical data models and unit tests out of thin air. 

Today is about taking a step back. I want you to look at AI not as magic, but as a probabilistic tool. Sometimes the tool is sharp. Sometimes it hallucinates wildly. 

### The ROI Equation and Hallucinations
The goal of AI is to save you time. However, if Copilot generates 500 lines of complex, nested dynamic SQL, and it takes you 4 hours to verify it isn't going to drop `master`, you haven't saved time—you've incurred technical debt. 

**Hallucinations** in the DBA world are particularly dangerous because they often look completely plausible. 

```text
┌─────────────────────────────────────────────────────────────┐
│                 THE HALLUCINATION TRAP                      │
│                                                             │
│  User: "Find the memory utilization per database."          │
│                                                             │
│  AI: SELECT DB_NAME(database_id), memory_usage_mb           │
│      FROM sys.dm_os_database_memory_stats;   <-- FAKE DMV!  │
│                                                             │
│  Result: Invalid object name 'sys.dm_os_database_memory...  │
└─────────────────────────────────────────────────────────────┘
```
The AI knows that `sys.dm_os_...` is a pattern for OS-level DMVs. It knows you asked about memory. So, it invents a view that *sounds* perfect but does not exist in SQL Server. Your job is to catch these instantly.

> 🎙 **Instructor Field Note:** *Raise your hand if Copilot lied to you this week.* Don't be shy, my hand is up too. A few months ago, I asked Copilot to generate a script to clear the procedure cache for a *single* database. It confidently gave me `DBCC FREEPROCCACHE`. Luckily, I caught it before hitting F5 in production, because that command clears the cache for the *entire instance*, which would have caused a massive CPU spike. Trust, but aggressively verify.

---

## 🎯 Section 2: Copilot Focus – Refining the Prompt Engineering

The difference between a junior AI user and a senior AI user is the quality of their prompts. We are moving away from **Zero-Shot Prompting** (asking a question with no context) to **Few-Shot Parameterized Prompting**.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **Zero-Shot** | `"Write a backup script"` | Bad. Yields generic, often outdated code. |
| **System-Guided** | `"Use #file:DBA_Rules.md to write a backup script"` | Better. Enforces naming conventions and basic rules. |
| **Parameterized Template** | `"Act as Sr DBA. Use [DB_NAME]. Perform CHECKSUM and COMPRESSION."` | Best. Highly reusable and deterministic. |

### Enterprise DBA Workspace Organization
Today, we add the most valuable file in your repository: the Prompt Bank.

```text
DBA-Master-Workspace/
├── Guidelines/
│   └── DBA_Rules.md               
├── Prompts/
│   └── Prompt_Bank.md             <-- Your personal library of engineered prompts
└── Code_Review/
    └── Audit_Log_Week1.txt        <-- Output from our Lab 7 security review
```

---

## 🔬 Section 3: LAB 7 – Hands-on Laboratory

Today's lab is a retrospective audit and a consolidation of our assets. 

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Audit the week's AI code for security baselines and establish a reusable Prompt Bank. |
| **Target Instance** | Offline / IDE workspace review |
| **Duration** | 90 Minutes |
| **Deliverables** | A sanitized, peer-reviewed codebase and a populated `Prompt_Bank.md` file. |

### Step 1: The Security Baseline Audit
Open every `.sql` file you generated in Days 1 through 6. We are looking for AI-introduced vulnerabilities.

1. **Search for `sa`:** Did the AI default to using the `sa` account in any connection strings, linked servers, or execution contexts? If so, remove it.
2. **Search for `VARCHAR(MAX)`:** Did the AI lazily assign `MAX` types to columns that should be strictly constrained (like a Zip Code or State Abbreviation)?
3. **Check Constraint Verification:** Open the schema we built on Day 4. Did the AI actually include `CONSTRAINT [Name]` or did it leave the constraints unnamed, creating system-generated GUID names (which makes them impossible to drop later)? 

### Step 2: Create the Prompt Bank
In your `Prompts` folder, create a new file named `Prompt_Bank.md`. We are going to codify the best interactions we had this week.

Paste this structure into your file:

```markdown
# DBA Prompt Bank

## 1. Index Generation (Day 5)
**Prompt:**
> "Acting as a Senior SQL Server DBA, review the query in my #selection against the table structure in #file:[TABLE_DDL.sql]. Design the optimal Non-Clustered Covering Index. Enforce the rule: Equality predicates leading, followed by Inequality predicates. Put all other retrieved columns into the INCLUDE clause. Do not explicitly include the Clustered PK."

## 2. Schema Normalization (Day 4)
**Prompt:**
> "Act as an enterprise Data Architect. Read #file:[REQUIREMENTS.md]. Generate T-SQL DDL for a fully normalized 3NF schema. Ensure all tables use the `dbo` schema, no cascading deletes are used, and generate non-clustered indexes for ALL foreign keys."
```

### Step 3: Parametrization 
Look at the prompts above. Notice how we replaced specific file names with `[TABLE_DDL.sql]`? 

> 🔍 **Pause & Inspect Checkpoint:** 
> 1. Look through your Prompt Bank. Are there any hardcoded server IPs?
> 2. Are there any specific client names or proprietary business terms?
> 3. *Scrub them out.* Replace them with bracketed variables like `[CLIENT_NAME]`. Your Prompt Bank should be safe to share on a public GitHub repo without leaking corporate secrets.

### Step 4: The Reverse Prompt (Micro-Challenge)
> ⚡ **Lab Micro-Challenge:** Sometimes you have a terrible legacy query and you want Copilot to explain it. Write a prompt for your Prompt Bank designed to **Deconstruct and Explain** a query. (Hint: Tell the AI to explain it step-by-step, targeting a Junior DBA audience, and to specifically call out potential performance bottlenecks like implicit conversions or cursors). Add it as item #3 in your Prompt Bank.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Reviewing AI output requires a specific mindset. Watch out for these traps:

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **Prompt Drift** | Using a prompt that worked in Copilot v1, but behaves poorly in a newer model version. | Regularly test and update your Prompt Bank. Version control your `Prompt_Bank.md`. |
| **The "Looks Good To Me" (LGTM) Trap** | Skimming AI code instead of reading it line-by-line, missing subtle logic flaws. | Read AI code backwards, or read it strictly looking for one issue at a time (e.g., first pass: datatypes. second pass: constraints). |
| **Fake System Procs** | AI hallucinates `EXEC sp_flush_memory` instead of `DBCC FREESYSTEMCACHE`. | If you don't instantly recognize the DMV or SP, look it up in Microsoft Learn before executing. |
| **Leaking Context** | You paste an execution plan containing parameter values (PII) into chat. | Sanitize execution plans (remove literal values) before asking AI for tuning advice. |

---

## ✅ Section 5: Day 7 Verification Checklist

Check these off before we dismiss the class for the week:

- [ ] I audited all Week 1 T-SQL scripts for security and naming convention baselines.
- [ ] I identified and corrected at least one instance of suboptimal AI behavior from previous labs.
- [ ] I created a `Prompt_Bank.md` file in my workspace.
- [ ] I parameterized my prompts to ensure no sensitive data or hardcoded environments are saved.
- [ ] I understand how to measure if an AI interaction is actually saving me time.

---

## 🔮 What's Next: Week 2 Preview

Congratulations on completing Week 1: *The AI-Augmented DBA Foundation.*

Next week, we graduate from writing T-SQL to automating the infrastructure. In **Week 2: AI-Driven DevOps and Automation**, we will focus on using Copilot to write PowerShell modules, construct `dbatools` migration scripts, and generate YAML pipelines for automated database deployments. 

Rest up, patch your local instances, and I will see you on Monday!

---
*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*