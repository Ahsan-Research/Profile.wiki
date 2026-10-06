# Professional Training Guide: AI-Augmented SQL Server DBA

## Day 3: Schema RAG (Retrieval-Augmented Generation) & Context Injection

**Author:** Ahsan Kabir, Principal Consultant IT, Country Formation Inc.
**Instructor Profile:** Senior SQL Server DBA with expertise in Microsoft AI integrations, GitHub Copilot, and modern database tooling.
**Audience:** Experienced SQL Server DBAs (US & Europe)
**Prerequisites:** Completion of Day 1 and Day 2, strong T-SQL foundation, familiarity with schema generation.
**Estimated Completion Time:** 4 Hours (Theory: 90 mins | Focus & Workflow: 60 mins | Lab: 90 mins)

## 📋 Module & Learning Objectives

**Module Objective:** Master the technique of Retrieval-Augmented Generation (RAG) in a database context. You will learn how to securely inject your proprietary database schema into the LLM's context window without exposing sensitive Personally Identifiable Information (PII) or protected corporate data.

By the end of this module, you will be able to:

1. Understand why LLMs fail at proprietary query generation without explicit schema metadata.
2. Differentiate between safe schema metadata (DDL) and unsafe payload data (DML/PII).
3. Generate and sanitize schema-only definitions for AI context injection.
4. Utilize context files (`schema_context.sql`) to dramatically improve the accuracy and performance of AI-generated queries.
5. Leverage Copilot Chat to write complex aggregations against your specific business architecture.

## 📖 Section 1: Theory – The "Blind AI" Problem and RAG

### 1.1 The "Blind AI" Problem

Large Language Models are pre-trained on vast amounts of data, meaning they know *how* to write T-SQL perfectly. However, they are completely blind to *your specific database*. They do not know if your customer identifier is named `CustID`, `CustomerID`, or `customer_guid`. 

If you ask an AI to "write a query to find our best customers," it will hallucinate column names and table structures, resulting in code that fails to execute.

### 1.2 What is RAG for DBAs?

**Retrieval-Augmented Generation (RAG)** is an AI framework where we retrieve relevant, factual information (in our case, the database schema) and provide it to the LLM alongside our prompt. 

Instead of expecting the AI to guess the schema, we inject the DDL (Data Definition Language) as context.

### 1.3 Security First: Metadata vs. PII

When practicing RAG, security is the absolute highest priority. 

* **Safe for AI (Metadata):** Table definitions (`CREATE TABLE`), column names, data types, primary/foreign keys, and indexes.
* **UNSAFE for AI (Payload):** Real customer names, SSNs, financial records, email addresses, or actual row data (`INSERT INTO... VALUES...`).

**Golden Rule:** We only ever feed *schema definitions* (DDL) to the AI, never the actual data. This ensures compliance with GDPR (Europe) and SOC2/HIPAA (US).

## 🎯 Section 2: Copilot Focus – Context Injection

### 2.1 Preparing the Context File

To perform context injection efficiently, we must consider the AI's **token limit** (its context window). 

Generating a schema script for an entire ERP database with 5,000 tables will overwhelm the token limit. Instead, DBAs must practice **Micro-RAG**: extracting only the DDL for the tables relevant to the immediate task. Furthermore, stripping out unnecessary noise (like extended properties or explicit permissions) saves tokens and focuses the AI's attention on relationships and data types.

### 2.2 Feeding the Context to Copilot Chat

We use the `#file` variable in Copilot Chat to inject our prepared schema. 

* **The Setup:** Save the extracted DDL into a file named `schema_context.sql`.
* **The Injection:** Ask Copilot Chat to reference that file when generating your query. Because the LLM can now "see" the exact table structures, keys, and relationships, it will generate a query that executes flawlessly on the first try.

## 🔬 Section 3: LAB 3 – Executing a Schema RAG Workflow

### Lab Overview

| Item | Detail | 
 | ----- | ----- | 
| **Goal** | Extract schema definitions for related tables, sanitize the output, and use it as injected context to generate a highly accurate, complex T-SQL query. | 
| **Time** | 90 minutes | 
| **Deliverable** | A reusable `schema_context.sql` file and an AI-generated, schema-accurate analytical query. | 

### Step 1: Generate the Schema-Only DDL

You can use the AdventureWorks sample database or a test database of your choosing.

1. Open **Azure Data Studio** or **SSMS**.
2. Locate three related tables representing a standard sales flow (e.g., `Sales.Customer`, `Sales.SalesOrderHeader`, and `Sales.SalesOrderDetail` in AdventureWorks).
3. Script out these tables as `CREATE TO` statements. 
   * *In SSMS: Right-click database -> Tasks -> Generate Scripts -> Select specific database objects -> Ensure "Types of data to script" is set to "Schema only".*
4. Ensure the script includes Primary Keys and Foreign Keys, as this helps the AI understand how to `JOIN` them.

### Step 2: Cleanse and Save the Context File

1. In your `SQL-DBA-Workspace` in Azure Data Studio/VS Code, create a new file named `schema_context.sql`.
2. Paste the generated `CREATE TABLE` scripts into this file.
3. **Optimize for Tokens:** Manually delete (or use Find/Replace) any unnecessary bloat to save tokens. Remove `EXEC sys.sp_addextendedproperty` statements, storage alignments (`ON [PRIMARY]`), and identity seed details if they aren't relevant to writing a query.
4. Save the file. Your file should cleanly show the table structures, columns, types, and constraints.

### Step 3: Context Injection via Copilot Chat

Now we will ask the AI to perform a complex aggregation, forcing it to use our exact schema.

1. Create a new, blank file named `CustomerSpendAnalysis.sql`.
2. Open **Copilot Chat**.
3. Type the following prompt exactly, ensuring you use the `#file` tag to attach the context:

```
Referencing #file:schema_context.sql, write a high-performance query joining the Orders and Customers tables (use the exact table names from the schema). 

Calculate the total spend per customer for the year 2026. 
Include the customer's ID, Name, and format the total spend to two decimal places. Order the results by the highest spend first.
```

### Step 4: Validate the AI's Output

1. Review the generated code in the chat window. 
2. Ask yourself:
   * Did the AI use the exact schema and table names from your `schema_context.sql` file?
   * Did it correctly infer the `JOIN` predicates based on the Foreign Keys in your DDL?
   * Did it successfully apply the `WHERE` clause for the year 2026?
3. Click **"Insert at Cursor"** to place the code into `CustomerSpendAnalysis.sql`.
4. Run the query against your database to verify execution.

## ⚠️ Section 4: Common Pitfalls and Troubleshooting

| Issue | Cause | Resolution | 
 | ----- | ----- | ----- | 
| Copilot hallucinated a column name | Ignored context or ambiguous prompt | Ensure `#file:schema_context.sql` was properly linked in the prompt. Make sure the requested columns (e.g., "Customer Name") actually exist in the provided DDL (e.g., `FirstName`, `LastName`). | 
| Copilot Chat says "File too large" | Token limit exceeded | You exported too many tables or too much noise (extended properties). Trim the DDL to only the 3-5 tables strictly necessary for the query. | 
| Accidental Data Leakage | Exported DML instead of DDL | ALWAYS verify your script only contains `CREATE TABLE` statements. Never include `INSERT` statements in your context file. | 

## ✅ Section 5: Day 3 Checklist

* \[ \] Successfully extracted schema-only (DDL) scripts for 3 related tables.
* \[ \] Cleansed the DDL of unnecessary metadata to optimize token usage.
* \[ \] Saved the clean DDL as `schema_context.sql` in the workspace.
* \[ \] Successfully prompted Copilot Chat using `#file:schema_context.sql`.
* \[ \] Validated that the AI utilized the exact table and column names from the injected context.
* \[ \] Understood the critical security distinction between sharing schema (safe) and sharing data (unsafe).

## 🔮 What's Next: Day 4 Preview

In **Day 4: The Query Whisperer – Real-Time Execution Plan Analysis & Tuning**, we will shift from writing code to optimizing it. You will learn how to:

* Capture a live execution plan XML from a deliberately slow, AI-generated query.
* Feed the XML to Copilot Chat for instant bottleneck identification (Key Lookups, Spools, Missing Indexes).
* Use AI to safely refactor legacy queries to eliminate non-SARGable predicates.

*© 2026 Ahsan Kabir, Country Formation Inc. All rights reserved. This training material is intended for professional development purposes. Always test AI-generated code in non-production environments before deployment.*