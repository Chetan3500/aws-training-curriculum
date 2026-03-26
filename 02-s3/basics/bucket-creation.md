# S3 Basics - Bucket Creation

## 1️⃣ One-Line Overview

We will **create an S3 bucket, upload a file, and access it using Console and CLI**.

---

## 2️⃣ Steps (Console Practice — No Explanation)

**Step 1** — Open **S3 Console**

**Step 2** — Click **Create Bucket**

**Step 3** — Bucket name: `lab-s3-practice-<unique>`

**Step 4** — Select region (keep default)

**Step 5** — Leave **Block Public Access ON**

**Step 6** — Keep default encryption

**Step 7** — Click **Create Bucket**

---

### Upload Object

**Step 8** — Open the bucket

**Step 9** — Click **Upload**

**Step 10** — Select any small file from your system

**Step 11** — Click **Upload**

---

### Verify Object

**Step 12** — Open the uploaded file

**Step 13** — Copy **Object URL**

---

## 3️⃣ What Actually Happened Internally (Deep)

When you created bucket:

1. AWS created a **globally unique container** in S3 service.
2. Buckets exist in a **region**, but the namespace for bucket names is **global across AWS**.

Example bucket ARN:

```
arn:aws:s3:::lab-s3-practice
```

3. When you uploaded the file:

AWS stored it as an **object**.

S3 object structure:

```
Bucket
 └── Object
       ├── Key (filename)
       ├── Data
       └── Metadata
```

Example object key:

```
example.txt
```

4. S3 internally stores objects in **multiple availability zones**, automatically replicating data for durability.

S3 provides **99.999999999% durability (11 nines)** by replicating data across multiple facilities within a region.

5. Because **Block Public Access** was enabled: AWS automatically denied public requests.

---

## 4️⃣ CLI Reproduction

### Step 1 — Create Bucket

```bash
aws s3 mb s3://lab-s3-cli-practice-unique
```

**Note**: Bucket names must be globally unique across all AWS accounts.

---

### Step 2 — Upload File

```bash
aws s3 cp example.txt s3://lab-s3-cli-practice-unique/
```

---

### Step 3 — List Objects

```bash
aws s3 ls s3://lab-s3-cli-practice-unique
```

---

### Step 4 — Download Object

```bash
aws s3 cp s3://lab-s3-cli-practice-unique/example.txt .
```

---

## 5️⃣ Service Deep Dive

Amazon S3 is **AWS's object storage service** designed for storing large amounts of unstructured data.

Data in S3 is organized into:

- **Buckets** → containers for data
- **Objects** → files stored inside buckets

Each object has:

- **key** (name)
- **value** (data)
- **metadata**

S3 supports:

- unlimited objects
- objects up to **5 TB**

---

### Storage Classes

S3 offers different storage tiers:

- **Standard** → frequently accessed data
- **Standard-IA** → infrequent access
- **One Zone-IA** → cheaper, single AZ
- **Glacier** → archival storage
- **Deep Archive** → very low cost long-term storage

---

### Bucket Configuration Options

#### Versioning
```bash
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled
```

#### Encryption
```bash
aws s3api put-bucket-encryption \
  --bucket my-bucket \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

#### Lifecycle Rules
```json
{
  "Rules": [
    {
      "ID": "TransitionRule",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

---

## 6️⃣ Use Cases

S3 is used for:

- Static website hosting
- Application asset storage
- Backup and recovery
- Data lakes
- Log storage
- Machine learning datasets

Examples:

- storing images for web apps
- storing application backups
- hosting static websites

---

## 7️⃣ Advanced Information / Assets

### S3 Consistency Model

S3 provides **strong read-after-write consistency**.

Meaning:

After uploading an object, any read request will immediately return the latest version.

---

### Versioning

S3 can keep **multiple versions of an object**.

Useful for:

- rollback
- accidental deletion protection

---

### Lifecycle Policies

You can automatically move objects:

```
S3 Standard
↓
S3 IA
↓
Glacier
↓
Delete
```

This helps reduce storage cost.

---

### Access Control Options

S3 supports several access models:

- IAM policies
- Bucket policies
- Access Control Lists (ACL)

Best practice:

Use **IAM policies or bucket policies**.

---

### Pricing Model

S3 cost depends on:

- Storage size (GB/month)
- Number of requests
- Data transfer

Example charges:

- PUT request
- GET request
- Data transfer out

---

## Advanced CLI Commands

### Sync Local Directory to S3

```bash
aws s3 sync ./local-folder s3://my-bucket/remote-folder --delete
```

### Copy Between Buckets

```bash
aws s3 cp s3://source-bucket/file.txt s3://destination-bucket/file.txt
```

### Set Object Metadata

```bash
aws s3api put-object \
  --bucket my-bucket \
  --key file.txt \
  --body file.txt \
  --metadata Content-Type=text/plain
```

### Delete Multiple Objects

```bash
aws s3 rm s3://my-bucket/ --recursive --exclude "*" --include "*.tmp"
```

---

## Monitoring & Auditing

### Enable Logging

```bash
aws s3api put-bucket-logging \
  --bucket my-bucket \
  --bucket-logging-status '{"LoggingEnabled":{"TargetBucket":"log-bucket","TargetPrefix":"access-logs/"}}'
```

### CloudWatch Metrics

- BucketSizeBytes
- NumberOfObjects
- AllRequests
- GetRequests
- PutRequests

---

## Security Best Practices

1. **Enable Block Public Access** by default
2. **Use bucket policies** for fine-grained access
3. **Enable versioning** for important data
4. **Configure lifecycle policies** for cost optimization
5. **Use encryption** for sensitive data
6. **Monitor access** with CloudTrail

---

**Related Topics**: [Object Operations](./object-operations.md) | [CLI Commands](./cli-commands.md) | [Static Website Hosting](../static-websites/)
