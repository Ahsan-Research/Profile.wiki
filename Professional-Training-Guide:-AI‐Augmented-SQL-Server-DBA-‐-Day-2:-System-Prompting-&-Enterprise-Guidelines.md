# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 2: System Prompting & Enterprise Guidelines

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA with expertise in Microsoft AI integrations, GitHub Copilot, and modern database tooling.
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Day 1 (Setting Up the AI Workbench), strong T-SQL foundation.
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

---

## 📋 Module & Learning Objectives

**Module Objective:** Transition from using AI as a basic code completion tool to an enterprise-aware development partner. You will learn to build custom guardrails that force Large Language Models (LLMs) to strictly adhere to corporate database standards and architectural guidelines.

By the end of this module, you will be able to:

1. Articulate the risks of "unguided" AI generation in enterprise database environments.
2. Design and structure an effective "System Prompt" file for database development.
3. Enforce strict T-SQL coding standards (e.g., schema prefixes, specific casing, mandatory settings like `NOCOUNT ON`) using Copilot Chat context.
4. Utilize a central ruleset file (`DBA_Rules.md`) to guide complex, multi-table schema generation.
5. Identify and correct AI hallucinations where the model attempts to deviate from established enterprise rules.

---

## 📖 Section 1: Theory – The Need for Guardrails

### 1.1 The "Generic Code" Problem

By default, Large Language Models are trained on a vast corpus of public repositories, forums, and tutorials. Because the quality and style of public SQL code vary wildly, an unguided LLM defaults to the "average" style. 

If you ask Copilot to "create a customer table," it might generate:
* Primary keys named `id` instead of `CustomerId`
* Tables missing schema prefixes (creating them in the default user schema instead of `dbo.`)
* Undesirable data types (e.g., `VARCHAR` instead of `NVARCHAR`, or `DATETIME` instead of `DATETIME2`)
* No standardized error handling or performance SET options (`SET NOCOUNT ON`).

In an enterprise environment, this generic code introduces technical debt, violates CI/CD linting rules, and creates deployment bottlenecks.

### 1.2 System Prompting for DBAs

**System Prompting** is the act of pre-conditioning the AI with a strict set of rules, personas, and constraints *before* issuing your actual request. 

Instead of typing: *"Create a script for processing orders."*

You use System Prompting: *"You are an Enterprise SQL Server 2022 DBA. Adhere strictly to the guidelines in `#file:DBA_Rules.md`. Now, create a script for processing orders."*

### 1.3 The Anatomy of an Enterprise Rule

A good AI rule must be explicit and deterministic. AI struggles with vague adjectives like "make it secure" or "write clean code." 

**Bad Rule:** *"Use good naming conventions."*
**Good Rule:** *"All column names must use camelCase. Primary keys must be named {TableName}Id."*

---

## 🎯 Section 2: Copilot Focus – Reusable Prompt Templates

### 2.1 Centralizing Guidelines via Workspace Files

While Copilot Chat (in VS Code / Azure Data Studio) allows you to set custom instructions in the global settings, DBAs often work across multiple client environments or projects, each with different standards. 

The most scalable method is to keep a `DBA_Rules.md` (or `.github/copilot-instructions.md`) file directly in the workspace repository.

### 2.2 Feeding Rules to Copilot Chat

When you engage with Copilot Chat to build new objects, you must explicitly bind the rules file to the conversation context.

1. **The Context Anchor:** Use `#file:DBA_Rules.md` at the very beginning of your prompt.
2. **The Directive:** Use strong imperative verbs ("Enforce", "Strictly follow", "Do not deviate").
3. **The Task:** Define what you actually want built.

### 2.3 Managing AI Defiance

Occasionally, the LLM will "forget" a rule, especially if the conversation context gets too long. If the AI generates an implicit JOIN when you requested explicit JOINs, do not rewrite the code manually. Instead, correct the AI:
*"You violated rule #3 in `#file:DBA_Rules.md`. Rewrite using explicit INNER JOIN syntax."*
This reinforces the model's attention on the rules document.

---

## 🔬 Section 3: LAB 2 – Enforcing Enterprise Standards

### Lab Overview

| Item | Detail | 
 | ----- | ----- | 
| **Goal** | Create a reusable enterprise rules template and force the AI to generate a complex, compliant order-processing schema. | 
| **Time** | 90 minutes | 
| **Deliverable** | A `DBA_Rules.md` file and a perfectly formatted, multi-table T-SQL schema script. | 

---

### Step 1: Create the Guardrail Document

1. Open your `SQL-DBA-Workspace` in Azure Data Studio (or VS Code).
2. At the root of the workspace, create a new file named `DBA_Rules.md`.
3. Paste the following enterprise standards into the file and save it:

```markdown
# Enterprise SQL Server Coding Standards

You are a Senior SQL Server Database Administrator. Whenever you generate or refactor T-SQL code, you MUST strictly adhere to the following rules:

## 1. Schema & Object Naming
- ALWAYS include explicit schema prefixes (e.g., `dbo.TableName`, `sales.OrderHeader`). Never assume the default schema.
- Table names must be PascalCase and singular (e.g., `dbo.Customer`, not `dbo.customers`).
- Column names must strictly use camelCase (e.g., `firstName`, `orderDate`).

## 2. Syntax & Structure
- ALWAYS use explicit `JOIN` syntax (`INNER JOIN`, `LEFT OUTER JOIN`). Never use comma-separated tables in the `FROM` clause.
- Keywords (SELECT, FROM, WHERE, JOIN) must be UPPERCASE.
- Every script must begin with:
  `SET ANSI_NULLS ON;`
  `SET QUOTED_IDENTIFIER ON;`
- Every Stored Procedure must include `SET NOCOUNT ON;` immediately after the `BEGIN` statement.

## 3. Data Types & Constraints
- Use modern data types: Prefer `DATETIME2` over `DATETIME`. Prefer `VARCHAR/NVARCHAR` over `CHAR/NCHAR` (unless the length is truly fixed).
- Every table MUST have a Primary Key constraint.
- Primary Key columns must be named identically to the Table Name, appended with 'Id' in PascalCase (e.g., Table `dbo.Order`, PK Column `OrderId`).

## 4. Error Handling
- Use structured `BEGIN TRY...END TRY / BEGIN CATCH...END CATCH` blocks for all DML operations.
```

---

### Step 2: The Control Test (Unguided)

First, let's see what happens without our guardrails.

1. Open **Copilot Chat**.
2. Type the following generic prompt:
   `Create a SQL script for an order processing engine. I need tables for Customers, Orders, and Order Items.`
3. **Observe the output:** You will likely see plural table names (`Customers`), missing schemas, basic `DATETIME` types, or `id` used as a primary key. Do not save this code.

---

### Step 3: The Guided Generation

Now, we force Copilot to respect our engineering standards.

1. Create a new empty file named `Create_OrderEngine.sql`.
2. Open **Copilot Chat**.
3. Type the following prompt, ensuring you use the `#file` variable to reference your rules:

```text
Please read the guidelines in #file:DBA_Rules.md. 

Acting as a Senior DBA and strictly adhering to those rules, generate a comprehensive multi-table schema for an order-processing engine. 

Include the following entities:
1. Customer
2. Order
3. OrderLineItem

Ensure all foreign key relationships are properly established. Output only the T-SQL script.
```

4. **Analyze the Response:** 
   * Did it use `dbo.Customer`? 
   * Are the columns in camelCase (e.g., `orderDate`, `customerEmail`)?
   * Are the Primary Keys named correctly (e.g., `CustomerId`, `OrderId`)?
   * Did it include the `SET` options at the top?

5. Click the **"Insert at Cursor"** button in the chat panel to place the generated code into `Create_OrderEngine.sql`.

---

### Step 4: Iterative Refinement and Enforcement

Let's test the AI's ability to maintain context and apply rules to modifications.

1. In the same Copilot Chat thread, type:
   `Write a stored procedure to insert a new Order and its associated OrderLineItems. Pass the items in as a JSON string. Make sure to follow the error handling and syntax rules in #file:DBA_Rules.md.`

2. Verify that the generated Stored Procedure:
   * Has `SET NOCOUNT ON;` after `BEGIN`.
   * Utilizes a `TRY...CATCH` block.
   * Has upper-cased keywords.

3. If the AI missed a rule (for instance, it forgot `SET NOCOUNT ON`), challenge it:
   `You missed rule #2 from the rules file regarding stored procedures. Please correct it.`

---

## ⚠️ Section 4: Common Pitfalls and Troubleshooting

| Issue | Cause | Resolution | 
 | ----- | ----- | ----- | 
| Copilot ignores the rules entirely | Context wasn't attached | Ensure you explicitly typed `#file:DBA_Rules.md` in the chat window and clicked the file when the dropdown appeared. | 
| Copilot struggles with casing rules | Conflicting instructions | Ensure your rules don't contradict each other (e.g., asking for PascalCase tables but camelCase columns can occasionally confuse older models). Use explicit examples in your rules file as we did in Lab 2. | 
| The rules apply to Chat but not Inline Suggestions | Inline scope limitations | Inline completions (ghost text) have a smaller context window. While they look at open tabs, strict adherence to a 2-page rule document is best handled via Copilot Chat. | 

---

## ✅ Section 5: Day 2 Checklist

- [ ] Created the `DBA_Rules.md` file in the workspace root.
- [ ] Defined explicit rules for schema prefixes, naming conventions, and data types.
- [ ] Executed an unguided prompt to understand default AI behavior.
- [ ] Executed a guided prompt using `#file:DBA_Rules.md`.
- [ ] Validated that the resulting T-SQL strictly matched the requested camelCase, PascalCase, and schema requirements.
- [ ] Successfully instructed Copilot to generate a stored procedure incorporating the error-handling guardrails.

---

## 🔮 What's Next: Day 3 Preview

In **Day 3: The Query Whisperer – Real-Time Execution Plan Analysis & Tuning**, we will shift from code generation to performance optimization. You will learn how to:
* Capture a live execution plan XML from a deliberately slow query.
* Feed the XML to Copilot Chat for instant bottleneck identification (Key Lookups, Spools, Missing Indexes).
* Use AI to safely refactor legacy queries to eliminate non-SARGable predicates.

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*