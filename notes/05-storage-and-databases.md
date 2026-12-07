# 05 · Storage and databases

## Three kinds of storage
| Service | Type | What it is | Like |
|---|---|---|---|
| **S3** | Object storage | Store any file as an "object" in a bucket, reached by its name. Practically unlimited, designed for 99.999999999% (eleven nines) durability | A giant self-storage warehouse with labelled boxes |
| **EBS** | Block storage | A virtual disk attached to one EC2 server, in one AZ | Your laptop's hard drive |
| **EFS** | File storage | A shared folder many servers can use at once, across AZs | A shared Google Drive folder |

### S3 essentials
- **Storage classes:** Standard for files used often, Infrequent Access for rarely read files, Glacier for archives. **Lifecycle rules** move old files to cheaper classes automatically.
- **Block Public Access** is on by default for new buckets. Keep it on.
- **Versioning** keeps old copies, so you can recover from accidental deletes or overwrites.
- **Encryption** at rest is on by default; use the customer's own KMS key for regulated data.
- **Events:** a new upload can trigger a Lambda or send a message to SQS. This is how most document pipelines (including RAG ingestion) start.

## Databases: pick by how you'll ask for the data
| Service | What it is | Pick it for | Like |
|---|---|---|---|
| **RDS / Aurora** | Managed SQL databases (Postgres, MySQL and others) | Tables, joins, transactions | A filing cabinet with strict forms |
| **DynamoDB** | Serverless key-value NoSQL | Fast lookups by key, at any scale | A wall of lockers: key in, contents out |
| **ElastiCache** | In-memory Redis or Memcached | Caching, sessions, leaderboards | Sticky notes on your desk |
| **OpenSearch** | Search engine with vector search | Text search, logs, RAG retrieval | The library's index cards |
| **Redshift** | Data warehouse | Big analytics queries over lots of history | The archive room for reports |

### Keeping databases available
- **RDS Multi-AZ:** a standby copy in another AZ, kept in sync. If the main database fails, it switches over automatically.
- **Read replicas:** extra copies that handle reads, to spread read traffic.
- **Aurora** keeps six copies of the data across three AZs.
- **DynamoDB** reads are eventually consistent by default; you can ask for strongly consistent reads. (This is the CAP trade-off from system design.)
- **Backups:** automated backups with point-in-time restore for RDS and DynamoDB.

### For GenAI and RAG
Documents in **S3** → chunked and embedded → vectors stored in **OpenSearch** (or Aurora Postgres with pgvector, or a Bedrock Knowledge Base, which manages this for you). Chat history in **DynamoDB**, keyed by conversation ID.

## Say it in the interview
> "Customer records go in Aurora because we need transactions and joins. Chat sessions go in DynamoDB keyed by session ID, because it's a simple key lookup at any scale. Hot reads get an ElastiCache layer, and documents live in S3 with versioning on and public access blocked."

## Quick test
1. Store 10 million scanned PDFs cheaply. Which service, and what keeps the cost down?
2. Look up a session by ID in milliseconds. Which database?
3. What does RDS Multi-AZ protect you from?

<details><summary>Answers</summary>

1. S3, with lifecycle rules moving old files to Infrequent Access or Glacier. 2. DynamoDB (or ElastiCache). 3. A database server or data centre failing; it fails over to the standby in another AZ.
</details>
