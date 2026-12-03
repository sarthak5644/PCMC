# Introduction to Amazon EC2 and AWS Lambda

## 1. Overview of AWS Compute Services

AWS provides a broad spectrum of compute services to run applications in the cloud, ranging from virtual machines that give you complete operating system control to serverless functions that execute code without managing servers. Two of the most fundamental compute services are **Amazon EC2** and **AWS Lambda**.

## 2. Amazon Elastic Compute Cloud (Amazon EC2)

**Amazon EC2** is an Infrastructure-as-a-Service (IaaS) offering that provides resizable virtual servers—called **instances**—in the cloud.

### Core Components of Amazon EC2

* **Amazon Machine Image (AMI):** A pre-configured template containing the operating system (e.g., Amazon Linux, Ubuntu, Windows Server), application server, and software packages needed to launch an instance.
* **Instance Types:** Define the hardware specifications of the virtual machine, categorized by workload optimization:
  * **General Purpose (`t3`, `m6i`):** Balanced CPU, memory, and networking (web servers, development environments).
  * **Compute Optimized (`c6i`):** High-performance processors (batch processing, gaming servers, scientific modeling).
  * **Memory Optimized (`r6i`, `x2idn`):** Large RAM capacity (in-memory databases, real-time big data analytics).
  * **Storage Optimized (`i3`, `d3`):** High sequential read/write access (NoSQL databases, data warehousing).
* **Security Groups:** Virtual stateful firewalls attached to EC2 instances that control inbound and outbound traffic at the instance level (e.g., allowing SSH on port `22`, HTTP on port `80`, or HTTPS on port `443`).
* **Key Pairs:** Public-private cryptographic key pairs used to securely authenticate via SSH (Linux) or decrypt the administrator password (Windows) when connecting to an instance.
* **Elastic Block Store (EBS):** Persistent block-level storage volumes attached to EC2 instances that retain data even after the instance stops.

### EC2 Pricing Models

1. **On-Demand Instances:** Pay by the second or hour with no long-term commitment; ideal for unpredictable workloads.
2. **Savings Plans / Reserved Instances:** Commit to a 1- or 3-year term for discounts up to 72% over On-Demand pricing.
3. **Spot Instances:** Bid on unused AWS EC2 capacity for up to 90% discount; ideal for fault-tolerant, stateless, or batch jobs.

### Step-by-Step Hands-On: Launching an EC2 Instance

1. Sign in to the **AWS Management Console** and search for **EC2**.
2. Click **Instances** $\rightarrow$ **Launch instances**.
3. Enter a name (e.g., `MyFirstWebServer`) and select an **AMI** (e.g., *Amazon Linux 2023 AMI*, Free Tier eligible).
4. Choose an **Instance type** (e.g., `t2.micro` or `t3.micro`).
5. Under **Key pair (login)**, click **Create new key pair**, download the `.pem` file, and store it securely.
6. Under **Network settings**, create a **Security Group** allowing SSH (`TCP 22`) from *My IP* and HTTP (`TCP 80`) from *Anywhere (`0.0.0.0/0`)*.
7. Click **Launch instance**, wait for the state to become **Running**, and connect via SSH:
   ```bash
   chmod 400 my-key.pem
   ssh -i my-key.pem ec2-user@<Public-IPv4-Address>
   ```

## 3. AWS Lambda (Serverless Compute)

**AWS Lambda** is a Function-as-a-Service (FaaS) serverless compute service that lets you run code without provisioning, patching, or managing servers.

### How AWS Lambda Works

* **Event-Driven Execution:** Lambda functions execute automatically in response to triggers/events—such as an HTTP request via **Amazon API Gateway**, a file upload to **Amazon S3**, a table update in **Amazon DynamoDB**, or a scheduled **Amazon EventBridge** cron rule.
* **Automatic Scaling:** Scales seamlessly from a few requests per day to thousands of concurrent executions per second.
* **Pay-Per-Use Billing:** You are charged only for the **number of requests** and the **execution duration** (measured in milliseconds) multiplied by the allocated memory (`128 MB` to `10,240 MB`). When code is not running, you pay `$0`.
* **Supported Runtimes:** Native support for Python, Node.js, Java, C# (.NET), Go, Ruby, and custom runtimes via container images.
* **Execution Timeout:** Maximum runtime per invocation is **15 minutes** (900 seconds).

### Step-by-Step Hands-On: Creating a Lambda Function

1. Open the **AWS Management Console** and search for **Lambda**.
2. Click **Create function** $\rightarrow$ select **Author from scratch**.
3. Enter a **Function name** (e.g., `HelloCloudFunction`) and select **Python 3.12** as the runtime.
4. Click **Create function**.
5. In the **Code source** editor, inspect or update the default handler:
   ```python
   import json

   def lambda_handler(event, context):
       return {
           'statusCode': 200,
           'body': json.dumps('Hello from AWS Lambda!')
       }
   ```
6. Click **Deploy**, then click **Test**, configure a test event name, and click **Test** again to verify the `200` status code response and execution logs.

## 4. Amazon EC2 vs. AWS Lambda Comparison

| Feature | Amazon EC2 | AWS Lambda |
| :--- | :--- | :--- |
| **Compute Model** | Virtual Machines (IaaS) | Serverless Functions (FaaS) |
| **Server Management** | User manages OS, patches, runtime, and scaling | Fully managed by AWS |
| **Execution Duration** | Continuous (24/7 or scheduled) | Short-lived (up to 15 minutes max) |
| **Scaling** | Manual or configured via Auto Scaling Groups | Automatic, instant per-event concurrency |
| **Billing Model** | Per second/hour while instance is running | Per request + compute duration (ms) |
| **Best Use Cases** | Long-running web apps, custom OS/kernel needs, legacy apps | APIs, event processing, file triggers, scheduled tasks |