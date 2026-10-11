# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 17: PowerShell & dbatools Integration

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Phase 1 & 2, Basic PowerShell familiarity, dbatools module installed.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Master fleet-wide SQL Server administration by combining the immense power of the `dbatools` PowerShell module with GitHub Copilot to rapidly author safe, scalable, and modular automation scripts.

By the end of this module, you will be able to:
1. **Articulate** the difference between single-instance T-SQL automation and multi-instance fleet management using PowerShell and SMO (SQL Management Objects).
2. **Construct** AI prompts that explicitly force Copilot to use modern `dbatools` commands instead of deprecated `SQLPS` or raw `Invoke-Sqlcmd` spaghetti code.
3. **Enforce** safety rails in AI-generated scripts by mandating `-WhatIf` parameters, `Try/Catch` blocks, and robust transcript logging.
4. **Diagnose** PowerShell execution policy blocks and Copilot hallucinations regarding missing or imaginary dbatools parameters.
5. **Validate** a multi-server migration script (e.g., syncing SQL Agent Jobs or Logins) in a safe sandbox environment.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Visual Studio Code (v1.85+) with the **PowerShell extension** installed. |
| **Subscriptions** | GitHub Copilot |
| **Modules** | PowerShell 5.1 or 7+, `dbatools` module (`Install-Module dbatools`) |
| **Network** | WinRM / Port 1433 access between your workstation and test SQL instances. |
| **OS** | Windows 10/11 or Windows Server |

> 🇪🇺 **European Compliance Callout (GDPR):** When writing scripts that migrate Logins or query user permissions across environments, ensure your AI prompts do not contain real usernames, SIDs, or domain names. Use `CONTOSO\` or `TESTDOMAIN\` as placeholders in your prompts.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Fleet-wide execution scripts are highly dangerous if compromised. We will enforce strict logging (`Start-Transcript`) in our AI prompts to ensure every administrative action taken by the PowerShell script is auditable for SOX compliance.

---

## 📖 Section 1: Theory – Modern Fleet Management with dbatools

Alright, folks, take your seats. We are shifting gears today. For the past two weeks, we’ve been using a sniper rifle: T-SQL. T-SQL is perfect for deep, surgical performance tuning on a *single* instance. 

But what happens when your CTO walks in and says, *"We just acquired a company. I need you to sync 150 SQL Agent Jobs and 300 Logins across 50 instances by Monday"*? If you try to do that with T-SQL and linked servers, you'll be working until Christmas. 

Enter **PowerShell and dbatools**. 
`dbatools` is the community-standard PowerShell module for SQL Server DBAs. It abstracts the highly complex SQL Management Objects (SMO) .NET library into hundreds of easy-to-use commands like `Copy-DbaLogin` or `Get-DbaAgentJob`.

Here is our new architectural flow for fleet management:

```text
┌─────────────────────────────────────────────────────────────┐
│                 YOUR IDE (VS Code)                          │
│                                                             │
│  ┌──────────────────┐    ┌───────────────────────────────┐  │
│  │ .ps1 Script      │───▶│ Copilot Context Window        │  │
│  │ (PowerShell)     │    │ (Understands dbatools syntax) │  │
│  └──────────────────┘    └──────────────┬────────────────┘  │
│                                         │                   │
└─────────────────────────────────────────┼───────────────────┘
                                          │ HTTPS
                                          ▼
                            ┌─────────────────────────────┐
                            │   GitHub Copilot Backend    │
                            │   (LLM Inference Engine)    │
                            └──────────────┬──────────────┘
                                           │
                                           ▼
                            ┌─────────────────────────────┐
                            │ AI-Generated Automation:    │
                            │ Copy-DbaAgentJob -Source A  │
                            │ -Destination B -WhatIf      │
                            └─────────────────────────────┘
```

### The LLM Context Problem with PowerShell
Copilot knows PowerShell *very* well. But historically, Microsoft pushed the terrible `SQLPS` module (which heavily used `Invoke-Sqlcmd`). If you aren't explicit in your prompts, the LLM will hallucinate ancient, clunky ways of managing SQL Server. You **must** command it to use `dbatools`.

> 🎙 **Instructor Field Note:** A few years ago, an admin used an LLM to write a script to "restart SQL services on all non-production servers." The AI generated a beautiful `Get-Service | Restart-Service` loop. The admin didn't realize the AI had misconfigured the AD filter, and it pulled *all* servers, including the primary AG replica for the billing system. The script lacked a `-WhatIf` switch. The outage lasted 45 minutes. **Never run an AI-generated loop against a server array without `-WhatIf` and visual confirmation.**

---

## 🎯 Section 2: Copilot Focus – Multi-Instance Scripting

Today, we are moving out of Azure Data Studio and strictly into **Visual Studio Code**, utilizing the PowerShell extension.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **Explicit Module Enforcement** | `"Using the dbatools module..."` | Forces Copilot to avoid legacy `SQLPS` or generic WMI calls. |
| **Safety Switches** | `"Include the -WhatIf parameter"` | Simulates the execution of destructive/modifying commands. |
| **Error Handling Injection** | `"Wrap this in a Try/Catch block..."` | Ensures the script doesn't blindly continue if Server #3 out of 50 is offline. |

---

## 🔬 Section 3: LAB 17 – Hands-on Laboratory

Let's build a real-world DBA tool. We need a script that synchronizes missing SQL Agent jobs from a primary server to a disaster recovery (DR) server, but we want it fully logged and safely executed.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Generate a robust PowerShell script to synchronize SQL Agent jobs using dbatools. |
| **Target Instance** | Two local SQL instances (or simulate with one instance acting as both for code generation). |
| **Duration** | 90 Minutes |
| **Deliverables** | A parameterized `.ps1` script with error handling and transcript logging. |

### Step 1: Prepare VS Code
1. Open **VS Code**.
2. Create a new file named `Sync-SqlJobs.ps1`.
3. Look at the bottom right corner of VS Code—ensure the language mode is set to **PowerShell**, not Plain Text.

### Step 2: The Copilot Chat Prompt
Open the Copilot Chat panel. We are going to feed it a highly structured prompt to get enterprise-grade output. Type this exactly:

> *"Act as a Senior SQL Server DBA. Write a PowerShell script using the `dbatools` module to synchronize SQL Agent Jobs from a Source server to a Destination server. 
> Requirements:
> 1. Use the `Copy-DbaAgentJob` command.
> 2. Accept `$Source` and `$Destination` as mandatory parameters.
> 3. Implement a `Try/Catch` block. If the connection fails, log an error and exit.
> 4. Use `Start-Transcript` to log all output to `C:\temp\job_sync_log.txt`.
> 5. Append the `-WhatIf` switch to the copy command for safety."*

### Step 3: Review the Generated Code
Copilot will generate a script block. It should look something like this:

```powershell
param (
    [Parameter(Mandatory=$true)]
    [string]$Source,

    [Parameter(Mandatory=$true)]
    [string]$Destination
)

$TranscriptPath = "C:\temp\job_sync_log.txt"
Start-Transcript -Path $TranscriptPath -Append

try {
    Write-Host "Starting synchronization of SQL Agent Jobs from $Source to $Destination..."
    
    # AI-Generated dbatools command
    Copy-DbaAgentJob -Source $Source -Destination $Destination -Force -WhatIf
    
    Write-Host "Synchronization simulation complete."
}
catch {
    Write-Error "An error occurred during job synchronization: $_"
}
finally {
    Stop-Transcript
}
```

> 🔍 **Pause & Inspect Checkpoint:** 
> 1. Look at the `Copy-DbaAgentJob` line. Did Copilot include the `-WhatIf` switch as requested?
> 2. Did it include the `-Force` switch? (AI sometimes adds this to overwrite existing jobs. Is that what you want? If not, remove it).
> 3. Does the directory `C:\temp\` actually exist on your machine? If not, the transcript will fail.

### Step 4: Iterative Refinement & Execution
Let's refine it. Tell Copilot Chat:
> *"Modify the script to ONLY copy jobs where the job name starts with 'DBA_Maint_'."*

Copilot will likely introduce `Get-DbaAgentJob` combined with a `Where-Object` filter, piping it into `Copy-DbaAgentJob`.

Once it looks right, save the file. Open a terminal in VS Code and run it against your test instances:
`.\Sync-SqlJobs.ps1 -Source "Localhost\SQL2022" -Destination "Localhost\SQLDR"`

> ⚡ **Lab Micro-Challenge:** Ask Copilot to add an email notification block at the end of the script using `Send-MailMessage` or `dbatools`'s `Send-DbaMailMessage` if the `catch` block is triggered.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **`Copy-DbaAgentJob is not recognized...`** | dbatools module is not installed or imported. | Run `Install-Module dbatools -Scope CurrentUser` and `Import-Module dbatools`. |
| **File cannot be loaded because running scripts is disabled.** | Windows Execution Policy is set to Restricted. | Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`. |
| **Copilot uses `Invoke-Sqlcmd` instead of dbatools.** | The prompt was too vague. | Remind the LLM explicitly: *"Do not use Invoke-Sqlcmd. Use only native dbatools cmdlets."* |
| **Transcript path not found.** | The AI hardcoded a path that doesn't exist on your OS. | Ensure `C:\temp` exists, or change the script to use `$env:TEMP`. |
| **Script runs but does nothing.** | You left `-WhatIf` on the command! | Good! That means the safety net worked. Remove `-WhatIf` only when you are 100% sure of the target. |

---

## ✅ Section 5: Day 17 Verification Checklist

- [ ] I successfully installed and imported the `dbatools` module in VS Code.
- [ ] I forced Copilot to generate a PowerShell script utilizing specific `dbatools` cmdlets.
- [ ] The generated script included a `Try/Catch` block and `Start-Transcript` for audit logging.
- [ ] I validated the script's intent by running it safely with the `-WhatIf` parameter.
- [ ] I successfully parameterized the script to accept dynamic Source and Destination server names.

---

## 🔮 What's Next: Day 18 Preview

Today we moved objects between servers. Tomorrow, we secure the enterprise. 

In **Day 18: Security Auditing & RBAC Scripting**, we will use Copilot and dbatools to write a fleet-wide security auditor. We will query 50 instances simultaneously to find orphaned users, accounts with `sysadmin` privileges that shouldn't have them, and generate a beautiful HTML compliance report for the security team. 

Class dismissed!

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*