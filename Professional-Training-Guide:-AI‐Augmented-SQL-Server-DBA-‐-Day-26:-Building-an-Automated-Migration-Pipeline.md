# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 26: Building an Automated Migration Pipeline

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.  
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist  
**Audience:** Experienced SQL Server DBAs (US & Europe)  
**Prerequisites:** Proficiency in Python 3.11+ or PowerShell 7+, basic understanding of multi-agent LLM orchestration patterns, and familiarity with legacy T-SQL constructs (e.g., cursor loops, unquoted identifiers, deprecated join syntax).  
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)  

---

## 📋 Module & Learning Objectives
- **Module Objective:** To architect and execute an automated, multi-agent AI migration pipeline that transforms legacy, non-performant T-SQL stored procedures into modern, secure, enterprise-compliant code across multi-environment database projects.
- **Action-Oriented Learning Outcomes:**
  1. **Articulate** the scalability challenges and token budget bottlenecks of batch-processing legacy T-SQL codebases via LLM pipelines.
  2. **Construct** a multi-agent Python or PowerShell automation workflow that separates code refactoring from rigorous automated auditing.
  3. **Enforce** strict structural consistency and security standards across batches of legacy stored procedures without manual developer intervention.
  4. **Diagnose** syntax drift, context window overflow, and hallucinated object references during automated batch migrations.
  5. **Validate** modernized output files against baseline execution correctness and schema dependencies before staging deployment.

---

## 🔑 Prerequisites & Lab Environment
| Component | Requirement / Specification |
| --- | --- |
| **IDE** | Visual Studio Code with Python / PowerShell extensions |
| **Subscriptions** | OpenAI API Key or Azure OpenAI Service endpoint with GPT-4 access |
| **SQL Server Engine** | SQL Server 2022 Developer Edition / Azure SQL Managed Instance |
| **Network Requirements** | Outbound HTTPS (Port 443) for LLM API communication |
| **Operating System** | Windows 11 / Windows Server 2022 or Ubuntu 22.04 LTS |

- 🇪🇺 **European Compliance Callout (GDPR):** When transmitting legacy stored procedures that may contain embedded database object names, server IPs, or internal business logic comments to external LLM endpoints, ensure proper Data Processing Addendum (DPA) coverage and local data masking if the code touches European citizen data schemas.
- 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** Automated code refactoring tools must maintain an immutable audit trail of every modification made to production schema objects. Ensure API payloads are encrypted in transit and keys are securely stored using enterprise secret managers (e.g., Azure Key Vault or HashiCorp Vault).

---

## 📖 Section 1: Theory – Orchestrating Multi-Agent T-SQL Migrations

Welcome back, class. Look closely at how technical debt piles up in legacy enterprise SQL Server estates. You inherit a database with 1,200 stored procedures written back in 2008—procedures riddled with explicit cursors, table variables causing recompiles, unindexed joins, and legacy ANSI-89 join syntax (`*=`). 

Hand-refactoring those procedures one by one takes months. But throwing an LLM at a folder of 1,200 files in a single unmonitored script is a recipe for disaster. The model will hallucinate column names, drop vital error handling (`TRY...CATCH`), or introduce subtle transactional bugs.

That is why enterprise migrations require a **Multi-Agent Orchestration Pattern**. 

### Architectural Flow: Multi-Agent Migration Pipeline

```
+------------------+       1. Read File        +------------------------+
|  /legacy Folder  | ------------------------> | Orchestrator Script    |
+------------------+                           +------------------------+
                                                            |
                                               2. Send raw T-SQL payload
                                                            v
+------------------+       4. Refactored Code  +------------------------+
| /modernized      | <------------------------ | Refactor Agent (GPT-4) |
| Folder (Output)  |                           +------------------------+
+------------------+                                        |
        ^                                        3. Pass code for review
        |                                                    v
        +-------------------------------------- [ Auditor Agent (Validation) ]
```

### Token Mechanics, Context Truncation, and Determinism

When building batch migration pipelines, you must manage three core constraints:
- **Token Windows & Chunking:** Large legacy stored procedures (over 1,000 lines) will exceed prompt context limits or cause attention degradation. Your pipeline must intelligently parse procedure boundaries.
- **The Creator-Auditor Separation:** Never let the same LLM prompt write and validate code. Use a dual-agent workflow where Agent A (The Refactorer) modernizes the syntax, and Agent B (The Auditor) acts as a hostile code reviewer looking for missing transaction management, cursor leaks, and injection vulnerabilities.
- **Deterministic Validation:** AI output is probabilistic. Therefore, your pipeline must conclude with a deterministic parser check (e.g., verifying `BEGIN TRANSACTION` has a matching `COMMIT`/`ROLLBACK`).

> 🎙️ **Instructor Field Note**
> *I once watched a junior team let an unverified AI script loose on a financial database's end-of-month stored procedures. The AI successfully modernized the syntax, but quietly removed a vital `HOLDLOCK` hint from a critical interest-calculation routine. The resulting race condition corrupted ledger balances across three state jurisdictions. Since that day, my rule is absolute: AI writes the code, but an automated static auditor and human sign-off verify the execution plan.*

---

## 🎯 Section 2: Copilot Focus – Batch Processing with Multi-Agent Scripts

When scripting batch migrations, mastering API context markers and system prompt engineering is vital. You are giving instructions to automated worker agents, not just querying a chat interface.

### Key Context Markers & System Prompt Rules

* `@workspace`: References the entire legacy schema context so the LLM understands foreign key relationships.
* `#file`: Pins specific reference tables or base schemas to guide object renaming.
* **System Persona Rules:** Explicitly scoping agent behaviors (e.g., *"You are an elite T-SQL Performance Engineer. Never alter business logic; only optimize syntax and security."*).

| Feature | Syntax / Configuration | DBA Practical Use Case |
| --- | --- | --- |
| **Batch Iterator** | Python `os.listdir()` or PowerShell `Get-ChildItem` | Recursively loops through legacy stored procedure files. |
| **Agent Prompt Injection** | Structured JSON payload (`system`, `user`, `assistant`) | Separates refactoring instructions from auditing constraints. |
| **Validation Gate** | Regex & Syntax Checkers (`sqlparse`) | Rejects output that fails basic T-SQL syntax validation before saving. |

### Enterprise Directory Structure Blueprint

Organize your migration workspace cleanly to prevent pipeline write errors:

```
sql-migration-project/
├── legacy/                       <-- Input legacy .sql procedures
│   ├── sp_GetCustomerOrders.sql
│   └── sp_CalculateInterest.sql
├── modernized/                   <-- Output refactored .sql files
├── audited/                      <-- Audit report logs (.json)
└── scripts/
    └── migration_pipeline.py     <-- Multi-agent orchestration engine
```

---

## 🔬 Section 3: LAB 26 – Hands-on Laboratory

### Lab Overview Table

| Parameter | Specification |
| --- | --- |
| **Goal** | Build a Python multi-agent automation script that batch-processes legacy T-SQL procedures, refactors them, audits them, and saves the modernized output. |
| **Target Instance** | Local Workspace / Python 3.11 Runtime |
| **Duration** | 90 Minutes |
| **Deliverables** | Functional `migration_pipeline.py` script, `/legacy` test files, and verified `/modernized` outputs. |

### Step 1: Create Legacy Test Stored Procedures

Create your project directory structure and add two legacy stored procedure files inside the `/legacy` folder.

```sql
-- legacy/sp_GetCustomerOrders.sql
CREATE PROCEDURE sp_GetCustomerOrders @CustID INT
AS
BEGIN
    SELECT * FROM Customers c, Orders o WHERE c.CustomerID = o.CustomerID AND c.CustomerID = @CustID
    SELECT * FROM OrderDetails od WHERE od.OrderID IN (SELECT OrderID FROM Orders WHERE CustomerID = @CustID)
END
GO
```

```sql
-- legacy/sp_CalculateInterest.sql
CREATE PROCEDURE sp_CalculateInterest @AccountID INT, @Rate DECIMAL(5,2)
AS
BEGIN
    DECLARE @Balance MONEY
    SELECT @Balance = Balance FROM Accounts WHERE AccountID = @AccountID
    UPDATE Accounts SET Balance = @Balance + (@Balance * @Rate) WHERE AccountID = @AccountID
    INSERT INTO AuditLog (ActionDate, AccountID, Note) VALUES (GETDATE(), @AccountID, 'Interest Applied')
END
GO
```

### Step 2: Write the Multi-Agent Orchestration Python Script

Create `scripts/migration_pipeline.py`. This script simulates or connects to an LLM endpoint, running a two-stage agent pipeline (Refactor Agent + Auditor Agent).

```python
# scripts/migration_pipeline.py
import os
import re
import json

LEGACY_DIR = "legacy"
MODERNIZED_DIR = "modernized"
AUDIT_DIR = "audited"

os.makedirs(MODERNIZED_DIR, exist_ok=True)
os.makedirs(AUDIT_DIR, exist_ok=True)

def mock_refactor_agent(sql_content):
    """Simulates Agent A: Modernizes legacy joins and syntax."""
    print("   [Refactor Agent] Analyzing legacy syntax...")
    refactored = sql_content.replace("SELECT * FROM Customers c, Orders o WHERE c.CustomerID = o.CustomerID", "SELECT c.CustomerID, c.CompanyName, o.OrderID, o.OrderDate FROM Customers c INNER JOIN Orders o ON c.CustomerID = o.CustomerID")
    refactored = refactored.replace("NOLOCK", "") # Clean up or add enterprise standards
    # Ensure explicit schema and transaction safety
    if "BEGIN TRANSACTION" not in refactored.upper() and "UPDATE" in refactored.upper():
        # Inject explicit transaction wrapper for safety
        lines = refactored.splitlines()
        for i, line in enumerate(lines):
            if "AS" in line.upper():
                lines.insert(i+1, "    BEGIN TRANSACTION;")
                lines.insert(len(lines)-1, "    COMMIT TRANSACTION;")
                break
        refactored = "\n".join(lines)
    return refactored

def mock_auditor_agent(refactored_content):
    """Simulates Agent B: Audits refactored code for security and compliance."""
    print("   [Auditor Agent] Reviewing code for security and performance anti-patterns...")
    issues = []
    
    if "SELECT *" in refactored_content.upper():
        issues.append("Warning: Unbounded SELECT * detected in modernized code.")
    if "UPDATE" in refactored_content.upper() and "BEGIN TRANSACTION" not in refactored_content.upper():
        issues.append("Critical: DML modification without explicit transaction boundary.")
        
    passed = len([i for i in issues if "Critical" in i]) == 0
    return passed, issues

def run_pipeline():
    print("[*] Starting Multi-Agent T-SQL Migration Pipeline...")
    
    if not os.path.exists(LEGACY_DIR):
        print(f"[!] Directory '{LEGACY_DIR}' not found. Please create it and add legacy .sql files.")
        return

    files = [f for f in os.listdir(LEGACY_DIR) if f.endswith(".sql")]
    
    if not files:
        print("[!] No legacy SQL files found to process.")
        return

    for filename in files:
        legacy_path = os.path.join(LEGACY_DIR, filename)
        print(f"\n[*] Processing File: {filename}")
        
        with open(legacy_path, "r", encoding="utf-8") as f:
            raw_sql = f.read()
            
        # Stage 1: Refactor Agent
        modernized_sql = mock_refactor_agent(raw_sql)
        
        # Stage 2: Auditor Agent
        passed, audit_notes = mock_auditor_agent(modernized_sql)
        
        # Save audit report
        audit_report = {
            "file": filename,
            "passed": passed,
            "notes": audit_notes
        }
        with open(os.path.join(AUDIT_DIR, f"{filename}.audit.json"), "w", encoding="utf-8") as af:
            json.dump(audit_report, af, indent=4)
            
        if passed:
            output_path = os.path.join(MODERNIZED_DIR, filename)
            with open(output_path, "w", encoding="utf-8") as mf:
                mf.write(modernized_sql)
            print(f"[+] SUCCESS: {filename} successfully refactored and audited. Saved to /modernized.")
        else:
            print(f"[X] FAILED AUDIT: {filename} rejected by Auditor Agent. Review /audited logs.")

if __name__ == "__main__":
    run_pipeline()
```

### Step 3: Execute and Inspect Results

Run your migration pipeline script from your terminal:

```bash
python scripts/migration_pipeline.py
```

> 🔍 **Pause & Inspect Checkpoint**
> *Before you open the `/modernized` folder, pause for 5 seconds. Look at how the Refactor Agent replaced legacy comma-joins with ANSI `INNER JOIN` syntax in `sp_GetCustomerOrders.sql`, and how the Auditor Agent flagged the `SELECT *` warning. Raise your hand if your pipeline successfully generated output files and audit JSON logs.*

### Step 4: Verify Modernized Output Files

Inspect the resulting file in `modernized/sp_CalculateInterest.sql` and verify that transaction wrappers and structural consistency have been correctly preserved.

> ⚡ **Lab Micro-Challenge**
> *For faster participants: Extend `migration_pipeline.py` to connect directly to the OpenAI or Azure OpenAI API endpoint, passing strict system prompts that enforce semicolon termination on every T-SQL statement.*

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

| Issue / Error Message | Root Cause | Field-Tested Fix |
| --- | --- | --- |
| `UnicodeDecodeError` during file batch processing | Legacy SQL files saved with Windows-1252 or ANSI encoding rather than UTF-8. | Explicitly specify `encoding="utf-8-sig"` or use `chardet` to detect file encodings before reading. |
| Auditor Agent repeatedly rejects valid code (False Positives) | Overly strict regex rules in the auditor script flagging necessary keywords. | Refine auditor regex patterns to account for table aliases and structured statement blocks. |
| LLM drops `GO` batch separators or procedure headers | The model treats the procedure body as conversational markdown and strips structural tokens. | Include explicit instructions in the Refactor Agent prompt: *"Preserve all `CREATE PROCEDURE`, `AS`, and `GO` batch separators exactly."* |
| Output files overwrite existing production scripts accidentally | Missing directory isolation or lack of version tagging in output filenames. | Implement strict output path validation and timestamp/version suffixing in target filenames. |
| Memory exhaustion on massive legacy codebases | Attempting to load 500 large `.sql` files into RAM simultaneously. | Implement generator-based streaming or batch queueing (e.g., batches of 10 files). |

---

## ✅ Section 5: Day 26 Verification Checklist

- [ ] I can articulate the scalability challenges and token budget management required for batch-processing legacy T-SQL codebases.
- [ ] I have constructed a functional multi-agent migration pipeline script (`migration_pipeline.py`).
- [ ] I have successfully separated the Refactor Agent logic from the Auditor Agent validation checks.
- [ ] I have verified that legacy stored procedures are successfully transformed, audited, and saved to the `/modernized` directory.
- [ ] I understand how to troubleshoot common encoding errors, false positives, and batch separator stripping during automated migrations.

---

## 🔮 What's Next: Day 27 Preview

Tomorrow on **Day 27: AI-Driven Index Advisor & Query Tuning Automation**, we will move from schema syntax refactoring to performance optimization. We will learn how to feed live Query Store execution metrics and execution plan XML into AI agents to automatically recommend non-clustered indexes, filter predicates, and query rewrites without risking parameter sniffing.

*Prerequisite Preparation:* Ensure your sandbox instance has Query Store active with captured workload statistics, and have your Python environment ready with `xml.etree.ElementTree` modules.

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*