<div align="center">

# 🚀 GenAI Fly

**Hands-on notebooks covering Python, Pydantic, databases, and the building blocks of Generative AI development**

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

</div>

---

## 📁 Project Structure

```
genai-fly/
├── 01-python/
│   ├── 01_Variables_Types.ipynb            # Variables, types, f-strings, collections
│   ├── 02_Conditions_Loops.ipynb           # Conditions, loops, comprehensions
│   ├── 03_Functions_DataStructures.ipynb   # Functions, lists, dicts, sets, tuples, lambdas
│   ├── 04_File_IO_JSON.ipynb               # File I/O, JSON, CSV, mini AI workflow
│   ├── 05_OOP_Classes.ipynb                # Classes, objects, methods, properties
│   ├── 06_OOP_Inheritance_ABC.ipynb        # Inheritance, ABCs, composition, class methods
│   ├── 07_Pydantic_Database.ipynb          # Pydantic validation and database basics
│   ├── 08_HTTP_Requests.ipynb              # HTTP requests and APIs
│   ├── 09_Exception_Handling_Logging.ipynb # Exception handling, logging, and retry
│   ├── 10_Async.ipynb                      # Async Python and concurrent API requests
│   └── employee.csv                        # Sample customer data read in notebook 04
├── 02-aws/
│   ├── 1_network/
│   │   └── AWS_Networking_VPC.md           # VPCs, subnets, CIDR blocks, IP planning
│   ├── 2_S3/
│   │   ├── AWS_S3.md                       # S3 basics and day-to-day operations with Boto3
│   │   └── S3_Day_to_Day_Operations.ipynb  # Hands-on: buckets, upload, list, download, presigned URLs
│   ├── 3_dynamo_db/
│   │   ├── AWS_DynamoDB.md                 # What DynamoDB is, keys, safe writes, GSIs, TTL, chat memory
│   │   └── DynamoDB_Operations.ipynb       # Hands-on: tables, CRUD, GSI, chat history with TTL
│   ├── 4_iam_lambda_s3_dynamodb/
│   │   ├── 02_AWS_IAM.md                   # IAM identities, policies, roles, and least privilege
│   │   ├── Lab_Lambda_S3_to_DynamoDB.md     # AWS console walkthrough
│   │   └── lab_lambda_s3_dynamodb/
│   │       ├── README.md                   # Step-by-step lab guide
│   │       ├── lambda_function.py          # Reads employee JSON from S3 and writes to DynamoDB
│   │       ├── data/
│   │       │   ├── employees.json          # Initial sample data
│   │       │   └── new-hires.json           # Second batch of sample data
│   │       └── policies/
│   │           ├── permissions-policy.json # What the Lambda function can access
│   │           └── trust-policy.json       # Lets Lambda assume the IAM role
│   └── 5_dynamo_streams_sns_sqs/
│       ├── Lab_DynamoDB_Streams_SNS_SQS.md # AWS console walkthrough for new-employee notifications
│       ├── README.md                      # Step-by-step lab guide
│       ├── lambda.py                      # Logs DynamoDB insert, update, and delete events
│       ├── data/
│       │   └── week2-hires.json            # Sample records that trigger notifications
│       ├── policies/
│       │   ├── publisher-policy.json      # Lets the publisher read the stream and publish to SNS
│       │   ├── queue-attributes.json       # Queue policy in the format expected by the AWS CLI
│       │   ├── queue-policy.json           # Lets the SNS topic send messages to the SQS queue
│       │   ├── trust-policy.json           # Lets Lambda assume the IAM roles
│       │   └── worker-policy.json          # Lets the worker consume SQS messages
│       ├── publisher/
│       │   └── lambda_function.py          # Publishes new-employee events to SNS
│       └── worker/
│           └── lambda_function.py          # Optional SQS consumer for IT onboarding
└── README.md
```

## 📚 Contents

| #  | Notebook                                                | Topics                                                                                                             |
|----|---------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| 01 | [Variables & Types](01-python/01_Variables_Types.ipynb) | variables · int · float · str · bool · None · type hints · type conversion · f-strings · list · dict · set · tuple |
| 02 | [Conditions & Loops](01-python/02_Conditions_Loops.ipynb) | if/elif/else · comparison, boolean & membership operators · for · range() · enumerate() · accumulation pattern · while · break/continue · list & dict comprehensions |
| 03 | [Functions & Data Structures](01-python/03_Functions_DataStructures.ipynb) | functions · parameters & return values · default parameters · \*args · \*\*kwargs · list methods · dict methods & safe access · sets · tuples · zip() · functions as objects · lambda · sorted() · map() · filter() |
| 04 | [File I/O, JSON & CSV](01-python/04_File_IO_JSON.ipynb) | json.loads() · json.dumps() · json.dump() · json.load() · `with` statement · reading & appending files · csv.DictReader · custom delimiters · CSV without headers · csv.Sniffer · mini AI workflow (prompt → data → response → log) <br> 📎 Uses [`employee.csv`](01-python/employee.csv) |
| 05 | [OOP: Classes and Objects](01-python/05_OOP_Classes.ipynb) | classes · objects · `__init__` · `self` · instance methods · `__repr__` · `@property` · working with lists of objects |
| 06 | [OOP Part 2: Inheritance and ABCs](01-python/06_OOP_Inheritance_ABC.ipynb) | inheritance · method overriding · abstract base classes (`ABC`, `@abstractmethod`) · public/protected/private naming · `@classmethod` · `@staticmethod` · composition · `isinstance()` |
| 07 | [Pydantic and Databases](01-python/07_Pydantic_Database.ipynb) | Pydantic models · field constraints · optional fields · allowed values · validating dictionaries and JSON · serializing models · nested models · AI classification validation · database basics · PostgreSQL |
| 08 | [HTTP Requests and APIs](01-python/08_HTTP_Requests.ipynb) | APIs · GET · query parameters · HTTP status codes · POST · PUT/PATCH · DELETE · headers and authentication · network and HTTP errors · validating API responses with Pydantic |
| 09 | [Exception Handling, Logging & Retry](01-python/09_Exception_Handling_Logging.ipynb) | exceptions · `try`/`except` · `finally` · `raise` · logging levels · handling bad CSV rows · retrying temporary failures |
| 10 | [Async Python](01-python/10_Async.ipynb) | `async`/`await` · `asyncio.gather()` · errors and timeouts · concurrent HTTPX requests · Pydantic validation · concurrency limits · AI engineering |

### AWS: IAM, Lambda, S3, and DynamoDB

- [AWS IAM for beginners](02-aws/4_iam_lambda_s3_dynamodb/02_AWS_IAM.md) — users, groups, roles, policies, and least privilege.
- [S3 to DynamoDB with Lambda: console lab](02-aws/4_iam_lambda_s3_dynamodb/Lab_Lambda_S3_to_DynamoDB.md) — load employee records from an S3 JSON file into DynamoDB.
- [Step-by-step lab guide](02-aws/4_iam_lambda_s3_dynamodb/lab_lambda_s3_dynamodb/README.md) — includes the Lambda handler, sample JSON files, and IAM policy templates.

### AWS: DynamoDB Streams, SNS, and SQS

- [New-employee notifications: console lab](02-aws/5_dynamo_streams_sns_sqs/Lab_DynamoDB_Streams_SNS_SQS.md) — use DynamoDB Streams and Lambda to publish new hires to SNS for email and SQS delivery.
- [Step-by-step lab guide](02-aws/5_dynamo_streams_sns_sqs/README.md) — builds on the S3-to-DynamoDB lab and adds an optional SQS worker for IT onboarding.

## ⚙️ Getting Started

To run the Jupyter notebooks locally, create and activate a virtual environment, then install Jupyter:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyter
jupyter notebook
```

Open a notebook from the Jupyter interface and run its cells in order. On Windows, activate the environment with `.venv\Scripts\activate`.

---

If this helped you, drop a ⭐ — it keeps the motivation going.