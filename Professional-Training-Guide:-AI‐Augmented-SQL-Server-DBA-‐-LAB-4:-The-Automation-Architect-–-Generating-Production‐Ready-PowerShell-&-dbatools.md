# Professional Training Guide: AI-Augmented SQL Server DBA

## LAB 4: The Automation Architect – Generating Production-Ready PowerShell & dbatools

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 1-3. Proficiency in fundamental PowerShell concepts and familiarity with the `dbatools` module.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Transition DBAs from writing manual syntax to defining architectural intent, leveraging AI to scaffold production-ready PowerShell scripts, `dbatools` integrations, and Pester unit tests in seconds.

By the end of this session, you will be able to:
- **Articulate** the shift from procedural script writing to intent-based AI scaffolding for enterprise database automation.
- **Construct** top-level intent comments and precise Copilot prompts to generate complex `dbatools` fleet health checks.
- **Enforce** defensive programming standards by instructing the AI to natively include `Try/Catch` blocks, logging, and `-ErrorAction Stop` logic.
- **Diagnose** AI hallucinations where the LLM invents non-existent PowerShell cmdlets or incorrect `dbatools` parameters.
- **Validate** AI-generated automation scripts by prompting Copilot to build automated Pester unit tests before execution.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Specification |
| :--- | :--- |
| **IDE** | VS Code (latest) with PowerShell and GitHub Copilot extensions installed. |
| **Subscriptions** | Active GitHub Copilot License (Business or Enterprise). |
| **SQL Server Engine** | SQL Server 2019/2022 (Developer Edition) registered in a local CMS (Central Management Server) or sandbox. |
| **Network / Endpoints** | Outbound HTTPS (TCP 443) to `api.github.com` and PowerShell Gallery (for dbatools/Pester). |
| **OS** | Windows 10/11 / Server 2022 (for native Active Directory authentication). |

🇪🇺 **European Compliance Callout (GDPR):** Fleet health checks often output HTML reports containing server names, IP addresses, and database names (which might contain customer identifiers). Ensure the AI-generated scripts do not broadcast this data via unencrypted SMTP. Instruct Copilot to save reports to a secured, RBAC-controlled internal network share.

🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** AI-generated scripts are incredibly efficient, but they must adhere to the principle of least privilege. Any PowerShell script hitting your Central Management Server (CMS) to evaluate SOX-in-scope databases must run under a Group Managed Service Account (gMSA). Never allow the AI to hardcode or prompt for interactive credential objects (`Get-Credential`) in an automated pipeline.

---

## 📖 Section 1: Theory – Intent-Based Automation

Alright everyone, find your seats. Today is going to save you hundreds of hours this year.

For the last decade, if we wanted to build a fleet-wide health check, we started with a blank PowerShell screen. We spent 20% of our time writing the core `dbatools` logic, and 80% of our time fighting HTML formatting, writing `Try/Catch` blocks, handling connection timeouts, and fixing syntax errors. 

Today, you become an **Automation Architect**. You no longer write the boilerplate. You define the intent. The AI writes the syntax.

However, we must understand the LLM's weakness: **Cmdlet Hallucination.** AI knows what PowerShell *should* look like. If it doesn't know the exact `dbatools` command for backup ages, it will confidently invent `Get-DbaBackupAge` (which doesn't exist; the command is `Get-DbaLastBackup`). You must guide it and verify its output.

Here is the deterministic flow we are building today:

```text
[ DBA Defines Intent ] -> # Write a script using dbatools to check backups...
       |
       v
[ Copilot Context Engine ] -> Evaluates Intent & Workspace
       |
       v
[ AI Code Generation ] 
   1. Scaffolds Params & CmdletBinding
   2. Writes dbatools logic (Get-DbaLastBackup)
   3. Wraps in Try/Catch with Logging
   4. Formats to HTML
       |
       v
[ AI Test Generation ] -> Copilot writes Pester tests to validate logic
       |
       v
[ DBA Reviews & Deploys ] -> Production-Ready Automation Pipeline
```

> 🎙️ **Instructor Field Note**  
> Early in my automation career, I wrote a PowerShell script to drop empty tables. I missed a standard `-ErrorAction Stop` inside the loop. When the network blipped, the script lost its context variable, defaulted to `$null`, and proceeded to blindly drop every table it could reach. **Never deploy an AI-generated PowerShell script that lacks strict error handling.** Today, we will force Copilot to code defensively by default.

---

## 🎯 Section 2: Copilot Focus – Top-Level Intent & Testing

To get Copilot to generate complete scripts rather than mere snippets, we use Top-Level Intent Comments.

### Copilot Context Markers & Keywords

| Feature / Syntax | DBA Practical Use Case |
| :--- | :--- |
| **Top-Level Intent** | `# script: ...` at the top of an empty `.ps1` file to guide inline autocomplete. |
| **Pester Generation** | `@workspace /tests` in Chat to automatically build a `Describe` block for your active script. |
| **System Constraints** | `Use strictly dbatools cmdlets, enforce strict mode, and add standard logging.` |

### Enterprise-Grade Automation Workspace

Set up your folder so Copilot understands this is a modular project:
```text
📂 dba-automation-fleet
 ┣ 📂 scripts
 ┃ ┗ 📜 Get-FleetBackupHealth.ps1
 ┣ 📂 tests
 ┃ ┗ 📜 Get-FleetBackupHealth.Tests.ps1
 ┗ 📂 output
   ┗ 📜 (HTML reports go here)
```

---

## 🔬 Section 3: LAB 4 – Hands-on Laboratory

Open VS Code. Verify your PowerShell extension is active. Let's build a reporting tool that would normally take three hours, in about ten minutes.

**Lab Overview Table**
| Goal | Target Instance | Duration | Deliverables |
| :--- | :--- | :--- | :--- |
| Generate CMS Backup Report & Tests | Local CMS / Sandbox | 90 Minutes | 1 PS Script, 1 HTML Report, 1 Pester File |

### Step 1: The Top-Level Intent

Open a new file named `Get-FleetBackupHealth.ps1`. Do not open the chat yet. At the very top of the file, type this exact comment block and press `Enter`:

```powershell
<#
.SYNOPSIS
    Checks backup health across a Central Management Server (CMS) using dbatools.
.DESCRIPTION
    This script connects to a CMS, retrieves all registered SQL Servers, and uses Get-DbaLastBackup 
    to find databases without a full backup in the last 24 hours. 
    It outputs a styled HTML report to the C:\temp directory.
    Requirements:
    - Use strict error handling (Try/Catch).
    - Use dbatools module exclusively for SQL interactions.
    - Exclude system databases (master, model, msdb, tempdb).
#>
```

Wait 3-5 seconds. Copilot's inline ghost text (gray text) should start scaffolding the `CmdletBinding()` and `param()` block. Press `Tab` to accept it piece by piece. 

### Step 2: Refining with Copilot Chat

If the inline generation stalls or hallucinates, switch to the Copilot Chat window.

> **Prompt:** `@workspace Based on the intent comment in #file:Get-FleetBackupHealth.ps1, generate the complete PowerShell script. Ensure you use Get-DbaRegServer to query the CMS and Get-DbaLastBackup for the backup checks. Format the HTML output using ConvertTo-Html with a basic CSS string so it highlights missing backups in red.`

🔍 **Pause & Inspect Checkpoint**
Before you run this code, scrutinize the `Get-DbaLastBackup` call:
- Did Copilot remember to filter out system databases as requested in the intent?
- Did it handle connection failures to offline servers gracefully, or will the script crash? 
- *Trust, but `Get-Command`.* Verify any suspicious cmdlets actually exist in the `dbatools` module.

### Step 3: Generating Pester Unit Tests

A script isn't production-ready until it's tested. Open a new file named `Get-FleetBackupHealth.Tests.ps1`.

> **Prompt:** `@workspace Write a Pester v5 test script for #file:Get-FleetBackupHealth.ps1. Mock the Get-DbaRegServer and Get-DbaLastBackup commands so the test can run without a live SQL Server connection. Test that the script correctly identifies a database with a backup older than 24 hours.`

⚡ **Lab Micro-Challenge**
Finished early? The AI gave you a basic HTML report. Ask Copilot Chat to modify the script to inject a charting library (like Chart.js) via CDN into the HTML header, turning your simple table into a visual dashboard showing compliant vs. non-compliant databases.

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
| :--- | :--- | :--- |
| **"The term 'Get-DbaBackupStatus' is not recognized"** | LLM hallucinated a cmdlet that sounds real but isn't in `dbatools`. | Correct the AI in chat: "The correct cmdlet is Get-DbaLastBackup. Rewrite it." |
| **Script hangs indefinitely** | An offline server in the CMS caused WMI/SQL connection timeouts. | Prompt AI to add `-ConnectionTimeout 5` to the `dbatools` commands. |
| **Pester tests fail immediately** | Copilot generated Pester v4 syntax, but you have Pester v5 installed. | Explicitly specify "Generate Pester v5 syntax using BeforeAll and It blocks" in your prompt. |
| **HTML output is unreadable raw text** | The AI piped complex objects into `ConvertTo-Html` without selecting properties. | Instruct the AI to `Select-Object Server, Database, LastFullBackup` before piping to HTML. |
| **Hardcoded SA credentials in script** | AI defaulted to standard SQL auth examples. | Reject the code. Prompt: "Rewrite to strictly use Windows Authentication / Integrated Security." |

---

## ✅ Section 5: Day 4 Verification Checklist

- [ ] I can explain the difference between typing syntax and defining architectural intent in PowerShell.
- [ ] I successfully used top-level comment blocks to guide Copilot's inline generation.
- [ ] I verified that the AI utilized genuine `dbatools` cmdlets instead of hallucinating functions.
- [ ] I enforced defensive coding practices (Try/Catch, strict modes) via my AI prompts.
- [ ] I successfully generated a mocked Pester unit test to validate the script logic safely.

---

## 🔮 What's Next: Day 5 Preview

Tomorrow, we combine everything we've learned about architecture and security. In **Day 5: Security Auditing & Automated RBAC Generation**, we will use Copilot to parse complex Active Directory group structures and automatically generate idempotent T-SQL Role-Based Access Control (RBAC) scripts to enforce the Principle of Least Privilege across your entire database fleet.

*Homework:* Review the concepts of Contained Database Users and Server Roles. Have a sandbox database ready with a few dummy schemas created.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*