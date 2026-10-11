# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 26: Building an Automated Migration Pipeline

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Familiarity with Python/PowerShell scripting, legacy T-SQL constructs (cursors, NOLOCK), and REST API fundamentals.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Empower senior database architects to construct an automated, multi-agent AI pipeline capable of batch-processing, refactoring, and auditing legacy T-SQL schema and stored procedures at scale, while strictly enforcing enterprise compliance and deterministic code safety.

By the end of this module, you will be able to:
1. **Articulate** the architectural differences between single-file IDE Copilot assistance and automated, multi-agent REST API processing for large-scale database migrations.
2. **Construct** a programmatic automation loop (Python/PowerShell) that ingests legacy stored procedures and pipelines them through distinct "Worker" and "Auditor" AI agents.
3. **Enforce** strict enterprise boundary constraints by isolating the migration pipeline from production databases and applying contextual token limits.
4. **Diagnose** hallucinated refactoring outputs where the AI misinterprets legacy business logic (like implicit cursor behaviors or deprecated outer joins).
5. **Validate** the structural consistency and safety of modernized T-SQL using automated programmatic gating and peer review processes.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification | Notes for DBAs |
| :--- | :--- | :--- |
| **IDE** | VS Code (v1.85+) or Azure Data Studio | Required for script authoring and folder manipulation. |
| **Subscriptions** | Azure OpenAI API or GitHub Copilot API | Active API key required. We will use environment variables, *never* hardcode keys. |
| **SQL Engine** | SQL Server 2022+ or Azure SQL | Used as the standard syntax target for modernization. |
| **Network / Ports** | Outbound TCP 443 (HTTPS) | Ensure corporate firewalls allow outbound API calls to `api.openai.com` or `*.openai.azure.com`. |
| **OS / Runtime** | Windows 11 / Linux with Python 3.10+ | We will use Python for the orchestrator script today. |

> 🇪🇺 **European Compliance Callout (GDPR):** 
> When batch-processing legacy stored procedures, you must ensure your migration payload contains absolutely no hardcoded PII, test customer records, or production data fragments. Ensure your Data Processing Agreement (DPA) with Microsoft covers the Azure OpenAI endpoints you are hitting. Enable the "No Training on Enterprise Data" toggle for your subscription to maintain a strict privacy boundary.

> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** 
> If these legacy procedures dictate financial reporting logic (SOX) or touch PHI (HIPAA), automated refactoring carries immense audit weight. Ensure your pipeline scripts output comprehensive execution logs. Store your API keys in Azure Key Vault or local credential managers to ensure IP indemnification and maintain credential containment.

---

## 📖 Section 1: Theory – Orchestrating Large-Scale Schema Migrations

Welcome back, everyone. Take your seats. Yesterday we built CI/CD guardrails to keep bad code out. Today, we are going on the offensive. 

Raise your hand if your enterprise has a `Utils` database full of stored procedures written in 2008 by a developer who thought cursors and `NOLOCK` hints were the pinnacle of engineering. Keep your hand raised if management just told you to migrate all 500 of those procedures to Azure SQL by the end of Q3. 

Doing that manually is a fast track to burnout. Doing that by pasting 500 files one by one into GitHub Copilot Chat will make you lose your mind.

For large-scale migrations, we need to graduate from the IDE to an **Automated Multi-Agent Pipeline**. We use automation (Python/PowerShell) to loop through our files, pass them to a "Worker Agent" tasked with modernization (e.g., swapping cursors for set-based logic, removing deprecated syntax), and then pass the output to an "Auditor Agent" tasked purely with finding flaws in the Worker's code.

Let’s look at the ASCII architecture of what we are building today:

```text
+---------------------+      +------------------------+      +-------------------------+
| Local Disk          |      | Python Orchestrator    |      | LLM Endpoint (Azure/GH) |
| /legacy             |      | (Batch Processing Loop)|      |                         |
| - proc_01.sql       | ===> | [1] Read File          | ===> | [Worker Agent Prompt]   |
| - proc_02.sql       |      |                        | <=== | Modernized T-SQL        |
| - proc_03.sql       |      | [2] Hold in Memory     |      |                         |
+---------------------+      |                        | ===> | [Auditor Agent Prompt]  |
                             | [3] Evaluate Result    | <=== | "PASS" or "FAIL+Reason" |
+---------------------+      |                        |      +-------------------------+
| Local Disk          |      | [4] If PASS, save to:  |
| /modernized         | <=== |     /modernized/       |
| - proc_01_v2.sql    |      |     else, Log Error.   |
+---------------------+      +------------------------+