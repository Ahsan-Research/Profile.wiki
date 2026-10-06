# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 3: Day 23: Introduction to Multi-Agent Architectures (HAMS)

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.

**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist

**Audience:** Experienced SQL Server DBAs (US & Europe)

**Prerequisites:** Completion of Days 1–22, strong foundational knowledge of T-SQL, automation, and basic AI prompt engineering.

**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

## 📋 Module & Learning Objectives

**Module Objective:** Transition from single-prompt AI interactions to Hierarchical and Auditable Multi-Agent Systems (HAMS) by establishing specialized agent personas—separating code creation (Writer Agent) from rigorous safety and performance auditing (Auditor Agent).

By the end of this module, you will be able to:

1. **Articulate** the inherent risks and limitations of single-prompt AI generation when building complex enterprise T-SQL or PowerShell scripts.

2. **Construct** specialized system prompts and persona configurations for dedicated operational roles (Writer vs. Auditor).

3. **Enforce** internal DBA security baselines by routing AI-generated code through a multi-stage validation handoff pipeline.

4. **Diagnose** subtle architectural anti-patterns (such as RBAR loops, implicit conversions, and unindexed queries) using adversarial persona auditing.

5. **Validate** production-ready scripts through automated multi-agent peer review before deployment to staging or production repositories.

## 🔑 Prerequisites & Lab Environment

| Requirement | Details | 
 | ----- | ----- | 
| **IDE** | Visual Studio Code (v1.85+) or Azure Data Studio with GitHub Copilot extension | 
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) | 
| **Workspace** | Dedicated VS Code workspace with active `.copilotignore` file | 
| **Network** | Outbound HTTPS to `api.github.com` | 
| **OS** | Windows, macOS, or Linux | 

> 🇪🇺 **European Compliance Callout (GDPR):** Multi-agent workflows often require sharing raw schema snippets or legacy procedural code across agent handoffs. Ensure your `.copilotignore` file is active and that no real consumer PII or unmasked database dumps are pasted into persona system prompts.
>
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Enterprise control frameworks require separation of duties (SoD)—the developer who writes code cannot be the sole approver. HAMS models this control digitally by forcing an independent "Auditor Agent" to inspect scripts for security and concurrency vulnerabilities prior to human review.

## 📖 Section 1: Theory – Moving Beyond Single Prompts

Welcome back, everyone. Take your seats. Today we explore the bleeding edge of AI-augmented systems administration: **Hierarchical and Auditable Multi-Agent Systems (HAMS)**.

Up until now, you have been acting as a single-agent controller. You write a prompt, Copilot generates a script, and you review it. But as DBAs managing high-throughput systems, relying on a single pass creates blind spots. Copilot tries to balance syntax generation, performance optimization, security checks, and error handling all at once—often resulting in subtle regressions.

HAMS solves this by applying the engineering principle of **Separation of Concerns** to AI personas:

```
┌─────────────────────────────────────────────────────────────┐
│ THE MULTI-AGENT HAMS WORKFLOW                               │
│                                                             │
│  [Legacy Code / User Request]                               │
│               │                                             │
│               ▼                                             │
│  ┌────────────────────────┐                                 │
│  │     WRITER AGENT       │──┐                              │
│  │ (Focused on Modern T-SQL) │                              │
│  └────────────────────────┘  │                              │
│                              │                              │
│                              ▼                              │
│               [Generated Code Artifact]                     │
│                              │                              │
│                              ▼                              │
│  ┌────────────────────────┐                                 │
│  │     AUDITOR AGENT      │                                 │
│  │ (Adversarial Security  │                                 │
│  │  & Performance Review) │                                 │
│  └───────────┬────────────┘                                 │
│              │                                              │
│              ├──▶ [Critical Defect Found] ──▶ Return to Writer│
│              └──▶ [Approved]             ──▶ Deploy to Staging│
└─────────────────────────────────────────────────────────────┘

```

* **The Writer Agent:** Tuned for fluency, speed, and modern T-SQL constructs (window functions, set-based operations, CTEs). It operates with high creative latitude.

* **The Auditor Agent:** Tuned with adversarial instructions. It reads the Writer's code with extreme skepticism, hunting specifically for cursors, missing transaction blocks, non-SARGable operators, and privilege escalations.

> 🎙 **Instructor Field Note:** In traditional software engineering, you never merge your own pull request without a code review. Why do we treat AI-generated SQL any differently? Establishing a multi-agent review loop prevents 90% of the runtime errors that slip past tired DBAs working late-night shifts.

## 🎯 Section 2: Copilot Focus – Configuring Agent Personas

To build a multi-agent workflow in your IDE, you define clear role constraints using Markdown system prompt headers or distinct chat threads.

| Feature | Syntax / Usage | DBA Practical Use Case | 
 | ----- | ----- | ----- | 
| **Persona Framing** | `"Act as a Senior T-SQL Developer..."` | Directing the AI to prioritize modern declarative syntax over procedural code. | 
| **Adversarial Scrutiny** | `"Act as an adversarial security auditor..."` | Forcing the AI to look exclusively for flaws, risks, and missing error handling. | 
| **Structured Output** | `"Provide a Severity Level (Critical/Warning)"` | Standardizing the Auditor's feedback into actionable remediation items. | 

### Enterprise DBA Workspace Organization

```
Multi-Agent-Workspace/
├── Personas/
│   ├── Writer_Agent_Prompt.md     <-- Modernization & DDL rules
│   └── Auditor_Agent_Prompt.md    <-- Security & SARGability rules
└── Workflow_Staging/
    ├── 01_Legacy_Input.sql        
    ├── 02_Writer_Output.sql       
    └── 03_Auditor_Report.md       

```

## 🔬 Section 3: LAB 23 – Hands-on Laboratory

Today, we will configure our first dual-agent pipeline in VS Code. We will pass a legacy, inefficient stored procedure through our Writer Agent, and then subject the result to our Auditor Agent.

**Lab Overview Table**

| Item | Detail | 
 | ----- | ----- | 
| **Goal** | Establish Writer and Auditor agent personas and execute a multi-agent code review cycle. | 
| **Target Instance** | IDE / Copilot Chat workspace | 
| **Duration** | 90 Minutes | 
| **Deliverables** | Configured agent prompt templates and an audited, modernized T-SQL script. | 

### Step 1: Define the Writer Agent Persona

Create a file in your workspace named `Writer_Agent_Prompt.md` and populate it with this system instruction:

```
# Role: Senior T-SQL Developer & Modernization Specialist
**Directive:** Write high-performance, modern T-SQL code using set-based operations, CTEs, window functions (`SUM() OVER()`), and ANSI-standard syntax. Always include explicit schema prefixes (e.g., `dbo.`) and parameterized queries to prevent SQL injection. Bypass all procedural loops (WHILE loops, cursors) unless explicitly requested.

```

### Step 2: Define the Auditor Agent Persona

Create a second file named `Auditor_Agent_Prompt.md` and populate it with this system instruction:

```
# Role: Principal Database Security & Performance Auditor
**Directive:** Review provided T-SQL scripts with extreme skepticism. Check for:
1. Non-SARGable expressions (scalar functions on indexed columns, implicit conversions).
2. RBAR (Row-By-Agonizing-Row) patterns, cursors, or unindexed joins.
3. Missing explicit transaction management (`BEGIN TRAN`, `COMMIT`, `ROLLBACK`, `XACT_ABORT`).
4. Security vulnerabilities (dynamic SQL without `sp_executesql` parameterization, over-privileged grants).
Output a structured Markdown report detailing severity levels (Critical, Warning, Info) and provide the exact corrected remediation code.

```

### Step 3: Execute the Multi-Agent Pipeline

1. **The Legacy Input:** Create a file named `01_Legacy_Input.sql` containing a poorly written query or stored procedure that uses a scalar function in the `WHERE` clause (`WHERE YEAR(OrderDate) = 2026`) or a cursor.

2. **Phase 1 (The Writer):** Open Copilot Chat. Reference `#file:Writer_Agent_Prompt.md` and `#file:01_Legacy_Input.sql`. Prompt Copilot:

   > *"Using the persona defined in the prompt file, modernize the legacy code in the input file into high-performance T-SQL."*
   > Save the output to `02_Writer_Output.sql`.

3. **Phase 2 (The Auditor):** Open a fresh Copilot Chat thread. Reference `#file:Auditor_Agent_Prompt.md` and `#file:02_Writer_Output.sql`. Prompt Copilot:

   > *"Audit the T-SQL script in the output file against our enterprise database security and performance standards. Provide your severity assessment and finalized code."*

> 🔍 **Pause & Inspect Checkpoint:**
> Did the Auditor Agent catch any minor performance traps or missing error handling that the Writer Agent glossed over? This separation of duties is the core value of HAMS.

> ⚡ **Lab Micro-Challenge:** Ask the Auditor Agent: *"Does this script safely handle deadlocks or transaction rollbacks if an exception occurs mid-execution?"* Observe how the Auditor suggests adding `SET XACT_ABORT ON;` to enforce clean error handling.

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Multi-agent setups require strict adherence to context boundaries.

| Issue / Error Message | Root Cause | Field-Tested Fix | 
 | ----- | ----- | ----- | 
| **Auditor agrees with everything** | The Auditor prompt is too passive and lacks adversarial framing. | Update the Auditor prompt to be explicitly critical: *"Assume the provided code contains hidden performance bugs and security flaws until proven otherwise."* | 
| **Context Window Bleed** | Passing too many large files into a single chat thread causes the LLM to lose focus. | Keep agent files modular. Clear chat history between the Writer phase and the Auditor phase. | 
| **Hallucinated Schema Objects** | The Writer invents tables or columns not present in your base architecture. | Always provide the base DDL schema file alongside the legacy code prompt. | 

## ✅ Section 5: Day 23 Verification Checklist

Confirm your multi-agent architecture skills are established:

* \[ \] I created distinct system prompt files for both the Writer and Auditor agent personas.

* \[ \] I successfully executed a modernization pass using the Writer Agent.

* \[ \] I subjected the generated code to adversarial review using the Auditor Agent.

* \[ \] I analyzed the returned severity report and applied the recommended performance and safety fixes.

* \[ \] I understand how separation of duties in AI workflows reduces production bugs.

## 🔮 What's Next: Course Conclusion

Congratulations! You have completed Day 23, stepping into the advanced paradigm of Multi-Agent Architectures (HAMS).

You now possess a complete, professional, 23-day curriculum spanning foundational AI setup, advanced performance tuning, infrastructure automation, security auditing, and multi-agent governance. Take these workflows, customize your prompt banks, and lead the AI-driven transformation of your database infrastructure!

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*