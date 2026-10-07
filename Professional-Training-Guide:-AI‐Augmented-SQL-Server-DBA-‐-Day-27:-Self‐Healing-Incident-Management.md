# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 27: Self-Healing Incident Management

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Familiarity with SQL Server Agent, Extended Events (XE), PowerShell (`SqlServer` module), and Webhooks.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Equip senior DBAs with the architecture and AI-prompting techniques necessary to design, validate, and deploy secure, event-driven self-healing routines for transient SQL Server failures.

By the end of this session, you will be able to:
- **Articulate** the event-driven architecture bridging SQL Server Alerts, Extended Events, and automated response scripts.
- **Construct** precise, context-aware Copilot prompts to generate idempotent, fail-safe PowerShell remediation routines.
- **Enforce** strict boundary conditions (e.g., disk space limits) within AI-generated scripts to prevent cascading infrastructure failures.
- **Diagnose** automated response execution paths and troubleshoot permission or execution policy blockers in SQL Server Agent.
- **Validate** the end-to-end self-healing pipeline using simulated critical errors (e.g., Error 1105) in an isolated sandbox.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) or Azure Data Studio with GitHub Copilot extension installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise preferred). |
| **SQL Server Engine** | SQL Server 2019 or 2022 (Developer or Enterprise Edition). |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com`, plus access to internal Slack/Teams webhook URLs. |
| **OS** | Windows Server 2022 (for Agent/PowerShell native testing) or Linux (Ubuntu 20.04+) with `pwsh`. |

🇪🇺 **European Compliance Callout (GDPR):** Automated remediation scripts often capture context around the query that caused the failure. Ensure your Extended Events and alert payloads are scrubbed of PII (Personally Identifiable Information) before being passed to any external logging mechanism or AI context window. Verify your Copilot telemetry exclusion settings are enforced at the organization level.

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Any script that automatically alters database state (like expanding a data file) must be fully audited. SQL Server Agent Jobs executing these AI-generated PowerShell scripts must run under tightly scoped Proxy Accounts, never `sysadmin`. IP indemnification applies to webhook traffic routing through your enterprise firewall.

---

## 📖 Section 1: Theory – Event-Driven Automation

Welcome back, everyone. Settle in. Today, we are moving from *observability* to *action*. 

For twenty years, we've trained ourselves to wake up at 3:00 AM because a database filegroup filled up. You log in, check the LUN, see there's 500GB free, issue an `ALTER DATABASE` command to add 10GB, and go back to sleep. Why are human beings doing this? A relational database is essentially a complex, stateful factory. If a conveyor belt jams (Error 1105: Filegroup Full), the factory should ideally pause, clear the jam, and notify the floor manager.

But letting AI write your automation requires extreme caution. When dealing with LLMs, we must understand **token mechanics and context truncation**. If you paste a 5,000-line SQL error log into Copilot and ask, "Write a script to fix this," the LLM might truncate the actual root cause hidden at the bottom of the stack trace. Worse, due to the probabilistic nature of LLMs, it might generate a script that expands your file infinitely without checking underlying disk space. 

Here is the deterministic architecture we are building today:

```text
[ SQL Server Engine ] -> Error 1105 Occurs (Data File Full)
       |
       v
[ SQL Server Alert ] -> WMI / Event Trapped
       |
       v
[ SQL Server Agent ] -> Triggers Automated Job (Proxy Account)
       |
       v
[ PowerShell Script ] <== (AI-Generated via IDE & Copilot)
   1. Check Free Disk Space
   2. Expand File by 10% (Max 5GB)
   3. Invoke-RestMethod (Webhook)
       |
       v
[ Teams / Slack ] -> "Incident Auto-Resolved. No PagerDuty needed."
```

> 🎙️ **Instructor Field Note**  
> Let me tell you about a "resume-generating event" from a client last year. A junior DBA used an LLM to write an auto-expand script for `tempdb`. It worked beautifully. Unfortunately, the prompt didn't specify a maximum growth boundary. A Cartesian product query from the reporting team hit `tempdb`, the self-healing script fired repeatedly every 60 seconds, and it filled the entire Tier-1 SAN, taking down 40 other production instances. **Automation without boundaries is just a faster way to crash your datacenter.** Always enforce deterministic limits on AI output.

---

## 🎯 Section 2: Copilot Focus – Generating Remediation Routines

When drafting remediation scripts, your Copilot context is everything. You cannot just ask for a "fix." You must provide the exact parameters.

### Copilot Context Markers & Keywords

| Feature / Marker | Syntax / Usage | DBA Practical Use Case |
| :--- | :--- | :--- |
| **Targeting Context** | `@workspace` | Ensure Copilot reads your existing `SqlServer` module connection strings in your repo. |
| **Referencing Schemas** | `#file:DB_Config.json` | Force Copilot to read your environment thresholds (e.g., max file size limits) before writing the script. |
| **System Rules** | `Use strict ErrorActionPreference` | Append this to every PowerShell prompt to ensure the script stops on failure rather than failing silently. |

### Enterprise-Grade Repository Structure
Before you write the script, ensure your repository looks like this so Copilot has the right context:
```text
📂 dba-automation-repo
 ┣ 📂 config
 ┃ ┗ 📜 storage-thresholds.json
 ┣ 📂 scripts
 ┃ ┗ 📜 Auto-Expand-DataFile.ps1
 ┗ 📂 tests
   ┗ 📜 Test-AutoExpand.ps1
```

---

## 🔬 Section 3: LAB 27 – Hands-on Laboratory

Alright, roll up your sleeves. Open VS Code. Raise your hand if your Azure SQL Edge container isn't running from yesterday.

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| Automate Error 1105 Remediation | `localhost\SQL2022` | 90 Minutes | 1 Setup SQL, 1 PS Script, 1 Webhook Alert |

### Step 1: Create the Vulnerable Scenario
Run this in SSMS or Azure Data Studio. We are creating a database with a tiny, artificially restricted file to easily trigger Error 1105.

```sql
-- Create a tiny database
CREATE DATABASE [SelfHealingDB]
ON PRIMARY (
    NAME = N'SelfHealing_Data', 
    FILENAME = N'/var/opt/mssql/data/SelfHealing_Data.mdf', 
    SIZE = 5MB, 
    MAXSIZE = 10MB, -- Artificial cap to force the error
    FILEGROWTH = 1MB
);
GO

USE [SelfHealingDB];
CREATE TABLE FillMeUp (ID INT IDENTITY(1,1), Filler CHAR(8000));
GO
```

### Step 2: Prompt Copilot for the Remediation Script
Open a new file in VS Code named `Auto-Expand-DataFile.ps1`. Open GitHub Copilot Chat. 
**Do not type "write a script to expand a sql file."** Use this exact, deterministic prompt:

> **Prompt:** `@workspace Create a PowerShell script to remediate SQL Server Error 1105. It must take parameters for ServerName and DatabaseName. Requirements: 1) Use the SqlServer module. 2) Check the underlying OS disk space first. 3) Only increase the MAXSIZE and SIZE of the primary data file by 10MB IF there is at least 1GB of free disk space. 4) Send a JSON payload via Invoke-RestMethod to a Slack webhook URL (use a dummy URL for now). 5) Include Try/Catch blocks logging to Windows Event Viewer or standard out.`

Before you hit Tab to accept the generated code, pause for 5 seconds.

🔍 **Pause & Inspect Checkpoint**
Look closely at line 4 (or wherever your `if` condition is generated). 
- Did Copilot actually query WMI or `Get-Volume` for the disk space? 
- Did it hardcode credentials, or is it using Windows Authentication (`Integrated Security=True`)? 
- *Never deploy an AI script that doesn't validate free space before allocating it.*

### Step 3: Refine and Save the PowerShell
Your AI output should look something like this (adjust as necessary based on your specific Copilot generation):

```powershell
param (
    [string]$ServerName = "localhost",
    [string]$DatabaseName = "SelfHealingDB",
    [string]$WebhookUrl = "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX"
)
$ErrorActionPreference = "Stop"

try {
    # DBA Verification: Check Disk Space (Assuming Windows C: drive for this demo)
    $disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'"
    $freeSpaceGB = [math]::truncate($disk.FreeSpace / 1GB)

    if ($freeSpaceGB -lt 1) {
        throw "Insufficient disk space ($freeSpaceGB GB free) to safely expand database."
    }

    # Connect to SQL and execute expansion
    $query = @"
    ALTER DATABASE [$DatabaseName] 
    MODIFY FILE (NAME = N'SelfHealing_Data', SIZE = 20MB, MAXSIZE = 50MB);
"@
    Invoke-Sqlcmd -ServerInstance $ServerName -Database "master" -Query $query -QueryTimeout 30

    # Alert the team
    $payload = @{ text = "✅ AUTO-REMEDIATION: Expanded data file for $DatabaseName on $ServerName." } | ConvertTo-Json
    Invoke-RestMethod -Uri $WebhookUrl -Method Post -Body $payload -ContentType "application/json"
    
    Write-Output "Remediation successful."
} catch {
    $errorMsg = $_.Exception.Message
    Write-Error "Failed to remediate 1105: $errorMsg"
    # Fallback alert could go here
}
```

### Step 4: Wire it to SQL Server Agent
In a real environment, you would create a SQL Server Alert for Error Number 1105 (Severity 17) and point it to a SQL Agent Job that runs a `CmdExec` or `PowerShell` step calling your script.

For today, manually trigger the script, then go back to SSMS and run:
```sql
-- Trigger the error
INSERT INTO FillMeUp (Filler)
SELECT TOP 2000 'A' FROM sys.objects a CROSS JOIN sys.objects b;
-- This will fail with Error 1105. 
-- Now run your PS script, and rerun the insert. It should succeed!
```

⚡ **Lab Micro-Challenge**
Finished early? Ask Copilot to refactor the PowerShell script to calculate the current file size dynamically using SMO (SQL Server Management Objects) and expand it by exactly 15%, rather than hardcoding "20MB".

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

If your script isn't firing or fixing the issue, check these common traps:

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **"Invoke-Sqlcmd is not recognized"** | Missing PowerShell module on the agent host. | Run `Install-Module -Name SqlServer -Force -AllowClobber` as Admin. |
| **Script runs manually but fails in Agent** | SQL Agent Service Account lacks permissions. | Create a Proxy Account mapped to a Credential with local admin/disk read rights, and assign the Job Step to use the Proxy. |
| **Endless Loop / SAN Filled** | AI generated a blind `ALTER DATABASE` without space checks. | Implement strict `IF ($FreeSpace -gt X)` logic as shown in Step 3. |
| **Error 1105 persists after script runs** | AI modified the wrong logical file name. | Ensure Copilot extracts the specific logical file name from the alert token `$(ESCAPE_SQUOTE(A-LOGICAL-FILE))` passed from the SQL Alert. |
| **Webhook 429 Too Many Requests** | Alert storm triggered the webhook multiple times a second. | Configure the SQL Server Alert's "Delay between responses" to at least 5 minutes. |

---

## ✅ Section 5: Day 27 Verification Checklist

Ensure you have completed and understood the following before logging off today:

- [ ] I can explain why checking underlying disk space is mandatory before executing an AI-generated auto-expand script.
- [ ] I successfully used Copilot with strict parameter requirements to generate PowerShell.
- [ ] I scrutinized the AI-generated PowerShell code specifically for error handling (`Try/Catch`) and deterministic boundaries.
- [ ] I verified that the automated script executes under least-privilege principles (Proxy Accounts vs. sysadmin).
- [ ] My mock webhook successfully fired, proving the communication chain from SQL -> Agent -> PS -> Network works.

---

## 🔮 What's Next: Day 28 Preview

Tomorrow, we tackle **AI-Driven Index Tuning and Parameter Sniffing Remediation**. We'll learn how to feed actual XML execution plans into Copilot to generate highly accurate composite index recommendations, and more importantly, how to use AI to safely validate those indexes against workload histograms before creating them in production. 

*Homework:* Ensure your `AdventureWorks2022` database is restored and you have Query Store enabled on your sandbox instance. We will need the telemetry data.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*