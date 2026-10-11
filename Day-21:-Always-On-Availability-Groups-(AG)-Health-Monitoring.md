# Professional Training Guide: AI-Augmented SQL Server DBA

## Phase 3: Day 21: Always On Availability Groups (AG) Health Monitoring

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA & Microsoft AI Integration Specialist
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Days 1–20, fundamental understanding of High Availability (HA) and Disaster Recovery (DR) architectures.
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

---

## 📋 Module & Learning Objectives

**Module Objective:** Master the real-time operational health monitoring of SQL Server Always On Availability Groups by utilizing AI to write sophisticated PowerShell and DMV-driven alerting scripts that track synchronization lag and queue bloat before they turn into RPO breaches.

By the end of this module, you will be able to:
1. **Articulate** the fundamental trade-offs between Synchronous and Asynchronous commit modes regarding transaction latency and Recovery Point Objective (RPO).
2. **Construct** precise DMV diagnostic queries against `sys.dm_hadr_database_replica_states` to isolate lagging secondary replicas.
3. **Enforce** proactive infrastructure monitoring by prompting Copilot to build automated PowerShell scripts that calculate sync lag in seconds.
4. **Diagnose** performance roadblocks in AG architectures, specifically distinguishing between network-bound Log Send Queues and CPU/disk-bound Redo Queues.
5. **Validate** alerting routines against simulated Availability Group telemetry to ensure proper threshold breach detection (e.g., Log Send Queue > $500\text{ MB}$).

---

## 🔑 Prerequisites & Lab Environment

| Requirement | Details |
|---|---|
| **IDE** | Visual Studio Code (v1.85+) with PowerShell extension |
| **Subscriptions** | GitHub Copilot (Business/Enterprise preferred) |
| **SQL Server Engine** | SQL Server 2016+ (Standard or Enterprise Edition with Always On enabled, or local simulation) |
| **PowerShell** | PowerShell 5.1 or 7+, with `dbatools` or SQL Server modules |
| **Network** | TCP Port 1433 and Endpoint Port (e.g., 5022) open between replicas |
| **OS** | Windows Server / Windows 10/11 |

> 🇪🇺 **European Compliance Callout (GDPR):** Monitoring AG health status involves querying system metadata (`sys.dm_hadr...`), which does not expose individual user payloads or PII. However, ensure that any alerting webhook or email distribution list configured in your PowerShell script complies with corporate data minimization rules.
> 
> 🇺🇸 **US Compliance Callout (SOC2 / HIPAA / SOX):** High Availability is a foundational availability control under SOC2 Type II. Auditors require proof that secondary replicas are monitored continuously and that RPO SLAs are actively enforced. The automated alerting script we build today satisfies this critical compliance logging requirement.

---

## 📖 Section 1: Theory – The High Availability Heartbeat

Welcome back, class. Today we enter the world of mission-critical uptime: **Always On Availability Groups (AG)**.

When you manage production environments in North America or Europe, a single instance failure is unacceptable. We deploy Availability Groups to replicate databases across multiple nodes. But an AG is only as good as its synchronization health.

When a transaction commits on the Primary replica, the transaction log record must be sent across the network to the Secondary replica. 
* **Synchronous Commit:** The Primary waits for the Secondary to acknowledge that the log has hardened on disk. Guarantees zero data loss ($RPO = 0$), but if the network lags, transaction latency spikes for your users.
* **Asynchronous Commit:** The Primary fires the log records and commits immediately. High performance, but if the primary dies unexpectedly, you risk data loss ($RPO > 0$).

To monitor this health, we look at the internal engine DMVs—specifically `sys.dm_hadr_database_replica_states`.

```text
┌─────────────────────────────────────────────────────────────┐
│ ALWAYS ON REPLICA DATA FLOW & BOTTLENECKS                   │
│                                                             │
│  [Primary Replica]                                          │
│  Transactions written to Log Buffer ──┐                     │
│         │                             │                     │
│         ▼                             ▼                     │
│  [Log Send Queue] ──(Network)──▶ [Secondary Replica]        │
│         (If network is slow,     Log received in FIFO queue │
│          queue size grows MBs)        │                     │
│                                       ▼                     │
│                                  [Redo Queue]               │
│                                  (If secondary disk/CPU     │
│                                   is slow, redo lags)       │
└─────────────────────────────────────────────────────────────┘
```

### Key Metrics to Watch
1. **Log Send Queue Size (`log_send_queue_size`):** Measured in Kilobytes. Represents how much log data has accumulated on the primary waiting to be sent to the secondary. If this climbs over $500\text{ MB}$, your network link is saturated or the secondary is unresponsive.
2. **Redo Queue Size (`redo_queue_size`):** Measured in Kilobytes. Represents log data received by the secondary that hasn't yet been hardened/replayed into the database files. If this climbs, your secondary node's hardware (disk/CPU) is choking.

> 🎙 **Instructor Field Note:** I once received an emergency alert at 1:00 AM because an asynchronous disaster recovery replica in Frankfurt fell 400 GB behind the primary in Dublin. Why? Someone ran a massive index rebuild on the primary during business hours. The network couldn't push the log fast enough. Because it was async, the primary didn't care—until the local drive on the primary ran out of space because it couldn't truncate the transaction log (since the AG log send queue was holding the VLF pins open)! Monitoring the log send queue is the only way to catch this before storage exhaustion strikes.

---

## 🎯 Section 2: Copilot Focus – Fleet-Wide AG Monitoring via PowerShell

Writing multi-replica health checks in raw T-SQL requires querying instance-local DMVs. Writing it in PowerShell allows you to query a central dashboard or poll all AG nodes dynamically.

| Feature | Syntax / Usage | DBA Practical Use Case |
|---|---|---|
| **DMV Query Generation** | `"Query sys.dm_hadr_database_replica_states..."` | Forcing Copilot to write precise JOINs against AG cluster metadata. |
| **Threshold Calculations** | `"Calculate sync lag in seconds"` | Translating raw byte sizes into human-readable business impact metrics. |
| **Alert Triggering** | `"If log send queue exceeds 500MB, trigger..."` | Writing conditional execution blocks that fire webhooks or emails. |

### Enterprise DBA Workspace Organization
```text
HA-Monitoring-Workspace/
├── Scripts/
│   └── Check-AGHealth.ps1         <-- The AI-generated monitoring engine
└── Logs/
    └── AG_Alert_History.log       <-- Output audit trail
```

---

## 🔬 Section 3: LAB 1️⃣7️⃣ (Lab 21) – Hands-on Laboratory

Today, we are going to act as systems engineers. We will use Copilot to write a comprehensive PowerShell script that monitors AG synchronization lag and triggers an automated warning if thresholds are breached.

**Lab Overview Table**
| Item | Detail |
|---|---|
| **Goal** | Build a PowerShell script to monitor AG queues, calculate sync lag, and alert on threshold breaches. |
| **Target Instance** | Local SQL Server (with or without a live AG; we will include simulation blocks). |
| **Duration** | 90 Minutes |
| **Deliverables** | A parameterized `.ps1` monitoring script with threshold alerts. |

### Step 1: The Copilot Prompt
Open VS Code, create a new file named `Check-AGHealth.ps1`, and open Copilot Chat (`Ctrl+Alt+I`). Type this exact prompt:

> *"Act as an Enterprise SQL Server Automation Engineer. Write a PowerShell script that checks the health of SQL Server Always On Availability Groups.*
> *Requirements:*
> *1. Query `sys.dm_hadr_database_replica_states` and related AG DMVs to retrieve database names, replica roles, synchronization state, log send queue size (KB), and redo queue size (KB).*
> *2. Calculate the estimated synchronization lag in seconds.*
> *3. Implement a conditional check: If the `log_send_queue_size` exceeds 500 MB ($512,000\text{ KB}$), write a critical warning to the console and log it to a local text file.*
> *4. Include robust `Try/Catch` error handling in case the instance is not part of an Availability Group."*

### Step 2: Review and Inspect the Code
Examine the script generated by Copilot in your editor window.

> 🔍 **Pause & Inspect Checkpoint:**
> 1. Did Copilot use `Invoke-Sqlcmd` or `dbatools` (`Get-DbaAgReplica`) to fetch the metrics?
> 2. Look at how it handled the $500\text{ MB}$ calculation. Did it correctly convert Megabytes to Kilobytes ($500 \times 1024 = 512,000\text{ KB}$)?
> 3. *The Simulation Test:* If your local sandbox instance doesn't have an active AG configured, the DMV query will return zero rows. Ask Copilot: *"Add a mock fallback dataset for testing purposes if no active AG metadata is found on the local instance."*

### Step 3: Run and Test the Script
Save your script. Open your PowerShell terminal in VS Code and execute it:
```powershell
.\Check-AGHealth.ps1 -SqlInstance "localhost"
```

> ⚡ **Lab Micro-Challenge:** Let's take this alerting capability to the next level. In Copilot Chat, prompt: *"Modify the script so that when the 500 MB threshold is breached, it automatically sends a payload to a Microsoft Teams or Slack webhook URL using `Invoke-RestMethod`."* See how clean modern notification plumbing is written in PowerShell!

---

## ⚠️ Section 4: Common Pitfalls & Troubleshooting

Monitoring high availability structures requires careful handling of cluster states.

| Issue / Error Message | Root Cause | Field-Tested Fix |
|---|---|---|
| **DMV returns zero rows** | The local instance is a standalone server, not part of an active AG. | Ensure you test against a multi-node AG cluster or implement the mock fallback dataset suggested in Step 2. |
| **`Invalid object name 'sys.dm_hadr...'`** | Always On Availability Groups feature is not enabled on this SQL Server edition/instance. | Enable Always On via SQL Server Configuration Manager or use Enterprise/Standard editions. |
| **Queue size reporting negative or wild numbers** | Integer overflow in PowerShell when multiplying large byte values. | Ensure queue sizes from DMVs are cast explicitly as `[long]` (64-bit integers) in PowerShell. |
| **False positive alerts during heavy index rebuilds** | Temporary large log send queues during maintenance windows are normal. | Build a scheduled maintenance window exclusion window into your monitoring script logic. |

---

## ✅ Section 5: Day 21 Verification Checklist

Confirm your high availability monitoring skills are active:

- [ ] I understand the core mechanical differences between Synchronous and Asynchronous commit modes.
- [ ] I can identify the functional difference between `log_send_queue_size` and `redo_queue_size`.
- [ ] I successfully prompted Copilot to generate a PowerShell script targeting AG health DMVs.
- [ ] I verified that the script correctly evaluates the $500\text{ MB}$ log send queue threshold.
- [ ] I tested the script's error handling (`Try/Catch`) against standalone or simulated instance metadata.

---

## 🔮 What's Next: Day 22 Preview

You have mastered fleet-wide PowerShell automation, security auditing, data partitioning, and high-availability health checks. 

Tomorrow is our final session in Phase 3: **Day 22: CI/CD Pipeline Generation & Database Source Control**. We will tie the entire course together by using GitHub Copilot to write automated YAML deployment pipelines for GitHub Actions, turning all our tuning scripts, DDL models, and security policies into a seamless, automated deployment engine.

Rest up, and I will see you tomorrow!

---

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*