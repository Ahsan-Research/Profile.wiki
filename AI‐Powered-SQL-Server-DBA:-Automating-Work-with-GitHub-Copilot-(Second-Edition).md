# AI-Powered SQL Server DBA  
### Automating Work with GitHub Copilot  
**(Enterprise Edition – Second Edition, 2026)**

**Audience:** USA & Europe Enterprise SQL Server DBAs, Database Developers, Data Engineers, and Platform Leaders  
**Focus:** GitHub Copilot Business / Enterprise + Microsoft MSSQL extension + SQL Server 2025  
**Philosophy:** AI generates. The engine validates. The human DBA governs.

---

## Copyright & Disclaimer

**AI-Powered SQL Server DBA: Automating Work with GitHub Copilot**  
*(Enterprise Edition – Second Edition, 2026)*

Copyright © 2026 by Ahsan Kabir. All rights reserved.

No part of this publication may be reproduced, distributed, or transmitted in any form or by any means without prior written permission of the publisher, except for brief quotations in critical reviews and certain noncommercial uses permitted by copyright law.

---

### ⚠️ Critical Technical & AI Disclaimer

This book covers the professional use of **GitHub Copilot Business and Enterprise**, Agent Mode, and the Microsoft MSSQL extension for Visual Studio Code in SQL Server 2019–2025 and Azure SQL environments.

**AI models are probabilistic, not deterministic.**  
They hallucinate. They can generate syntactically valid but logically catastrophic T-SQL. They can propose destructive commands, invent columns, suggest harmful indexes, and deliver confident explanations that are wrong.

All techniques, prompts, scripts, and labs in this book are for **educational and professional development purposes**.  

**Always, without exception:**
- Work first in development, sandbox, or non-production environments.
- Review every proposed tool call before approving it.
- Validate results against the SQL Server engine, execution plans, and business rules.
- Follow your organization’s change-control, security, data-classification, and AI-usage policies.

The author and publisher assume **no responsibility** for data loss, downtime, security incidents, compliance violations, or any other consequences arising from the use of AI-generated code or recommendations.

**You are the engineer. The AI is the tool. You own the blast radius.**

---

## Dedication

To the SQL Server DBAs still answering the phone at 2:17 a.m.

To those who have stared at blocking chains until their eyes burned,  
restored databases from backups they hoped were good,  
and quietly kept the business running while everyone else slept.

The tools are changing.  
The coffee is still required.  
The mission remains the same:  
**Keep the data safe. Keep the systems running. Keep the humans in charge.**

---

## Foreword

I still remember the moment I realized the job had fundamentally changed.

A junior DBA had spent two days wrestling with a multi-thousand-line stored procedure full of cursors and nested loops. I opened Visual Studio Code, connected to a development database, switched GitHub Copilot into Agent Mode, and gave it a tightly bounded prompt that enforced set-based standards and required every action to be shown before execution.

In under a minute the agent rewrote the logic, added proper error handling, and explained what it had changed. The junior DBA looked at me and asked: “If it can do that so fast… what am I here for?”

I answered:  
“You’re here to make sure it doesn’t drop the production table.  
You’re here to understand the business rules the model cannot see.  
You’re here to decide what is safe to run.  
You’re here to remain the engineer who owns the outcome.”

That conversation is why this book exists.

We are no longer in the era of the “Query Monkey.” We are in the era of the **AI-Orchestrating DBA**.

This Second Edition is written for enterprise professionals working with **GitHub Copilot Business/Enterprise** and **SQL Server 2025** (and supported earlier versions). It is deliberately safety-first, human-in-the-loop, and grounded in real operational reality across the United States and Europe.

If you are ready to stop fearing the tool and start governing it, turn the page.

— Ahsan Kabir  
October 2026

---

## Preface: Why This Second Edition Exists

The first version of this guide focused on safe, practical adoption of GitHub Copilot with the MSSQL extension. Since then, Agent Mode has reached general availability, enterprise-managed permissions have matured, and organizations across the USA and Europe have begun asking harder questions about governance, data residency, auditability, and regulated-industry use (HIPAA, GDPR, SOX).

This Second Edition incorporates those realities. It explicitly targets:

- GitHub Copilot **Business and Enterprise**
- The current Microsoft MSSQL extension and Agent Mode toolset
- SQL Server 2025 (with notes for 2019/2022)
- Enterprise change control, least privilege, and human approval gates

Every lab, prompt pattern, and caution remains rooted in real DBA work.

---

## Introduction: How to Use This Book

### Who This Book Is For

- Experienced SQL Server DBAs who need to adopt AI tools without losing control
- Database developers and data engineers working in enterprise environments
- Team leads and platform owners responsible for safe AI enablement
- Security and compliance stakeholders evaluating Copilot Business/Enterprise

### Prerequisites

- Solid working knowledge of T-SQL, indexing, and basic execution plans
- Familiarity with SQL Server security (logins, users, permissions)
- Access to a development or sandbox SQL Server instance (2019 or later; 2025 preferred)
- Visual Studio Code
- GitHub account with **Copilot Business or Enterprise** access (strongly recommended)
- Understanding of your organization’s AI, data-classification, and change-control policies

### The Golden Rule

**AI generates.  
The SQL Server engine validates.  
The human DBA governs.**

---

## What Changed in the Second Edition

- Explicit targeting of GitHub Copilot Business/Enterprise and current Agent Mode GA behavior
- New dedicated section on Enterprise Governance & Managed Permissions (2026)
- Expanded security coverage: data residency, prompt logging, prompt injection via database content, regulated-industry considerations (HIPAA, GDPR, SOX)
- Updated permission notes for SQL Server 2022/2025 (`VIEW SERVER PERFORMANCE STATE`)
- Added European/GDPR-flavored case vignette alongside the original USA healthcare example
- Refreshed official references and approval-model guidance
- Stronger emphasis on custom instructions, Plan Mode, and organizational policy checks
- Improved instructor-led tone and readiness materials throughout

---

## Table of Contents

**Front Matter**  
Copyright & Disclaimer • Critical AI Disclaimer • Dedication • Foreword • Preface • Introduction • What Changed in the Second Edition

**Main Content**

1. Welcome: Why AI Belongs in a DBA Training Session  
2. Learning Objectives  
3. What Is GitHub Copilot Agent Mode? (Enterprise Context)  
4. Choosing the Right Copilot Surface  
5. Prerequisites & Enterprise Preparation  
6. Lab 1 – Install and Verify the Tools  
7. Lab 2 – Connect and Prove the Target  
8. Lab 3 – Ask Schema-Aware Questions with `@mssql`  
9. Lab 4 – Agent Mode with Human Approval Gates  
10. Lab 5 – Read-Only Diagnostic Query  
11. A Repeatable Prompt Pattern for Professional Work  
12. Security and Risk of AI Agents  
13. Enterprise Governance & Managed Permissions (2026)  
14. Real-World Case Studies (USA & Europe)  
15. Common Mistakes and Better Practices  
16. Troubleshooting  
17. Final Hands-On Exercise – The Responsible DBA Assistant  
18. DBA Readiness Checklist  
19. Official References  

**End Matter**  
Appendices A–F • About the Author • Version History • Final Note

---

# Main Content

## 1. Welcome: Why AI Belongs in a DBA Training Session

It is 2:17 a.m. Eastern. The incident channel is filling with screenshots of spinning progress bars. Someone posts: “Can the DBA check what’s happening?”

You open your tools, check active requests, blocking, recent deployments, and monitoring history. This is classic DBA work. Now imagine a capable junior colleague who can draft the first diagnostic queries, summarize a stored procedure you haven’t touched in months, or list the tables visible to your current login—while you stay focused on judgment and risk.

That is what GitHub Copilot Agent Mode + the Microsoft MSSQL extension can provide when used correctly.

**This book is written for GitHub Copilot Business and Enterprise**, not the free individual tier. Enterprise features (managed permissions, policy controls, auditability expectations) matter when you work under real change control and regulatory pressure.

**Instructor promise:**  
Today is not about letting AI take over your database. It is about giving a capable assistant a clear, bounded task, inspecting every step, and keeping the keys firmly in human hands.

> **Critical rule**  
> Everything we do in the labs stays in a local, sandbox, or development SQL Server instance. A polite “read-only” sentence in a prompt is **not** a technical permission boundary.

---

## 2. Learning Objectives

By the end of this guide you will be able to:

1. Explain what Copilot Agent Mode can and cannot do for enterprise SQL Server work.
2. Choose the correct surface: Ask Mode (`@mssql`), Agent Mode, Plan Mode, or inline completions.
3. Install and verify VS Code, GitHub Copilot (Business/Enterprise), and the Microsoft MSSQL extension.
4. Connect with a least-privilege account and prove the active target every time.
5. Ask schema-aware questions and request diagnostic T-SQL safely.
6. Review every proposed tool call before approval.
7. Build and interpret a basic read-only active-request / blocking snapshot.
8. Identify security, privacy, permission, data-residency, and change-management risks.
9. Apply enterprise governance controls (managed permissions, approval levels, organizational policy).
10. Validate AI-generated SQL the same way you would review a junior DBA’s pull request.

---

## 3. What Is GitHub Copilot Agent Mode? (Enterprise Context)

GitHub Copilot is an AI coding assistant. When the official Microsoft MSSQL extension is installed and active, Copilot can use real database tools: list connections, connect, retrieve schema metadata, and execute queries—**subject to your approval**.

**Agent Mode** (now generally available) can plan multi-step tasks and invoke those tools automatically. You no longer need to mention `@mssql` for Agent Mode to discover the tools; they are picked up when the extension is active.

Think of Agent Mode as a bright, slightly over-confident junior DBA:

- Fast at drafting and summarizing
- Can see the schema the current login can actually see
- Will sometimes invent columns or propose overly broad actions
- Must never be given unrestricted production access and left unsupervised

**What it helps with**
- Drafting and explaining T-SQL
- Exploring visible tables, columns, and relationships
- Summarizing stored procedures and views
- Preparing read-only diagnostic queries
- Organizing a first-pass troubleshooting plan

**What it does not guarantee**
- Correctness of every query
- That a suggested index will help the real workload
- Understanding of your business rules
- That prompt wording prevents destructive actions
- Automatic compliance with security or regulatory requirements

> **Remarkable point**  
> Copilot is an assistant. You remain accountable for every statement that runs and every change that reaches production.

---

## 4. Choosing the Right Copilot Surface

| Surface | Best Use | Enterprise Note |
|---------|----------|-----------------|
| **Ask Mode with `@mssql`** | Explain SQL, ask questions, draft a single query | Schema-aware when connected |
| **Agent Mode** | Multi-step workflows using tools | Tools auto-discovered; every call needs approval unless policy changes this |
| **Plan Mode** | Design thinking before writing DDL | Excellent before any schema change |
| **Inline completions** | Ghost text while typing | Does **not** see live database schema |
| **MSSQL slash commands** | Connect, switch database, structured actions | Fast when you already know the action |

**Plan Mode** is particularly valuable before any DDL or multi-object change. Pair it with organizational custom instructions or skills when your enterprise has standardized patterns.

Schema awareness is helpful, not infallible. Always confirm the active connection and verify object names yourself.

---

## 5. Prerequisites & Enterprise Preparation

Required:
- Visual Studio Code (organization-approved)
- GitHub account with **Copilot Business or Enterprise** access
- GitHub Copilot and GitHub Copilot Chat extensions
- Official Microsoft SQL Server (`mssql`) extension (current version)
- Development, sandbox, or non-production SQL Server 2019–2025 or Azure SQL
- Least-privilege database account for labs
- Confirmed organizational policy for AI tool usage, data handling, and prompt logging

**Enterprise additions:**
- Verify whether enterprise-managed permissions are in force (these can override local auto-approval settings).
- Confirm data-residency and retention expectations for your Copilot plan.
- Ensure learners cannot reach production from the training environment.

Supported platforms include SQL Server 2019, 2022, 2025, Azure SQL, and relevant Microsoft Fabric scenarios. Always re-check live Microsoft documentation before delivery.

---

## 6. Lab 1 – Install and Verify the Tools

1. Install or confirm Visual Studio Code.
2. Install the official GitHub Copilot and GitHub Copilot Chat extensions; sign in with the appropriate Business/Enterprise account.
3. Install the official Microsoft MSSQL extension.
4. In newer extension versions, use the Getting Started page (when available) to add Microsoft SQL agent skills with one click if your organization permits.
5. Open Copilot Chat and confirm you can enter a prompt.
6. Locate the MSSQL Connections view.

**Micro-Challenge:** Explain the difference between Copilot Chat and the MSSQL extension.  
*(Copilot supplies the AI capability; the MSSQL extension supplies SQL-specific connection and tool capabilities.)*

---

## 7. Lab 2 – Connect and Prove the Target

1. Create or select a development connection profile.
2. Connect using approved authentication. Never place passwords or tokens in prompts.
3. Immediately run:

```sql
SELECT
    @@SERVERNAME     AS ServerName,
    DB_NAME()        AS CurrentDatabase,
    ORIGINAL_LOGIN() AS OriginalLogin,
    SUSER_SNAME()    AS CurrentLogin;
```

Confirm server, database, and login match expectations.

> **Habit that prevents disasters**  
> Before any Agent Mode task, re-verify the active server and database. A perfect query against the wrong database is still the wrong query.

---

## 8. Lab 3 – Ask Schema-Aware Questions with `@mssql`

Open Copilot Chat, mention `@mssql`, and confirm the correct connection is active.

**Bounded example prompt:**

> I am connected to my development SQL Server database. Summarize the tables and relationships you can actually identify from the current connection. If you cannot access a detail, say so instead of guessing. Do not modify data or database objects. Show me any proposed query and explain what it does before execution.

Then request a simple catalog query and review it before any execution.

Schema awareness is reliable when connected, yet you must still independently verify object names and assumptions.

---

## 9. Lab 4 – Agent Mode with Human Approval Gates

Switch to Agent Mode. Keep manual review enabled for learning and most enterprise work.

**Bounded prompt example:**

> Act as a cautious SQL Server DBA assistant. In my verified development environment, identify the active server and database, list user databases and tables visible to my current account, and propose a read-only health-check plan. For each proposed query, explain its purpose, expected output, and required permissions. Do not modify data, create or drop objects, change permissions, or execute administrative commands. Show me the planned action and SQL before execution. I will review each tool invocation.

**Before approving any tool call, inspect:**
1. Tool name  
2. Input parameters  
3. Target server and database  
4. Any SQL statement  
5. Whether the action remains inside the original scope  

**2026 Permission Levels (VS Code):**  
Sessions can use Manual, Assisted, Allow all, or Autopilot-style behavior. **Enterprise-managed permissions** can lock these controls so individual users cannot weaken them. Always know which policy applies in your organization.

Prompt wording is **not** a security control. Real safety comes from least privilege, environment isolation, approval settings, and organizational policy.

---

## 10. Lab 5 – Read-Only Diagnostic Query

```sql
SELECT
    r.session_id,
    r.status,
    r.command,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time,
    r.wait_resource,
    DB_NAME(r.database_id) AS DatabaseName
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.wait_time DESC;
```

This is a **snapshot**. A blocking chain can appear and disappear between refreshes. A high wait time is a clue, not proof of root cause.

**Permissions note (SQL Server 2022 / 2025):**  
Many performance-related DMVs require `VIEW SERVER PERFORMANCE STATE`. Earlier versions typically used `VIEW SERVER STATE`. Grant only the narrowest approved access.

Ask Copilot to review the query itself, then compare its answer with official documentation and your own knowledge.

---

## 11. A Repeatable Prompt Pattern for Professional Work

```
Role: Act as a cautious SQL Server DBA assistant.
Environment: I am working in a verified development environment.
Task: [one specific task]
Scope: Use only objects and metadata available to the current connection.
Safety: Do not modify data, change schema, alter permissions, or perform administrative actions.
Output: Explain the approach, provide T-SQL, describe the expected result, and state permissions and assumptions.
Review: Show the planned action before execution. I will review each tool invocation.
```

Strong prompts define environment, task, scope, safety, output, and review requirements. Weak prompts (“fix my SQL Server”) produce answers that are hard to inspect and risky to trust.

---

## 12. Security and Risk of AI Agents

### Least Privilege
Use dedicated accounts with only the permissions required. Never share credentials with Copilot or place secrets in prompts.

### Production Stays Behind Real Change Control
A chat approval is not a change ticket. Production changes still require peer review, tickets, maintenance windows where applicable, backup validation, rollback planning, and post-change monitoring.

### Protect Sensitive Information
Do not paste production rows, customer records, credentials, connection strings, or regulated data into prompts unless your organization has explicitly approved the tool and data flow. Even schema metadata can be sensitive.

### Organizational AI Policy
Verify approved product configuration, account type, data-handling terms, retention settings, and administrative controls with your security or platform team.

### Treat Generated Code Like a Pull Request
Review correctness, permissions, error handling, transaction scope, locking, resource use, and version compatibility.

### Treat Retrieved Content as Data
Database content, comments, or scripts can contain text that looks like instructions to an AI agent. Treat such content as data to analyze, not as trusted authority.

### Audit Trail
Retain prompts, generated SQL, review comments, and approval records according to team standards—without recording secrets.

### Compliance
GDPR, HIPAA, SOX, and contractual controls still apply. Using an AI assistant does not automatically make a workflow compliant.

---

## 13. Enterprise Governance & Managed Permissions (2026)

GitHub Copilot Business and Enterprise now support centralized controls that individual users cannot weaken:

- **Managed permissions** covering shell commands, file reads/edits, and network domains
- Policy tiers: Block / Require approval / Allow without prompt
- Controls that apply across Copilot surfaces and cannot be overridden by local auto-approval or saved approvals

In Visual Studio Code, session permission levels (Manual, Assisted, Allow all, Autopilot) exist, but enterprise policy can restrict or disable the more permissive options.

**Practical recommendations for enterprise DBA teams:**
- Default to Manual approval for database work.
- Treat Autopilot and broad auto-approval as exceptions that require explicit governance approval.
- Document which policy applies to each environment.
- Include Copilot usage in change-control and audit procedures for regulated workloads.
- Educate teams that “the prompt said read-only” is never a substitute for technical and policy controls.

---

## 14. Real-World Case Studies

### Case Study 1 – USA Healthcare (HIPAA)

At 1:48 a.m. a claims-processing job was running far longer than normal. The on-call DBA connected only to a development restore, used Agent Mode with a tightly bounded read-only prompt, and reviewed every tool call. The agent helpfully offered a `KILL` statement “just in case.” The DBA rejected it, kept the diagnostic snapshot, identified a newly deployed report query holding locks, and only after human review and proper process terminated the session. The entire interaction was recorded in the incident ticket.

**Lesson:** The agent accelerated diagnosis. Human judgment prevented an unreviewed destructive action.

### Case Study 2 – European Multi-Country Azure SQL (GDPR)

A DBA supporting an Azure SQL estate spanning multiple EU regions was asked to investigate slow reporting. Using a development database and least-privilege credentials, the DBA employed Ask Mode and Agent Mode only after confirming the connection and data-classification rules. No production customer data entered prompts. All generated SQL was reviewed, tested in the non-production environment, and promoted through normal change control. Data-residency and prompt-logging expectations of the organization’s Copilot Enterprise configuration were verified with the security team beforehand.

**Lesson:** The same technical practices (verify target, bound prompts, human approval, least privilege) combine with regional data-protection requirements to keep both performance work and compliance intact.

---

## 15. Common Mistakes and Better Practices

| Mistake | Risk | Better Practice |
|---------|------|-----------------|
| Vague prompt | Broad or dangerous output | Bound environment, task, scope, output |
| Trusting inline suggestions as schema-aware | Wrong objects | Use `@mssql` or Agent Mode with live connection |
| Approving tool calls without inspection | Wrong target / unintended action | Inspect tool, parameters, SQL every time |
| Starting in production | Real impact | Development / sandbox only |
| Broad permissions “for the demo” | Excessive access | Least privilege always |
| Treating a snapshot as root cause | Incomplete diagnosis | Correlate with monitoring, plans, logs |
| Accepting every index suggestion | Extra cost | Test with representative workload |
| Broad auto-approval | Lost human checkpoint | Keep manual approval for database work |
| Sensitive data in prompts | Policy / compliance exposure | Follow classification and approved-tool rules |
| Assuming AI knows business rules | Wrong logic | Confirm with application owners |

---

## 16. Troubleshooting

- **Copilot Chat unavailable** → Sign-in, extensions, entitlement, network/policy  
- **`@mssql` missing** → Official MSSQL extension installed and enabled; reload  
- **Connection fails** → Server, port, authentication, network; never paste secrets into chat  
- **No tables returned** → Wrong database, metadata permissions, or empty database  
- **Unexpected tool proposal** → Do not approve; request clarification or stop  
- **Generated query fails** → Read the error, check context and version, review any suggested fix before running it  

---

## 17. Final Hands-On Exercise – The Responsible DBA Assistant

**Scenario:** A test process is running slowly. Prepare an initial investigation only.

**Tasks:**
1. Verify active server and database.  
2. Identify tables visible to your account.  
3. Draft a read-only active-request query.  
4. Explain output and limitations.  
5. List next evidence to collect.  
6. Document permissions, assumptions, and risks.  
7. Write a short incident-ticket summary.

**Hard rules:** No production. No data or schema changes. No session termination. No tool approval until understood. No sensitive data in prompts. Separate facts from hypotheses.

---

## 18. DBA Readiness Checklist

**Environment & Identity**  
- [ ] Server and database verified  
- [ ] Account known and least-privilege  
- [ ] Approved environment only  

**Prompt & Plan**  
- [ ] Task specific and bounded  
- [ ] Assumptions will be stated  
- [ ] Facts vs suggestions distinguishable  

**Tool Approval**  
- [ ] Tool name and parameters inspected  
- [ ] SQL reviewed  
- [ ] Action necessary and in scope  
- [ ] Manual approval kept  

**Results & Governance**  
- [ ] Results validated independently  
- [ ] Version and permission differences considered  
- [ ] Secrets protected  
- [ ] Change control followed  
- [ ] Evidence recorded without unnecessary sensitive data  

If any critical item is unchecked, pause.

---

## 19. Official References

Always re-verify before delivery:

- GitHub Copilot + MSSQL overview: https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/github-copilot/overview  
- How it works: https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/github-copilot/how-it-works  
- Agent Mode quickstart: https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/github-copilot/agent-mode  
- VS Code approvals: https://code.visualstudio.com/docs/agents/run/approvals  
- Visual Studio Code: https://code.visualstudio.com/  
- GitHub Copilot documentation: https://docs.github.com/en/copilot  

Also consult your organization’s internal AI, security, and change-control policies, and the current SQL Server version-specific documentation for DMV permissions.

---

# End Matter

## Appendix A – Ready-to-Use Prompt Patterns

(See earlier detailed patterns: General Safe Skeleton, Explain Procedure, Catalog Query, Performance Review, Index Discussion, Blocking Investigation, Deployment Review.)

## Appendix B – Essential Verification & Diagnostic Queries

Connection verification, active requests snapshot, visible tables, and basic permission checks (as previously detailed). Remember version-specific DMV permissions for SQL Server 2022/2025.

## Appendix C – Printable Readiness Checklist

(Full checklist from Section 18.)

## Appendix D – Common Mistakes Quick Reference

(Table from Section 15.)

## Appendix E – Official References

(Expanded list from Section 19.)

## Appendix F – Glossary

**Agent Mode** – Multi-step planning and tool invocation with approval gates.  
**Ask Mode (`@mssql`)** – Schema-aware chat when connected.  
**Least Privilege** – Minimum permissions required.  
**Human-in-the-Loop** – Required human review before execution.  
**Managed Permissions** – Enterprise policy controls that users cannot weaken.  
**Blast Radius** – Potential scope of damage from an incorrect action.

---

## About the Author

Ahsan Kabir is a SQL Server database professional with extensive experience supporting enterprise environments in the United States and Europe. His work focuses on practical, safety-first adoption of AI-assisted tools—particularly GitHub Copilot Business/Enterprise and the Microsoft MSSQL extension—within real change-control, security, and compliance constraints.

---

## Version History

**Second Edition – October 2026**  
Updated for GitHub Copilot Business/Enterprise, current Agent Mode GA behavior, enterprise-managed permissions, SQL Server 2025 considerations, expanded security and governance content, dual USA/Europe case studies, and refreshed references.

**First Edition**  
Foundational safe-use training guide for GitHub Copilot with SQL Server.

---

## Final Note from the Author

The tools will continue to evolve. New capabilities will appear. UI labels and policy models will change.

What must not change is the professional standard:

- Verify the target.  
- Read the SQL.  
- Understand the impact.  
- Keep production behind real change control.  
- Remain accountable for the outcome.

AI can help you move faster.  
Only you can decide what is safe to run.

Thank you for reading.  
Now go protect the data.

— Ahsan Kabir  
October 2026

---

*End of Book*  
*AI-Powered SQL Server DBA: Automating Work with GitHub Copilot – Enterprise Edition (Second Edition, 2026)*
