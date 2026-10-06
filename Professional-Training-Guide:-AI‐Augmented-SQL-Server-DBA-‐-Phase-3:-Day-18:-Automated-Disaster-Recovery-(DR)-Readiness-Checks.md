# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 3: Day 18: Automated Disaster Recovery (DR) Readiness Checks

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Completion of Days 16-17, basic understanding of backup files and PowerShell.  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives

**Module Objective:** Eliminate "Schrödinger's Backup" by using AI to generate robust, automated PowerShell routines that physically validate backup file integrity (`RESTORE VERIFYONLY`) and centralize Disaster Recovery (DR) readiness metrics into an auditable SQL table.

By the end of this module, you will be able to:
1. **Articulate** the difference between a successful backup job and a validated Recovery Point Objective (RPO) achievable during a disaster.
2. **Construct** precise AI prompts to generate PowerShell scripts that dynamically locate the latest `.bak` files across network shares.
3. **Enforce** data integrity by utilizing `RESTORE HEADERONLY` and `RESTORE VERIFYONLY` to mathematically prove backup viability without requiring a full storage footprint.
4. **Diagnose** script failures by safely capturing terminating errors (e.g., corrupt media, torn pages) and logging them gracefully.
5. **Validate** enterprise DR compliance by routing all automated test outcomes into a centralized SQL Server audit table.

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Visual Studio Code (v1.85+) with PowerShell extension |
| **Subscriptions** | GitHub Copilot |
| **SQL Server Engine** | SQL Server 2016+ or Azure SQL Managed Instance |
| **Storage** | A local directory or network share to simulate a backup repository |
| **OS** | Windows 10/11 or Windows Server |

> 🇪🇺 **European Compliance Callout (GDPR):** If you expand this script to actually restore databases (rather than just `VERIFYONLY`), you must ensure the destination server is authorized to house PII. Restoring a production database containing EU citizen data down to a less-secure Dev or QA environment without masking is a severe GDPR violation.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Auditors no longer accept "the backup job succeeded" as proof of DR readiness. SOC2 Type II and SOX compliance require *evidence of restoration testing*. The centralized audit table we build today serves directly as your automated compliance ledger.

---

## 📖 Section 1: Theory – Schrödinger's Backup

Welcome back, everyone. Take your seats. Today we tackle the single most important job you have as a DBA: **Protecting the data.**

There is a famous saying in our industry: *"You don't have a backup until you have successfully restored it."* Until that moment, your backup is existing in a quantum state—it is both perfectly fine and totally corrupted at the same time. We call this Schrödinger's Backup.

RPO (Recovery Point Objective) is how much data you are allowed to lose. RTO (Recovery Time Objective) is how fast you have to get it back online. 

If your nightly backup job reports "Success," but the underlying `.bak` file was written to a failing SAN disk, your RPO is destroyed. The only way to know is to test it. Doing this manually for hundreds of databases is impossible. 

```
┌─────────────────────────────────────────────────────────────┐
│ AUTOMATED DR VALIDATION PIPELINE                            │
│                                                             │
│  [PowerShell Automation Host]                               │
│  1. Scan \\SAN\Backups\ for latest .bak files               │
│         │                                                   │
│         ▼                                                   │
│  [SQL Server Engine]                                        │
│  2. Issue: RESTORE HEADERONLY FROM DISK = '...'             │
│  3. Issue: RESTORE VERIFYONLY FROM DISK = '...'             │
│         │                                                   │
│         ▼                                                   │
│  [Audit Logging]                                            │
│  4. Write Status (Valid/Corrupt), LSNs, and Time to DB      │
└─────────────────────────────────────────────────────────────┘
```

> 🎙 **Instructor Field Note:** Early in my career, I was managing a massive billing database. The third-party backup tool reported 100% success for six months. One morning, the SAN crashed. We went to restore, and SQL Server threw a fatal error: `The media family on device is incorrectly formed`. The backup agent had been truncating the file header for six months, and nobody noticed because nobody tested the restores. I nearly lost my job. Automate your `VERIFYONLY` checks, or your backups are just imaginary safety nets.

---

## 🎯 Section 2: Copilot Focus – Scripting Defensive Operations

When generating disaster recovery scripts, we must prompt Copilot to be extremely defensive. Network shares drop, files get locked by antivirus, and backups get corrupted.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **Defensive File Handling** | `"Ensure the file is not locked before testing"` | Preventing the script from crashing if a backup is currently writing. |
| **Try/Catch SQL Logic** | `"Capture the exact SQL exception message"` | Logging the specific `VERIFYONLY` error (e.g., checksum failure) instead of a generic PS error. |
| **Audit Integration** | `"Write the result back to table dbo.BackupAudit"` | Creating a permanent, queryable history of DR tests for auditors. |

### Enterprise DBA Workspace Organization

```
DR-Automation-Workspace/
├── Schema/
│   └── 01_Create_Audit_Table.sql    <-- The compliance ledger
├── Scripts/
│   └── 02_Verify_Backups.ps1        <-- The AI-generated testing engine
└── Mock_Data/
    ├── ValidBackup.bak              
    └── CorruptBackup.bak            <-- Our sabotage file
```

---

## 🔬 Section 3: LAB 18 – Hands-on Laboratory

Today, we are going to build an automated auditor. We will create a logging table, use Copilot to write a PowerShell script that tests backup files, and then we will intentionally feed it a corrupted file to ensure it alerts us properly.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Automate `RESTORE VERIFYONLY` checks and log the outcomes to a central SQL table. |
| **Target Instance** | Local Developer Edition |
| **Duration** | 90 Minutes |
| **Deliverables** | A SQL Audit Table and a defensive PowerShell testing script. |

### Step 1: Create the Compliance Ledger

Open Azure Data Studio or SSMS and run this T-SQL to create your audit table. We will use `tempdb` for the lab, but in reality, this lives in your `DBA_Admin` database.

```sql
USE tempdb;
GO
CREATE TABLE dbo.DR_VerificationAudit (
    AuditID INT IDENTITY(1,1) PRIMARY KEY,
    DatabaseName VARCHAR(128) NOT NULL,
    BackupFile VARCHAR(500) NOT NULL,
    CheckDate DATETIME DEFAULT GETDATE(),
    IsValid BIT NOT NULL,
    ErrorMessage VARCHAR(MAX) NULL
);
GO
-- Create a quick test backup
BACKUP DATABASE model TO DISK = 'C:\temp\Model_Valid.bak' WITH INIT;
GO
```

### Step 2: The Copilot PowerShell Prompt

Open VS Code, create a new file named `Verify-Backups.ps1`, and ensure the language mode is set to PowerShell.

Open Copilot Chat (`Ctrl+Alt+I`) and type this exact prompt:

> *"Act as a Senior SQL Server Reliability Engineer. Write a PowerShell script that does the following: 
> 1. Finds the newest `.bak` file in `C:\temp\`.
> 2. Connects to `localhost` and runs `RESTORE VERIFYONLY FROM DISK = '<filename>'`.
> 3. Uses a `Try/Catch` block to catch any restoration errors.
> 4. Regardless of success or failure, runs an `INSERT` statement into `tempdb.dbo.DR_VerificationAudit` logging the DatabaseName, BackupFile path, IsValid (1 or 0), and the exact ErrorMessage if it failed.
> Do not use SMO; use standard `Invoke-Sqlcmd` for the SQL execution."*

### Step 3: Review and Refine the Code

Look closely at the AI output. 

> 🔍 **Pause & Inspect Checkpoint:**
> 1. Did Copilot use `Get-ChildItem | Sort-Object LastWriteTime -Descending | Select-Object -First 1` to find the newest file?
> 2. Did it wrap the `Invoke-Sqlcmd` call for `RESTORE VERIFYONLY` inside a `Try/Catch`?
> 3. *Raise your hand if your AI forgot to escape the file path quotes in the SQL string.* (e.g., `FROM DISK = '$($file.FullName)'`). If it messed up the string interpolation, fix it!

### Step 4: The Sabotage Test

First, run the script as-is. It should pick up `Model_Valid.bak`, test it, and insert a success row into your audit table.
Check the table: `SELECT * FROM tempdb.dbo.DR_VerificationAudit;`

Now, let's play the villain. We are going to simulate a SAN corruption.
1. Open Notepad. 
2. Type the words: `"This is a totally corrupted fake backup file."`
3. Save the file as `C:\temp\Model_Corrupt.bak`. (Because it is newer, the script will pick this one next).

Run your PowerShell script again.

> ⚡ **Lab Micro-Challenge:** Query your audit table again. You should see a new row with `IsValid = 0`. What does the `ErrorMessage` say? It should say something like *"The media family on device is incorrectly formed."* You have successfully automated disaster detection! 

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Backup files are massive and fragile. Expect these real-world issues:

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **`Access Denied` on RESTORE** | The SQL Server Service account does not have read permissions to the file share. | The *SQL Server Engine*, not your PowerShell user, executes the `RESTORE`. Grant the SQL Service Account read access to the share. |
| **Script hangs for hours** | `RESTORE VERIFYONLY` reads the entire file. For a 5TB database, this takes time. | Prompt Copilot: *"Add logic to run this via SQL Server Agent Jobs asynchronously, rather than making PowerShell wait."* |
| **`Invoke-Sqlcmd is not recognized`** | The `SqlServer` module isn't loaded. | Add `Import-Module SqlServer` to the top of the script. |
| **False Positives on Corrupt Files** | VERIFYONLY doesn't catch internal data corruption, just media corruption. | Add `WITH CHECKSUM` to your primary backup jobs so `VERIFYONLY` recalculates the page checksums. |

---

## ✅ Section 5: Day 18 Verification Checklist

Confirm your DR automation is bulletproof:
- [ ] I created a centralized compliance audit table for DR readiness.
- [ ] I successfully generated a PowerShell script that finds the most recent `.bak` file.
- [ ] I verified that the script securely executed `RESTORE VERIFYONLY`.
- [ ] I tested the `Try/Catch` logic by feeding the script a simulated corrupt backup file.
- [ ] I confirmed the error was gracefully caught and logged to the SQL table instead of crashing the script.

---

## 🔮 What's Next: Day 19 Preview

You have mastered index maintenance and backup validation using PowerShell. But how do we monitor the real-time health of AlwaysOn Availability Groups across multiple data centers?

In **Day 19: Availability Group Health Monitoring**, we will use Copilot to write aggressive, real-time alerting scripts. We will query the AG DMVs to calculate replica synchronization lag in seconds and automatically trigger warnings if the secondary falls too far behind the primary!

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*