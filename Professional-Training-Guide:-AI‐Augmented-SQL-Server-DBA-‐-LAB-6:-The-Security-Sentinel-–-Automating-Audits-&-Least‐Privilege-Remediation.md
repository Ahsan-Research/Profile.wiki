# Professional Training Guide: AI-Augmented SQL Server DBA

## LAB 6: The Security Sentinel – Automating Audits & Least-Privilege Remediation

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1-5. Understanding of SQL Server security principals, Server/Database roles, and SQL Server Audit features.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Transform grueling, multi-day compliance audits (SOC2, HIPAA, ISO) into 15-minute, AI-assisted reviews by dynamically generating security discovery reports, automated least-privilege remediation scripts, and robust SQL Server Audit specifications.

By the end of this session, you will be able to:
- **Articulate** the difference between static security checklists and dynamic, AI-generated privilege remediation workflows.
- **Construct** Copilot prompts that securely query system catalogs to identify orphaned users, `sysadmin` sprawl, and excessive `db_owner` mappings.
- **Enforce** the Principle of Least Privilege (PoLP) by instructing the AI to generate custom database roles and migration scripts.
- **Diagnose** compliance gaps by reviewing AI-generated output for inherited or nested permissions that standard DMVs often obscure.
- **Validate** future security boundaries by deploying an AI-generated SQL Server Audit Specification to track all elevated privilege assignments in real-time.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) or Azure Data Studio with GitHub Copilot extension installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise). |
| **SQL Server Engine** | SQL Server 2019/2022 (Developer/Enterprise) or Azure SQL Database (Note: Audit specs differ slightly in Azure SQL). |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com`. |
| **OS** | Windows 10/11 / Server 2022 (for local file system audit logging). |

🇪🇺 **European Compliance Callout (GDPR):** Security audit scripts frequently pull `sys.server_principals`, which may contain employee names (e.g., `DOMAIN\Jane.Doe`). Ensure that when passing output back into the AI for remediation planning, you obfuscate these names. Your goal is to pass the *roles* and *object types*, not the human identities, into the LLM context.

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Auditors for SOX and SOC2 require proof that access is regularly reviewed and right-sized. Do not just run the AI-generated remediation scripts blindly. The output of Copilot's "Discovery Phase" must be saved as a read-only artifact (CSV/TXT) and attached to your ticketing system as proof of the audit state *before* the automated remediation is applied.

---

## 📖 Section 1: Theory – Surviving the Auditor

Welcome back, everyone. Take your seats. Today, we are dealing with the auditors.

Raise your hand if you look forward to a SOC2 or ISO 27001 audit. Exactly. Nobody does. The process usually involves spending three days running separate scripts to find orphaned users, checking who has `sysadmin`, mapping out `db_owner` group members, and pasting it all into a massive Excel spreadsheet for compliance officers.

Why are we doing this manually? SQL Server's security catalog is highly structured. AI thrives on structured data. We can use Copilot as our **Security Sentinel** to not only find the vulnerabilities but to write the exact T-SQL required to lock the doors we left open.

However, be warned about probabilistic AI behavior: if you tell an AI to "fix orphaned users," its first instinct is often to write a `DROP USER` command. In the enterprise, dropping a user without checking dependencies breaks legacy applications. We must command the AI to *report* and *remediate gracefully*, not destroy.

Here is the deterministic architectural flow for today's automated audit:

```text
[ SQL Server Security Catalog ] 
       |
       v
[ AI Discovery Script Execution ] -> Queries sys.server_principals / sys.database_principals
       |
       v
[ Raw Audit Output ] -> (Human DBA Reviews Findings)
       |
       v
[ AI Remediation Prompt ] -> "Move these users to a custom db_executor role."
       |
       v
[ SQL Server Audit Engine ] <== AI writes Server Audit Spec to track future changes
       |
       v
[ Windows Security Log / File ] -> Real-time tracking of Privilege Escalation
```

> 🎙️ **Instructor Field Note**  
> I once took over an environment for a major retailer. To prep for an audit, I used a quick script and found 45 accounts mapped to `db_owner`. I told a junior DBA to clean it up. He used an AI prompt that just dropped and recreated the users with `db_datareader`. It turned out one of those "users" was the service account for the payment gateway, which needed `EXECUTE` permissions. We took down e-commerce for 20 minutes. **Never let AI apply security remediations directly to production without a staging test.** Least privilege means giving them exactly what they need, which requires application context the AI doesn't inherently possess.

---

## 🎯 Section 2: Copilot Focus – Discovery & Remediation Prompts

To turn multi-day audits into 15-minute tasks, you must chain your prompts logically. Discovery first, Remediation second, Monitoring third.

### Copilot Context Markers & Keywords

| Feature / Marker | Syntax / Usage | DBA Practical Use Case |
| :--- | :--- | :--- |
| **System Rules** | `Use strictly standard catalog views` | Prevents the AI from using deprecated system tables (like `sysusers` or `syslogins`). |
| **Output Formatting** | `Format the output as dynamic SQL` | Forces Copilot to not just give you the list, but write the script that fixes the list. |
| **Security Context** | `Implement the Principle of Least Privilege` | Guides the LLM to default to `GRANT EXECUTE` and `GRANT SELECT` rather than `db_owner`. |

### Enterprise-Grade Workspace Structure

Set up your folder for today's lab to keep your audit artifacts organized:

```text
📂 dba-security-audit
 ┣ 📂 01_discovery
 ┃ ┗ 📜 Find_Elevated_Access.sql
 ┣ 📂 02_remediation
 ┃ ┗ 📜 Build_Custom_Roles.sql
 ┗ 📂 03_monitoring
   ┗ 📜 Setup_Audit_Spec.sql
```

---

## 🔬 Section 3: LAB 6 – Hands-on Laboratory

Open your IDEs. Let's run a security audit on your local instance.

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| End-to-End Compliance Audit | Sandbox Instance | 90 Minutes | 1 Discovery Script, 1 Remediation Script, 1 Audit Spec |

### Step 1: The Discovery Prompt

Open Copilot Chat. We need to build our diagnostic tool. 

> **Prompt:** `Write a comprehensive T-SQL script compatible with SQL Server 2022 to identify security risks. The script must return three separate result sets: 1) All logins holding the 'sysadmin' server role (excluding standard MS/System accounts). 2) All users in the current database mapped to the 'db_owner' role (excluding dbo). 3) All orphaned users in the current database (users without corresponding server logins). Use standard sys.server_principals and sys.database_principals catalog views.`

Before you hit execute, let's look at the damage.

🔍 **Pause & Inspect Checkpoint**
Look closely at the code the AI generated:
- Did it use `sp_change_users_login` for the orphaned users? That's deprecated! If it did, correct the AI and force it to use `sys.database_principals` joined with `sys.server_principals`.
- Did it properly filter out `sa`, `NT SERVICE\`, and `NT AUTHORITY\` accounts to reduce noise?

### Step 2: The Remediation Script

Now that you have your list of offenders, let's build the fix. Assuming you found users that shouldn't be `db_owner`, let's prompt the AI to build a custom least-privilege role.

> **Prompt:** `Write a T-SQL remediation script that creates a new custom database role named 'db_executor_reader'. Grant this role SELECT permissions on all schemas, and EXECUTE permissions on all stored procedures. Then, write dynamic SQL that will loop through all non-system users currently in 'db_owner', drop them from 'db_owner', and add them to this new 'db_executor_reader' role.`

Execute this in a sandbox. You just right-sized your database security in 30 seconds.

### Step 3: The Persistent Audit Specification

Fixing it is only half the battle. Auditing requires tracking *future* changes. 

> **Prompt:** `Write a T-SQL script to create a SQL Server Audit named 'PrivilegeEscalationAudit' that writes to the file system at 'C:\SQLAudit\'. Then, create a Server Audit Specification that tracks the SERVER_ROLE_MEMBER_CHANGE_GROUP. Enable both the audit and the specification.`

⚡ **Lab Micro-Challenge**
Finished early? Ask Copilot to write a PowerShell script that parses the `.sqlaudit` files generated in Step 3, looks for anyone granting `sysadmin`, and formats the output into a Slack/Teams webhook alert.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **Deprecated System Procs** | AI relies on outdated internet tutorials for orphaned users. | explicitly ban `sp_change_users_login` in your prompt and require `ALTER USER ... WITH LOGIN`. |
| **"Cannot alter the role 'db_owner', because it does not exist..."** | AI hallucinated dynamic SQL syntax for role member removal. | Ensure the AI uses the modern `ALTER ROLE [role] DROP MEMBER [user]` syntax (SQL 2012+). |
| **Audit fails to start** | SQL Server Service account lacks NTFS permissions to `C:\SQLAudit\`. | Pre-create the directory and grant `Full Control` to the SQL Engine service account. |
| **Remediation breaks applications** | Moving a user from `db_owner` to `db_executor_reader` missed `INSERT`/`UPDATE` rights. | Always ask the AI to map the new custom role to specific application needs, not just generic read/exec. |
| **Azure SQL Compatibility** | Server Audits write to Blob Storage or Log Analytics in Azure, not the C: drive. | Tell Copilot: "Modify the Audit script for Azure SQL Database targeting an Azure Storage URL." |

---

## ✅ Section 5: Day 6 Verification Checklist

Ensure you have completed and understood the following before logging off today:
- [ ] I understand how to use AI to rapidly query system catalogs for compliance reporting.
- [ ] I successfully forced Copilot to avoid deprecated T-SQL commands during discovery.
- [ ] I generated an automated remediation script that applies the Principle of Least Privilege without relying on destructive `DROP` commands.
- [ ] I deployed a SQL Server Audit Specification to proactively track privilege escalation.
- [ ] I realize that AI-generated security remediations must always be reviewed alongside application context to prevent downtime.

---

## 🔮 What's Next: Day 7 Preview

Tomorrow, we are moving into the realm of data engineering. In **Day 7: AI-Assisted ETL & Data Pipeline Refactoring**, we will use Copilot to analyze clunky, row-by-row SSIS packages and legacy bulk inserts, transforming them into highly parallelized, set-based Azure Data Factory pipelines or modern T-SQL `OPENROWSET` architectures. 

*Homework:* Try to locate a slow-running ETL script or a data import process that takes longer than it should. Obfuscate any proprietary data in the script.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*