# Amazon DynamoDB for GenAI Engineers: Keys, Safe Writes, and Chat Memory

**Amazon DynamoDB** is AWS's fully managed, serverless NoSQL database: you store small records and fetch them back by key in a few milliseconds, with no servers to run (section 1 explains this in plain terms). It's the database GenAI apps most often use for **chat memory, document status, caches, and usage counters**. You don't need to be a database specialist. You **do** need to choose good keys, read and write safely, and know when DynamoDB is the wrong tool.

The examples use an HR assistant in `us-east-1` with two tables: `Employees` and `ChatMessages`. The same tables and data are built step by step in the hands-on notebook [DynamoDB_Day_to_Day_Operations.ipynb](DynamoDB_Operations.ipynb); see [Hands-on notebook walkthrough](#hands-on-notebook-walkthrough) for how each notebook step maps to this guide.

## How much do you need to know?

| Level | What it means | Topics |
|---|---|---|
| 🟢 **Must know well** | You can explain it, configure it, and fix it without help | Tables/items/attributes, partition and sort keys, hot partitions, Put/Update/Delete, GetItem/Query/Scan, sort-key conditions, filters and pagination, designing from questions, GSIs, conditional writes, TTL, chat memory, troubleshooting (sections 1–12) |
| 🟡 **Working knowledge** | You understand it and can make a sensible choice | DynamoDB JSON and data types, relational vs. DynamoDB, related data without joins, capacity modes, consistency, Streams, DynamoDB vs RDS vs S3, cost (sections 13–17) |
| ⚪ **Awareness only** | Know the name and what it does in one line | LSI, single-table design, global tables, DAX, PartiQL, PITR / export to S3 (section 18) |

**Rule of thumb:** know enough to **store and load chat history for an assistant, track document ingestion status, update counters safely, and avoid `Scan` in app code**.

## The big picture: DynamoDB in a GenAI assistant

```mermaid
flowchart LR
    user(["Employee<br/>asks a question"])
    agent["Agent<br/>Lambda / container"]
    llm[["Amazon Bedrock LLM"]]

    subgraph ddb["Amazon DynamoDB (us-east-1)"]
        chat[("ChatMessages<br/>PK session_id, SK created_at<br/>TTL expires_at")]
        emp[("Employees<br/>PK emp_id<br/>GSI department-index")]
        docs[("Documents<br/>PK doc_id<br/>status: new / embedded / failed")]
    end

    s3[("Amazon S3<br/>raw PDFs")]
    ingest["Ingestion Lambda"]
    stream["DynamoDB Stream"]
    summarizer["Lambda<br/>e.g. summarize session"]

    user -->|"1. question, session S-100"| agent
    agent -->|"2. Query newest first, Limit 10"| chat
    agent -->|"3. GetItem E1001"| emp
    agent -->|"4. history + facts + question"| llm
    llm -->|answer| agent
    agent -->|"5. PutItem both turns, expires_at = now + 30 days"| chat
    agent -->|answer| user

    s3 -->|"ObjectCreated event"| ingest
    ingest -->|"UpdateItem status, with a condition"| docs
    chat -.->|"every change"| stream
    stream -.-> summarizer
```

| Path | What it shows | Section |
|---|---|---|
| Agent → `ChatMessages` Query | Load short-term memory with one call: partition key + newest first + limit | 2, 6, 11 |
| Agent → `Employees` GetItem | Fetch facts by key in milliseconds | 2, 5 |
| Agent → `ChatMessages` PutItem with TTL | Save turns; old chats delete themselves for free | 4, 10 |
| Ingestion → `Documents` | Track RAG ingestion status per document; the PDF itself stays in S3 | 9, 11, 16 |
| Stream → Lambda | React to every change without polling | 15 |

## Hands-on notebook walkthrough

[DynamoDB_Day_to_Day_Operations.ipynb](DynamoDB_Operations.ipynb) builds both tables with `boto3.resource("dynamodb")` in `us-east-1`. Run `aws configure` once first, then run the cells top to bottom.

```
 1 Setup → 2 Create table → 3 Add items → 4 Get one → 5 Scan all → 6 Update → 7 Delete one
        → 8 Index (GSI) → 9 Chat history table → 10 Chat memory → 11 Clean up
```

| Notebook step | What it does | boto3 call(s) | Explained in |
|---|---|---|---|
| 1. Setup | Connects to DynamoDB in `us-east-1` | `boto3.resource("dynamodb", region_name=...)` | 13 |
| 2. Create a table | Creates `Employees` with partition key `emp_id`, on-demand billing | `create_table(...)`, `wait_until_exists()` | 2, 15 |
| 3. Add items | Adds Anita (E1001), then Ravi, Bhuvan (with `skills`), and Kiran in a batch | `put_item`, `batch_writer()` | 2, 4 |
| 4. Get one item | Reads E1001; shows a missing key (E9999) and `Decimal` numbers | `get_item` | 5, 12 |
| 5. Read all items | Reads the whole table into a pandas DataFrame | `scan` | 5 |
| 6. Update an item | Changes Anita's city, then takes leave only if enough remains (18 → 16; a 100-day request is refused) | `update_item` with `ConditionExpression` | 4, 9 |
| 7. Delete an item | Removes Kiran (E1004) | `delete_item` | 4 |
| 8. GSI | Adds `department-index` and queries "who is in HR?" | `table.update(GlobalSecondaryIndexUpdates=...)`, `query(IndexName=...)` | 8 |
| 9. Chat history table | Creates `ChatMessages` (PK `session_id`, SK `created_at`), turns on TTL, saves 5 messages in sessions S-100 and S-200 | `create_table`, `update_time_to_live`, `put_item` | 2, 10 |
| 10. Chat memory | Loads the last N messages newest first, reverses them, converts them to the Bedrock Converse message format, and counts today's messages with `begins_with` | `query(ScanIndexForward=False, Limit=N)` | 6, 11 |
| 11. Clean up | Deletes both tables | `delete()`, `wait_until_not_exists()` | 17 |

> If you re-run the notebook and a table already exists, use `dynamodb.Table("Employees")` instead of `create_table`. Always run step 11 when you finish so you aren't billed for idle tables.

---

## 1. What DynamoDB is

### In one sentence

Amazon DynamoDB is a **fully managed, serverless, NoSQL key-value database**: you give it a key, it gives you back the matching record in a few milliseconds, no matter how big the table gets.

### What each word means

| Term | What it means for you |
|---|---|
| **Fully managed** | AWS runs the servers, patches, backups, and replication. You never log in to a machine. |
| **Serverless** | There's no instance size to pick. You create a table and start reading and writing; it scales up and down on its own. |
| **NoSQL** | It isn't a relational (SQL) database. There are no joins, and you don't declare every column up front. |
| **Key-value** | Every record is found by its **key**. Looking things up by key is what DynamoDB is built for. |

### A simple way to picture it

If you know Python, think of a DynamoDB table as a **huge, shared, durable dictionary** that lives in AWS:

```python
# A Python dict on your laptop          # A DynamoDB table in AWS
employees = {                            # Table: Employees, key: emp_id
    "E1001": {"name": "Anita", "department": "HR", "leave_balance": 18},
    "E1003": {"name": "Bhuvan",  "department": "IT", "skills": ["python", "aws"]},
}
employees["E1001"]                       # employees.get_item(Key={"emp_id": "E1001"})
```

The difference: the dictionary disappears when your program stops and only your program can see it. A DynamoDB table is **saved permanently, copied across 3 data centres, and shared** by every Lambda, container, or notebook that has permission to use it.

Notice that Bhuvan has `skills` and Anita doesn't. Only the key (`emp_id`) is fixed; every other attribute is optional and can differ between items.

### Why GenAI apps use it

An LLM forgets everything between calls. The app has to remember things for it, and most of that memory is "small record, looked up by an ID":

| The app needs to remember… | Looked up by |
|---|---|
| The last messages in a chat | `session_id` |
| Facts about the user | `user_id` / `emp_id` |
| Whether a document has been embedded yet | `doc_id` |
| How many tokens a user has used today | `user_id` + day |

That's exactly the shape DynamoDB is fast and cheap at, which is why it's the default "memory and state" store for assistants on AWS.

### When not to use it

DynamoDB is a poor fit if you need joins, `GROUP BY` reports, free-text search, or questions you can't predict in advance (use a SQL database), or if you need to store large files (use S3). Section 16 compares the options.

### How it compares with a SQL database

| | SQL database (e.g. RDS PostgreSQL) | DynamoDB |
|---|---|---|
| Shape | Fixed columns for every row | Only the key is fixed; each item can have different attributes |
| How you ask | Any SQL query, joins across tables | Mainly by key; no joins |
| Scaling | Bigger server, read replicas | Automatic |
| You manage | Instance size, patches, storage | Almost nothing |

**The trade-off:** DynamoDB is very fast and simple if you look things up **by key**. If you need free-form questions and joins, use a SQL database.

## 2. Tables, items, attributes, and keys

| DynamoDB | Like in SQL | Note |
|---|---|---|
| Table | Table | Lives in one Region |
| Item | Row | **Max 400 KB** per item |
| Attribute | Column | A name and a value; items can have different attributes |
| Primary key | Primary key | The only required attribute; unique per item |

```json
{ "emp_id": "E1003", "name": "Bhuvan", "department": "IT", "city": "Pune",
  "leave_balance": 20, "skills": ["python", "aws"] }
```

Only `emp_id` was declared when the table was created. `name`, `city`, and `skills` were never declared; you just write them. That's what "schemaless" means.

### Key type 1: partition key only

One key value maps to **exactly one item**. Use it when you always fetch one thing by its ID.

| Table | Partition key | Typical question |
|---|---|---|
| Employees | `emp_id` | "Give me employee E1002" |
| Documents | `doc_id` | "Has leave-policy.pdf been embedded yet?" |
| Users | `user_id` | "What is this user's preferred language?" |

### Key type 2: partition key + sort key

The **partition key groups** related items. The **sort key orders** items inside the group. Together they must be unique.

```text
session_id = S-100                      session_id = S-200
  09:00:01  user       How many leave days?   10:15:00  user  What is the travel policy?
  09:00:03  assistant  You have 16 days.
  09:01:10  user       Can I carry them over?
  09:01:12  assistant  Up to 10 days.
  └─ sort key created_at keeps messages in time order
```

| Table | Partition key | Sort key | One call answers |
|---|---|---|---|
| ChatMessages | `session_id` | `created_at` | "Last 10 messages of session S-100" |
| LeaveRequests | `emp_id` | `request_date` | "Anita's leave requests in 2026" |
| DocChunks | `doc_id` | `chunk_no` | "All chunks of leave-policy.pdf, in order" |

Store times as **ISO text** (`2026-11-01T09:00:01Z`) or as numbers. Both sort correctly, so "newest first" and "between two dates" work. For numeric sort keys stored as text, such as chunk numbers, zero-pad them (`0001`, `0002`) so they sort correctly.

## 3. How DynamoDB spreads data (hot partitions)

DynamoDB hashes the **partition key** to decide which partition, or storage node, holds an item. Each partition is copied to 3 AZs and handles about **3,000 reads and 1,000 writes per second**. DynamoDB adds partitions as the table grows.

| Partition key choice | Result |
|---|---|
| Many distinct values used evenly (`session_id`, `emp_id`, `doc_id`) | Load spreads across partitions, so it stays fast at any scale |
| Few values used by everyone (`status = NEW`, `country = IN`, today's date) | All traffic hits one partition, causing **throttling** (a "hot key") |

**Rule:** choose a partition key with **many distinct values** and spread requests across them.

## 4. Writing: Put, Update, Delete

| Call | Does | Watch out |
|---|---|---|
| `PutItem` | Writes a whole item | If the key exists, the old item is **replaced completely**, and attributes you didn't include are lost |
| `UpdateItem` | Changes listed attributes (`SET`, `REMOVE`, `ADD`) | **Creates** the item if it doesn't exist |
| `DeleteItem` | Removes one item by key | No error if it wasn't there |
| `BatchWriteItem` | Up to **25** puts or deletes in one call | Each item succeeds or fails on its own, so check `UnprocessedItems` |

In boto3, `table.batch_writer()` (used in notebook step 3) wraps `BatchWriteItem` for you: it splits items into groups of 25 and retries unprocessed ones automatically.

All write calls need the **full primary key**.

```text
UpdateExpression:  SET leave_balance = leave_balance - :days, updated_by = :who
Values:            :days = 2,  :who = "anita"
Result:            leave_balance 18 -> 16; everything else unchanged
```

> **Common bug:** using `PutItem` to change one field and accidentally deleting all the others. Use `UpdateItem` for partial changes.

## 5. Reading: GetItem, Query, Scan

| Call | You give | Reads | Use it for |
|---|---|---|---|
| `GetItem` | The full primary key | 1 item | Fetching one known item |
| `Query` | Partition key + optional sort-key condition | Only matching items | All messages in a session; one person's requests |
| `Scan` | Nothing | **The whole table** | One-off exports or tiny tables, **not app code** |
| `BatchGetItem` | Up to **100** keys | Those items | Fetching a known list of IDs |

> If your app needs a `Scan` to answer a question every time, the key design is wrong for that question. Change the key or add an index (section 8).

## 6. Querying with the sort key

A `Query` always uses **partition key = value**. You can then narrow the sort key:

| Sort key condition | Example on ChatMessages | Returns |
|---|---|---|
| (none) | `session_id = S-100` | All messages in the session, oldest first |
| `>`, `<`, `>=`, `<=` | `created_at > 2026-11-01T09:01` | Messages after 09:01 |
| `BETWEEN ... AND ...` | `created_at BETWEEN 09:00 AND 09:30` | Messages in that window |
| `begins_with` | `begins_with(created_at, "2026-11-01")` | Messages on 1 November |

| Option | Effect |
|---|---|
| `ScanIndexForward=False` (CLI `--no-scan-index-forward`) | Newest first |
| `Limit=10` | Stop after 10 items |
| **Both together** | **The last 10 messages**, which is what a chat assistant loads as memory |

```python
from boto3.dynamodb.conditions import Key

resp = chats.query(
    KeyConditionExpression=Key("session_id").eq("S-100"),
    ScanIndexForward=False,   # newest first
    Limit=10,
    ConsistentRead=True)      # don't miss the message you just saved
history = list(reversed(resp["Items"]))  # oldest first for the LLM
```

## 7. Filters and pagination

A `FilterExpression` runs **after** the read. It reduces the data sent back to you, **not the cost or time**. You pay for every item read.

```text
Query reads 100 items (charged) -> FilterExpression role = user -> you receive 48 items
```

- One `Query` or `Scan` call returns **at most 1 MB**. If there's more, the response includes `LastEvaluatedKey`. Call again with `ExclusiveStartKey` set to that value to get the next page.
- The CLI paginates for you. In boto3, loop until `LastEvaluatedKey` is missing, or use `client.get_paginator("query")`.
- To count items without fetching them, use `Select="COUNT"`.

```python
items, kwargs = [], {"KeyConditionExpression": Key("session_id").eq("S-100")}
while True:
    resp = chats.query(**kwargs)
    items += resp["Items"]
    if "LastEvaluatedKey" not in resp:
        break
    kwargs["ExclusiveStartKey"] = resp["LastEvaluatedKey"]
```

## 8. Design from your questions, then add GSIs

In SQL, you design tables first and write queries later. In DynamoDB, you do the opposite: **list every question the app will ask**, then choose keys so that each question is one `GetItem` or `Query`.

| # | Question the HR assistant asks | Answered by |
|---|---|---|
| 1 | Get employee E1001 | `GetItem` on Employees, key `emp_id` |
| 2 | Last 10 messages of a chat session | `Query` on ChatMessages, `session_id`, newest first, limit 10 |
| 3 | Save a new message | `PutItem` on ChatMessages |
| 4 | All employees in the HR department | `Query` on GSI `department-index` |
| 5 | Delete chats older than 30 days | TTL attribute `expires_at` |

Write this table **before you create anything**. If a question would need a `Scan`, change the key or add an index now.

### Global Secondary Index (GSI)

A table can only be queried by its own key. To query by another attribute, such as `department`, add a **GSI**. A GSI is a separate copy of the items with a different key, and DynamoDB keeps it updated. You then `Query` the index by name (`IndexName="department-index"`).

- You can add a GSI at any time, including to a table that already has data.
- GSI reads are **eventually consistent**: a write appears in the index a moment later, and strongly consistent reads aren't available on a GSI.
- Every table write is also written to each GSI that includes the item, so **each GSI adds write cost**.
- GSI keys **don't have to be unique**; many items can share `department = HR`.
- Items that don't have the GSI key attribute are left out. This creates a **sparse index**, which is useful for things like "only items with a `status`".
- The default limit is 20 GSIs per table. Most tables need 0–3.

**Rule of thumb from SQL:** if you'd write `CREATE INDEX ... ON (x)` because you query `WHERE x = ...`, the DynamoDB answer is usually a GSI with partition key `x`.

## 9. Safe updates: conditions, counters, and transactions

| Tool | Example | Protects against |
|---|---|---|
| **Condition expression** | `leave_balance >= :days` | Spending more than is available; two updates racing |
| | `attribute_not_exists(emp_id)` | Overwriting an existing item with `PutItem` (create only if new) |
| **Atomic counter** | `SET views = views + :one` (or `ADD views :one`) | Lost updates when many requests add at the same time |
| **Transactions** | `TransactWriteItems` (up to **100** items) | Half-finished multi-item changes; they're all or nothing |

```python
from botocore.exceptions import ClientError

try:
    employees.update_item(
        Key={"emp_id": "E1001"},
        UpdateExpression="SET leave_balance = leave_balance - :days",
        ConditionExpression="leave_balance >= :days",
        ExpressionAttributeValues={":days": 2},
        ReturnValues="UPDATED_NEW")
except ClientError as e:
    if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
        print("Not enough leave")   # the safety check worked; nothing changed
    else:
        raise
```

`ConditionalCheckFailedException` isn't a bug. **It's the database refusing an unsafe write.** Catch it and respond to the user.

The notebook's `take_leave()` function (step 6) catches the same error more directly with `except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:`. Both forms work; the `ClientError` version above also lets you re-raise any other error.

## 10. TTL: automatic deletion

Choose a **number** attribute, such as `expires_at`, that holds a time in **Unix seconds**. After that time, DynamoDB deletes the item **at no cost**, usually within a few days.

- Use it for chat sessions, OTPs, temporary state, and caches.
- TTL isn't exact to the second. If expired items must never be returned, also filter on `expires_at > now`.
- If the attribute is missing or isn't a number, the item never expires.

```python
import time
expires_at = int(time.time()) + 30 * 24 * 3600   # 30 days from now
```

## 11. DynamoDB in a GenAI app

**Chat memory flow** (see the diagram at the top):

1. An employee asks "Can I carry my leave over?" in session `S-100`.
2. The agent **loads memory**: `Query` ChatMessages for `S-100`, newest first, last 10 messages.
3. It **fetches facts**: `GetItem` Employees `E1001` returns `leave_balance = 16` (after the 2-day leave taken in notebook step 6).
4. It calls the LLM with the chat history, employee facts, and question.
5. It **saves both turns** with `PutItem`, each with `expires_at = now + 30 days`.

Other GenAI uses:

| Use | Key design |
|---|---|
| Document registry for RAG ingestion (status: `new` / `embedded` / `failed`) | PK `doc_id` |
| Cache of LLM answers for repeated questions | PK `hash(prompt)` + TTL |
| Per-user token usage and rate limits | PK `user_id`, SK `day`; atomic counter |
| Agent run / tool-call log | PK `run_id`, SK `step_no` |

LangChain includes a DynamoDB chat-history class, and agent frameworks can store their state in DynamoDB. Underneath, they use the same design: `session_id` + time, newest first.

## 12. Troubleshooting

| Error | Usual cause | Fix |
|---|---|---|
| `ResourceNotFoundException` | Wrong table name or **wrong Region** | Check `aws configure get region` |
| `ValidationException: key element does not match the schema` | Key missing, misnamed, or the wrong type (`S` vs `N`) | Pass the exact key attributes with the correct types |
| `ValidationException: ... reserved keyword: name` | `name`, `status`, `date`, and `data` are reserved words | Use a placeholder: `#n` with `ExpressionAttributeNames={"#n": "name"}` |
| `ConditionalCheckFailedException` | Your condition was false; the safety check worked | Read the item and decide what to do |
| `ProvisionedThroughputExceededException` / throttling | Hot partition key, or provisioned capacity is too low | Choose a better key; use on-demand mode |
| `TypeError: Float types are not supported` (boto3) | Writing a Python `float` | Use `Decimal("4.5")` |
| Numbers come back as `Decimal('18')` | boto3 keeps numbers exact | Convert with `int(...)` or `float(...)` |
| Query returns nothing | Partition key value differs (case, spaces) | Run `GetItem` with the exact value first |
| Only some items returned | Results are paginated at 1 MB | Loop on `LastEvaluatedKey` (section 7) |

---

## 13. Data types and DynamoDB JSON (working knowledge)

| Type code | Type | Example |
|---|---|---|
| `S` | String | `"Anita"` |
| `N` | Number (sent as text) | `"18"` |
| `BOOL` | true / false | `true` |
| `NULL` | Empty | `true` |
| `M` | Map (object) | `{"role": {"S": "user"}}` |
| `L` | List | `[{"S": "a"}, {"N": "1"}]` |
| `SS` / `NS` | Set of strings / numbers | `["python", "aws"]` |

The CLI and the low-level API (`boto3.client`) use **DynamoDB JSON**, where every value is wrapped with its type:

| Normal JSON | DynamoDB JSON |
|---|---|
| `{"emp_id": "E1001", "leave_balance": 18}` | `{"emp_id": {"S": "E1001"}, "leave_balance": {"N": "18"}}` |

`boto3.resource("dynamodb")`, which the notebook uses, accepts **normal Python values**. In the console, you can turn off "View DynamoDB JSON".

## 14. SQL vs DynamoDB (working knowledge)

| Concept | Relational database | DynamoDB |
|---|---|---|
| Schema | Every column declared; `ALTER TABLE` to change | Only the key is declared |
| Primary key | Any columns; often auto-increment | Partition key or partition + sort key; **no auto-increment**, so you choose IDs (UUIDs, ULIDs) |
| Relationships | Foreign keys enforced | None enforced; store IDs or copy values |
| Joins | Yes, at read time | No; shape data for the read, or make two calls |
| Extra lookups | `CREATE INDEX` on any columns | GSI (new key) or LSI (new sort key) |
| Ad hoc questions | Any `SELECT ... WHERE ... GROUP BY` | Only what keys and indexes support; otherwise `Scan` |
| Aggregates | Built in | Not built in; compute in code or keep counters |
| Transactions | Any rows, any tables | Up to 100 items |
| Data design | **Normalize**: store each fact once | **Denormalize**: copy data where it's read |
| Speed at huge scale | Depends on query plan and server | Same few milliseconds by key |

Which questions fit which database:

| Question | Good fit |
|---|---|
| One employee by ID | Both |
| All HR staff | Both (SQL index / GSI) |
| Anita's leave in 2026 | Both (SQL range / sort-key range) |
| Take 2 leave days only if enough remain | Both (`WHERE` / condition expression) |
| Employee + department head's name | SQL is easier (join) |
| Count staff per department | SQL is easier (`GROUP BY`) |
| Names containing "an" | SQL or a search engine (DynamoDB would need `Scan`) |
| Last 10 chat messages from 1 billion rows | **DynamoDB** is easier |

If most of your questions look like the top rows, DynamoDB fits. If they're joins, `GROUP BY`, text search, or questions you haven't thought of yet, use a relational database.

### Related data without joins

| Approach | How | Use when |
|---|---|---|
| **Copy it in** (denormalize) | Store `department_name` inside each Employees item | The copied value rarely changes; otherwise you must update every copy |
| **One-to-many in one table** | PK = parent ID, SK = child ID or date (`emp_id` + `request_date`) | You read the children of one parent together |
| **Two calls** | Read the employee, then read the department by ID | Reads are rare or data is small; it's still milliseconds |

> A relational habit to unlearn: "never store anything twice." In DynamoDB, storing a small value twice to avoid a join is normal.

## 15. Capacity, consistency, and Streams (working knowledge)

| | On-demand | Provisioned |
|---|---|---|
| You set | Nothing | Reads and writes per second, optionally with auto scaling |
| You pay | Per request | Per hour for the capacity you set, whether used or not |
| Best for | New apps, spiky or unknown traffic, labs | Steady, predictable traffic |
| When traffic jumps | Scales automatically | Requests above your setting are throttled |

**Use on-demand.** Switch to provisioned only when traffic is steady and the bill shows a clear saving.

| Read type | Sees a write made a moment ago? | Cost |
|---|---|---|
| Eventually consistent (default) | Usually within a second | Half |
| Strongly consistent (`ConsistentRead=True`) | Always | Full; not available on GSIs |

For chat memory, use a **strongly consistent read** when loading history right after saving the user's message, so the newest message isn't missed.

**Streams** keep a 24-hour log of every insert, update, and delete. A Lambda can read it to summarize a finished chat, update a search index, or send events.

## 16. DynamoDB, RDS, or S3? (working knowledge)

| Need | Choose | Why |
|---|---|---|
| Look up small records by ID quickly at any scale | **DynamoDB** | Millisecond reads by key; no servers |
| Reports, joins, ad hoc SQL | **RDS / Aurora** | SQL handles questions you didn't plan for |
| Files: PDFs, images, datasets, large JSON | **S3** | Cheap per GB, any size; DynamoDB items max out at 400 KB |
| Semantic search over embeddings | **Vector store** (S3 Vectors, OpenSearch, ...) | Built for similarity search |

**Common pattern:** the PDF lives in **S3**, its processing status lives in **DynamoDB**, and its vectors live in a **vector store**.

## 17. Cost (working knowledge)

| You pay for | Notes |
|---|---|
| Reads and writes | On-demand bills per request. Larger items cost more: writes are billed per 1 KB and reads per 4 KB. |
| Storage | Per GB per month, including indexes |
| Extras | Backups, Streams reads, global tables, only if you enable them |
| Always free | A monthly free allowance, including 25 GB of storage; labs fit easily |

**Cost traps:** `Scan` in app code, many GSIs on a busy table, large items such as full documents (store them in S3 and keep a pointer), and keeping chat history forever (use TTL).

---

## 18. Awareness only (skip for now)

| Topic | One-line summary |
|---|---|
| Local Secondary Index (LSI) | Same partition key, different sort key; must be created with the table |
| Single-table design | Many entity types in one table to save calls; powerful but advanced |
| Global tables | The same table replicated across several Regions |
| DAX | An in-memory cache in front of DynamoDB |
| PartiQL | SQL-like syntax for DynamoDB; still key-based underneath |
| Point-in-time recovery, export to S3 | Backups and analytics exports |

## 19. GenAI scenarios you should be able to handle

| Scenario | What you configure |
|---|---|
| Assistant needs conversation memory | `ChatMessages`: PK `session_id`, SK `created_at`; Query newest first with `Limit`; TTL `expires_at` |
| Track which documents have been embedded | `Documents`: PK `doc_id`, `status` attribute; `UpdateItem` from the ingestion Lambda; optional sparse GSI on `status` for failed items |
| Two workers might process the same document | Conditional update: `SET status = :processing` only if `status = :new` |
| Limit each user to N tokens per day | PK `user_id`, SK `day`; atomic `ADD tokens :n` with a condition on the limit |
| Cache LLM answers for repeated questions | PK `hash(prompt)` + TTL |
| Need "all employees in HR" | Add a GSI on `department`, not a `Scan` with a filter |
| Throttling at scale | Check for a hot partition key; use on-demand mode |
| Want to store full documents in DynamoDB | Don't. Store them in S3 and keep the S3 key in DynamoDB (400 KB item limit) |

## Sources

- AWS documentation: [What is DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html), [partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html), [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html), [secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html), [condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html), [TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html), [Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html), and [read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html).