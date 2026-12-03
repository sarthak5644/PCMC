# Introduction to AWS Identity and Access Management (IAM)

## 1. What is AWS IAM?

**AWS Identity and Access Management (IAM)** is a foundational web service that helps you securely control access to AWS resources. With IAM, you can centrally manage **who** is authenticated (signed in) and **authorized** (has permissions) to use specific AWS services and resources.

* **Global Service:** IAM is a global service (not tied to a specific AWS Region). Any users, groups, roles, or policies you create apply across all AWS Regions.
* **No Additional Cost:** AWS IAM is offered at no extra charge; you only pay for the underlying AWS services your users consume.

---

## 2. Core Components of AWS IAM

### A. Root User
* Created automatically when you first open an AWS account.
* Has unrestricted access to all AWS services, resources, and billing settings.
* **Best Practice:** Lock away the root user credentials, enable Multi-Factor Authentication (MFA), and never use the root user for everyday administrative or development tasks.

### B. IAM Users
* Represents a specific person or application that interacts with AWS.
* Consists of a unique name and credentials:
  * **Console Password:** For signing into the AWS Management Console.
  * **Access Keys (Access Key ID & Secret Access Key):** For programmatic access via the AWS CLI, SDKs, or APIs.
* By default, a brand-new IAM user has **zero permissions** (implicit deny).

### C. IAM Groups
* A collection of IAM users.
* Makes it easier to manage permissions for multiple users with similar job functions (e.g., `Developers`, `SysAdmins`, `SecurityAuditors`).
* **Rules:**
  * Groups can contain many users, and a user can belong to multiple groups (up to 10).
  * Groups **cannot** be nested inside other groups.

### D. IAM Roles
* An IAM identity with specific permissions that is **not** uniquely associated with one person.
* Instead of long-term passwords or access keys, roles provide **temporary security credentials** via the AWS Security Token Service (STS).
* **Common Use Cases:**
  * Granting an Amazon EC2 instance permission to read/write files in an Amazon S3 bucket.
  * Allowing AWS Lambda functions to write logs to Amazon CloudWatch.
  * Cross-account access and federated user sign-in (SSO).

### E. IAM Policies
* JSON documents that explicitly define permissions—specifying **what actions** are allowed or denied on **which AWS resources**, and under **what conditions**.
* **Types of Policies:**
  1. **AWS Managed Policies:** Created and maintained by AWS (e.g., `AdministratorAccess`, `ReadOnlyAccess`).
  2. **Customer Managed Policies:** Created and maintained by you for granular control.
  3. **Inline Policies:** Embedded directly into a single user, group, or role.

---

## 3. Anatomy of an IAM Policy (JSON)

Every IAM policy consists of one or more **Statements** containing five key elements:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnlyInSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-company-audit-logs",
        "arn:aws:s3:::my-company-audit-logs/*"
      ],
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

* **`Version`:** Specifies the policy language syntax version (`2012-10-17` is the current standard).
* **`Sid` (Statement ID):** Optional human-readable identifier for the statement.
* **`Effect`:** Either `Allow` or `Deny`. *(Note: An explicit `Deny` always overrides any `Allow`.)*
* **`Action`:** The specific API operations allowed or denied (e.g., `ec2:StartInstances`, `s3:PutObject`).
* **`Resource`:** The target AWS objects identified by their **Amazon Resource Name (ARN)**.
* **`Condition`:** Optional rules specifying when the policy takes effect (e.g., requiring MFA, restricting by source IP address, or enforcing HTTPS).

---

## 4. How IAM Evaluates Requests

When a request is made to AWS, IAM evaluates all applicable policies using the following logic:

1. **Default Deny:** By default, all requests are implicitly denied.
2. **Explicit Deny Check:** If *any* applicable policy contains an explicit `Deny`, the request is immediately rejected.
3. **Explicit Allow Check:** If there is no explicit `Deny` and at least one policy contains an explicit `Allow`, the request succeeds.
4. **Fallback:** Otherwise, the request falls back to the default implicit deny.

---

## 5. Step-by-Step Hands-On: Creating an IAM Group & User

1. **Sign In to the AWS Console:**
   * Open the AWS Management Console and search for **IAM** in the top search bar.
2. **Create an IAM Group:**
   * In the left navigation pane, click **User groups** $\rightarrow$ **Create group**.
   * Enter a group name (e.g., `ReadOnlyAuditors`).
   * Under *Attach permissions policies*, search for and select `ReadOnlyAccess`.
   * Click **Create group**.
3. **Create an IAM User:**
   * In the left pane, click **Users** $\rightarrow$ **Create user**.
   * Enter a username (e.g., `auditor-01`) and check **Provide user access to the AWS Management Console**.
   * Choose **I want to create an IAM user**, set a custom or autogenerated password, and click **Next**.
4. **Assign User to Group:**
   * Select the `ReadOnlyAuditors` group created in Step 2 and click **Next**.
5. **Review & Download Credentials:**
   * Review the summary, click **Create user**, and download the `.csv` credentials file or copy the console sign-in URL.

---

## 6. IAM Security Best Practices

* **Enforce Multi-Factor Authentication (MFA):** Enable MFA on the root account and all privileged IAM users.
* **Follow the Principle of Least Privilege:** Grant only the minimum permissions required to perform a task—avoid assigning `AdministratorAccess` broadly.
* **Use IAM Roles Instead of Long-Term Keys:** Never hardcode AWS Access Keys inside source code or EC2 instances; attach IAM Roles instead.
* **Rotate Credentials Regularly:** Periodically rotate passwords and access keys, and remove unused users or stale credentials using the **IAM Credential Report**.
* **Use IAM Access Analyzer:** Continuously audit resources to detect unintended public or cross-account access.