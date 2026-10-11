# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 5: The HA/DR Commander – Always On AG Troubleshooting & Runbooks

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1-4. Solid understanding of Always On Availability Groups, Windows Server Failover Clustering (WSFC), and system DMVs.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Equip senior DBAs to instantly generate context-aware T-SQL diagnostic scripts and customized emergency operational runbooks during High Availability/Disaster Recovery (HA/DR) incidents, drastically reducing Mean Time to Recovery (MTTR).

By the end of this session, you will be able to:
- **Articulate** the strategy for injecting cluster topology metadata into the LLM context window without exposing sensitive infrastructure details.
- **Construct** Copilot prompts that generate dynamic T-SQL scripts specifically tailored to query `sys.dm_hadr_database_replica_states` and build remediation commands.
- **Enforce** deterministic outcomes in AI-generated runbooks by providing strict scaffolding and requiring step-by-step validation checks.
- **Diagnose** suspended replication states dynamically, moving away from static wiki pages to on-the-fly, environment-specific script generation.
- **Validate** AI-generated HA/DR commands (like `ALTER DATABASE ... SET HADR RESUME`) in a sandbox environment before emergency execution.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) or Azure Data Studio with GitHub Copilot extension installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise). |
| **SQL Server Engine** | SQL Server 2019/2022 (Developer Edition) configured with a simulated or real Availability Group. |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com`. |
| **OS** | Windows Server 2022 (Cluster environment preferred) or standard Windows 10/11 sandbox. |

🇪🇺 **European Compliance Callout (GDPR):** Server names, database names, and IP addresses in your cluster topology might contain client-specific prefixes (e.g., `FR_ClientName_SQL01`). When asking the AI to generate a runbook, alias these names (e.g., `PrimaryNode`, `SecondaryNode`) to prevent proprietary infrastructure mapping from entering the AI's training telemetry, even with Enterprise protections enabled.

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Emergency failovers on SOX-in-scope databases must be meticulously documented. Instruct the AI to explicitly include steps in your runbook for capturing pre-failover LSNs (Log Sequence Numbers) and ticketing system updates. AI scripts that dynamically execute `RESUME` or `FAILOVER` commands must be heavily scrutinized for least-privilege execution.

---

## 📖 Section 1: Theory – Dynamic Diagnostics & The 2 AM Incident

Welcome back, everyone. Take your seats. Today, we are dealing with the most stressful part of our job: the 2 AM page.

Raise your hand if you've been woken up because an Always On Availability Group database suspended replication. You log in, blurry-eyed. You know you need to query the DMVs, but you can't remember the exact join between `sys.dm_hadr_database_replica_states` and `sys.availability_replicas`. You spend 15 critical minutes searching your company's disorganized Confluence wiki for the diagnostic script, while the transaction log drive on the primary replica rapidly fills up.

This is a failure of tooling, not a failure of knowledge. 

Today, we change the paradigm. We will use Copilot as our **HA/DR Commander**. Instead of hunting for static scripts, we will teach the AI our cluster topology and ask it to dynamically generate the exact diagnostic queries and remediation commands we need, instantly. Furthermore, we will have it write the step-by-step markdown runbook for the junior DBAs on shift.

Here is the deterministic architectural flow for today's lab:

```text
[ 2:00 AM: PagerDuty Alert ] -> AG Suspended
       |
       v
[ VS Code Workspace ] -> Contains #file:cluster_topology.json (Obfuscated)
       |
       v
[ Prompt 1: Diagnostics ] -> AI writes T-SQL to find suspended DBs and generate RESUME commands.
       |
       v
[ Prompt 2: Runbook ] -> AI generates a Markdown failover guide specific to this cluster.
       |
       v
[ DBA Executes ] -> Issue resolved in 3 minutes instead of 30.
```

> 🎙️ **Instructor Field Note**  
> Early in my career, during a catastrophic SAN failure, we had to fail over our primary AG. The "Official Runbook" on our SharePoint site was three years out of date. It referenced servers that had been decommissioned, and the manual T-SQL commands threw syntax errors. We lost two hours of RTO just trying to figure out the current state of the cluster. **Static runbooks rot. Dynamic, AI-generated runbooks—fed with real-time metadata—are the future of incident response.**

---

## 🎯 Section 2: Copilot Focus – Contextual Runbook Generation

To get the AI to generate accurate infrastructure scripts, we must feed it the topology without exposing sensitive data.

### Copilot Context Markers & Keywords

| Feature / Syntax | DBA Practical Use Case |
| :--- | :--- |
| **Topology Injection** | `#file:topology.json` | Give the AI the names of your AGs, Replicas, and Listeners so it writes copy-paste-ready commands. |
| **Dynamic SQL Prompting** | `Generate dynamic T-SQL that prints the ALTER commands...` | Forces the AI to write a script that writes a script, a core DBA technique. |
| **Formatting Directives** | `Format as a Markdown incident runbook` | Instructs the AI to structure the output with headers, code blocks, and checkboxes. |

### Enterprise-Grade Workspace Structure

```text
📂 dba-hadr-response
 ┣ 📂 config
 ┃ ┗ 📜 cluster_topology.json
 ┣ 📂 scripts
 ┃ ┗ 📜 Get-SuspendedAGs.sql
 ┗ 📂 runbooks
   ┗ 📜 Emergency_Failover_Guide.md
```

---

## 🔬 Section 3: LAB 5 – Hands-on Laboratory

Open your IDEs. Let's simulate a suspended AG scenario and generate our response tools.

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| Generate AG Diagnostics & Runbook | Sandbox Workspace | 90 Minutes | 1 Topology JSON, 1 Dynamic T-SQL Script, 1 Markdown Runbook |

### Step 1: Stage the Cluster Topology

Create a file named `cluster_topology.json` in your workspace. We use this so the AI knows our environment.
```json
{
  "AvailabilityGroupName": "AG_Finance_Prod",
  "PrimaryReplica": "SQL-NODE-01",
  "SecondaryReplicas": ["SQL-NODE-02", "SQL-NODE-DR"],
  "ListenerName": "LST-FIN-PROD",
  "Databases": ["LedgerDB", "PayrollDB"]
}
```

### Step 2: Prompt Copilot for Dynamic Diagnostics

Open Copilot Chat. We need a script that finds the problem and writes the fix.

> **Prompt:** `@workspace Read #file:cluster_topology.json. I need a T-SQL script compatible with SQL Server 2022 to troubleshoot this Availability Group. Write a query against sys.dm_hadr_database_replica_states joined to sys.availability_databases_cluster to find any databases that are in a 'SUSPENDED' state. The script must dynamically generate and PRINT the exact ALTER DATABASE [DBName] SET HADR RESUME commands so I can easily copy and execute them.`

🔍 **Pause & Inspect Checkpoint**
Look at the generated T-SQL before you save it:
- Did it correctly join on `group_database_id` or `database_id`?
- Did it check `suspend_reason_desc` so you know *why* it suspended?
- *Always verify dynamic SQL strings for correct spacing and quote escaping.*

### Step 3: Generate the Emergency Runbook

Now, let's create the documentation for the NOC team.

> **Prompt:** `@workspace Based on #file:cluster_topology.json, write a comprehensive Markdown runbook for performing a manual emergency failover of this AG. Include prerequisites, the exact T-SQL commands to execute on the target secondary replica to force failover (allowing data loss if necessary), and post-failover validation queries using DMVs. Use bold warnings for the data loss steps.`

⚡ **Lab Micro-Challenge**
Finished early? Ask Copilot to write a PowerShell script using the `dbatools` module (e.g., `Resume-DbaAgDatabase`) that achieves the exact same result as your T-SQL script in Step 2, complete with `Try/Catch` logging.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Watch out for these issues when generating HA/DR scripts with AI:

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **Generated script targets sys.databases instead of AG DMVs** | Prompt was too vague about HA/DR context. | Explicitly list `sys.dm_hadr_database_replica_states` in your prompt instructions. |
| **Runbook suggests clustering GUI instead of T-SQL** | AI defaults to SSMS GUI tutorials for beginners. | Add constraint: "Strictly use T-SQL commands; do not reference WSFC or SSMS GUI." |
| **Dynamic SQL lacks schema brackets** | AI wrote `ALTER DATABASE LedgerDB` instead of `[LedgerDB]`. | Prompt: "Ensure all database names in the dynamic SQL are wrapped in QUOTENAME()." |
| **Failover command is for standard mirror, not AG** | AI confused Database Mirroring with Always On. | Verify the runbook uses `ALTER AVAILABILITY GROUP ... FAILOVER`. |
| **Topology data leakage** | You pasted real IP addresses into the chat. | Always use sanitized `cluster_topology.json` files with aliased names. |

---

## ✅ Section 5: Day 5 Verification Checklist

Ensure you have completed and understood the following before logging off:

- [ ] I understand how to inject infrastructure metadata (JSON/YAML) into Copilot to ground its responses.
- [ ] I successfully generated a T-SQL script that produces dynamic `RESUME` commands.
- [ ] I verified the join conditions between the HA/DR dynamic management views in the AI's output.
- [ ] I generated a customized Markdown runbook tailored specifically to my simulated cluster topology.
- [ ] I recognize the danger of executing AI-generated HA/DR commands without peer review during a live outage.

---

## 🔮 What's Next: Day 6 Preview

Tomorrow, we dive into **Security Auditing & Automated RBAC Generation**. We will use Copilot to parse complex Active Directory group structures and automatically generate idempotent T-SQL Role-Based Access Control (RBAC) scripts to enforce the Principle of Least Privilege across your entire database fleet.

*Homework:* Review the concepts of Contained Database Users and Server Roles. Have a sandbox database ready with a few dummy schemas created.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*