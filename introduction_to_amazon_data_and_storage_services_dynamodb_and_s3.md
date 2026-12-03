# Introduction to Amazon Data and Storage Services (DynamoDB and S3)

## 1. Overview of AWS Storage & Database Services

AWS offers purpose-built data and storage services designed for high durability, scalability, and low latency. Two core foundational services are **Amazon S3** (for unstructured object storage) and **Amazon DynamoDB** (for managed NoSQL key-value and document databases).

## 2. Amazon Simple Storage Service (Amazon S3)

**Amazon S3** is an infinitely scalable, high-speed object storage service built to store and retrieve any amount of data from anywhere on the web.

### Core Concepts of Amazon S3

* **Buckets:** Top-level logical containers that hold objects. Bucket names must be **globally unique** across all AWS accounts and regions, and each bucket is created within a specific AWS Region.
* **Objects:** The fundamental entities stored in S3, consisting of:
  * **Key:** The full path/filename of the object (e.g., `reports/2026/audit.pdf`).
  * **Value:** The actual file data (from `0 bytes` up to `5 TB` per single object).
  * **Metadata & Version ID:** Key-value pairs describing the object (content type, encryption status) and version tracking if versioning is enabled.
* **Durability & Availability:** Designed for **99.999999999% (11 nines) of durability** across multiple Availability Zones (AZs).

### S3 Storage Classes

1. **S3 Standard:** High throughput and low millisecond latency for frequently accessed data.
2. **S3 Intelligent-Tiering:** Automatically moves objects between frequent and infrequent access tiers based on changing access patterns.
3. **S3 Standard-IA (Infrequent Access):** Lower storage cost for data accessed less frequently, with a per-GB retrieval fee.
4. **S3 Glacier (Instant Retrieval / Flexible Retrieval / Deep Archive):** Ultra-low-cost archival storage for long-term backups and compliance retention.

### Key S3 Security & Management Features

* **Block Public Access:** Enabled by default on all new buckets to prevent accidental data leaks.
* **Encryption:** Supports Server-Side Encryption (`SSE-S3`, `SSE-KMS`) by default and TLS encryption in transit.
* **S3 Versioning:** Preserves every version of an object, protecting against accidental overwrites or deletions.
* **Lifecycle Policies:** Automatically transitions older objects to cheaper storage classes (e.g., Glacier) or deletes them after a specified number of days.

### Step-by-Step Hands-On: Creating an S3 Bucket & Uploading an Object

1. Open the **AWS Management Console** and search for **S3**.
2. Click **Create bucket**.
3. Enter a globally unique **Bucket name** (e.g., `mtech-cyber-lab-bucket-2026`) and select your preferred **AWS Region**.
4. Keep **Block all public access** checked and optionally enable **Bucket Versioning**.
5. Click **Create bucket**.
6. Open your newly created bucket $\rightarrow$ click **Upload** $\rightarrow$ **Add files** $\rightarrow$ select a sample file $\rightarrow$ click **Upload**.

## 3. Amazon DynamoDB

**Amazon DynamoDB** is a fully managed, serverless **NoSQL database** service that delivers consistent, single-digit millisecond performance at any scale.

### Core Concepts of Amazon DynamoDB

* **Tables:** Collections of data items (schemaless—items in the same table do not need to share the exact same attributes).
* **Items:** Individual records inside a table, analogous to rows in a relational database (maximum item size is `400 KB`).
* **Attributes:** Individual data elements inside an item, analogous to columns (supports scalar types like String, Number, Binary, Boolean, as well as nested Lists and Maps).
* **Primary Keys:** Uniquely identify every item in a table:
  * **Partition Key (Simple Primary Key):** A single attribute (e.g., `UserID`) used by DynamoDB's internal hash function to distribute data across storage partitions.
  * **Composite Primary Key (Partition Key + Sort Key):** Combines a Partition Key (e.g., `CustomerID`) and a Sort Key (e.g., `OrderDate`) to store related items together in sorted order.

### Read/Write Capacity Modes & Consistency

* **Capacity Modes:**
  * **On-Demand Mode:** Automatically scales read/write throughput instantly; pay per request.
  * **Provisioned Mode:** Specify exact Read Capacity Units (RCUs) and Write Capacity Units (WCUs) per second, with optional Auto Scaling.
* **Read Consistency:**
  * **Eventually Consistent Reads (Default):** Maximizes read throughput; reflects recent writes within ~1 second.
  * **Strongly Consistent Reads:** Returns the most up-to-date data reflecting all prior successful writes.

### Step-by-Step Hands-On: Creating a DynamoDB Table & Adding Items

1. Open the **AWS Management Console** and search for **DynamoDB**.
2. Click **Tables** $\rightarrow$ **Create table**.
3. Configure the table schema:
   * **Table name:** `StudentRecords`
   * **Partition key:** `StudentID` (Type: `String`)
   * **Sort key (Optional):** `CourseCode` (Type: `String`)
4. Under **Table settings**, keep **Default settings** (On-demand or Free Tier provisioned capacity) and click **Create table**.
5. Once the table status becomes **Active**, select `StudentRecords` $\rightarrow$ click **Explore table items** $\rightarrow$ **Create item**.
6. Add attributes:
   * `StudentID`: `"ST101"`
   * `CourseCode`: `"MBA101"`
   * Click **Add new attribute** $\rightarrow$ **String** $\rightarrow$ Name: `StudentName`, Value: `"Aarav Sharma"`
7. Click **Create item** and run a **Query** or **Scan** to retrieve the record.

## 4. Amazon S3 vs. Amazon DynamoDB Comparison

| Feature | Amazon S3 | Amazon DynamoDB |
| :--- | :--- | :--- |
| **Service Category** | Object Storage | NoSQL Database (Key-Value & Document) |
| **Data Structure** | Unstructured files/blobs stored in buckets | Structured/semi-structured JSON-like items in tables |
| **Max Item / Object Size** | Up to `5 TB` per object | Up to `400 KB` per item |
| **Querying Mechanism** | Retrieved by exact Object Key (or S3 Select) | Fast indexed queries via Partition Key & Sort Key |
| **Latency** | Tens to hundreds of milliseconds | Single-digit milliseconds |
| **Best Use Cases** | Media files, backups, static websites, data lakes | User profiles, session state, IoT telemetry, shopping carts |