# IAM Roles - EC2 S3 Access

## 1️⃣ One-Line Overview

We will **create an IAM Role and allow an EC2 instance to access S3 without storing credentials**.

---

## 2️⃣ Steps (Console Practice — No Explanation)

**Step 1** — Open **IAM Console**

**Step 2** — Click **Roles**

**Step 3** — Click **Create Role**

**Step 4** — Select **AWS Service**

**Step 5** — Choose **EC2**

**Step 6** — Click **Next**

**Step 7** — Search policy **AmazonS3ReadOnlyAccess**

**Step 8** — Select the policy

**Step 9** — Click **Next**

**Step 10** — Role name: `EC2-S3-ReadRole`

**Step 11** — Click **Create Role**

---

### Attach Role to EC2

**Step 12** — Open **EC2 Console**

**Step 13** — Click **Instances**

**Step 14** — Select an existing instance (or launch one if none exists)

**Step 15** — Click **Actions → Security → Modify IAM Role**

**Step 16** — Select **EC2-S3-ReadRole`

**Step 17** — Click **Update IAM Role**

---

## 3️⃣ What Actually Happened Internally (Deep)

When you created the role:

AWS created a **temporary identity mechanism**.

Unlike IAM users:

- Roles **do not have passwords**
- Roles **do not have access keys**

Instead, AWS uses **temporary credentials** generated through the **Security Token Service (STS)**.

How it works internally:

1. EC2 instance requests credentials from **Instance Metadata Service**.
2. AWS verifies the **attached IAM role**.
3. AWS STS generates **temporary credentials**.
4. These credentials include:
   - Access Key
   - Secret Key
   - Session Token

Example credential format:

```json
{
 "AccessKeyId": "ASIAxxxx",
 "SecretAccessKey": "xxxxx",
 "Token": "xxxxx",
 "Expiration": "timestamp"
}
```

Temporary credentials automatically **expire and refresh**, making them safer than static credentials.

IAM roles allow AWS services to **securely access other AWS services without embedding credentials in code**.

---

## 4️⃣ CLI Reproduction

### Step 1 — Create Role

```bash
aws iam create-role \
--role-name EC2-S3-ReadRole-cli \
--assume-role-policy-document file://trust-policy.json
```

Example trust policy:

```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
   "Effect": "Allow",
   "Principal": {"Service": "ec2.amazonaws.com"},
   "Action": "sts:AssumeRole"
  }
 ]
}
```

---

### Step 2 — Attach S3 Policy

```bash
aws iam attach-role-policy \
--role-name EC2-S3-ReadRole-cli \
--policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

---

### Step 3 — Create Instance Profile

```bash
aws iam create-instance-profile \
--instance-profile-name EC2-S3-Profile
```

---

### Step 4 — Add Role to Profile

```bash
aws iam add-role-to-instance-profile \
--instance-profile-name EC2-S3-Profile \
--role-name EC2-S3-ReadRole-cli
```

---

### Step 5 — Launch EC2 with Role

```bash
aws ec2 run-instances \
--image-id ami-12345678 \
--instance-type t2.micro \
--iam-instance-profile Name=EC2-S3-Profile \
--key-name my-key-pair
```

---

## 5️⃣ Service Deep Dive

IAM Roles are **temporary identities used by AWS services or external identities to access resources**.

Main components:

**Trust Policy**

→ Who can assume the role.

**Permission Policy**

→ What actions the role can perform.

**Session Credentials**

→ Temporary access tokens.

---

### Role Assumption Flow

```
Service (EC2/Lambda/etc)

↓

STS generates temporary credentials

↓

Service uses credentials to access AWS resources
```

---

## 6️⃣ Use Cases

IAM roles are used for:

- EC2 accessing S3
- Lambda accessing DynamoDB
- ECS containers accessing SQS
- Cross-account access
- Federated login (Google / Azure AD)

Example:

- EC2 server reading files from S3 bucket.

---

## 7️⃣ Advanced Information / Assets

### Role vs User

**IAM User**

- Permanent credentials
- For humans or long-term automation

**IAM Role**

- Temporary credentials
- Used by AWS services

---

### Role Duration

Default credential lifetime:

**1 hour**

Maximum:

**12 hours**

---

### Instance Metadata Service (IMDS)

EC2 retrieves credentials via:

```
http://169.254.169.254
```

This internal endpoint provides **temporary IAM credentials**.

---

### Security Advantage

Roles eliminate:

❌ Hard-coded credentials

❌ Secret key leaks

❌ Long-term keys

---

## Testing the Role

### From EC2 Instance

```bash
# Test S3 access
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Get temporary credentials
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/EC2-S3-ReadRole

# List S3 buckets
aws s3 ls
```

### Expected Output

```json
{
  "Code" : "Success",
  "LastUpdated" : "2024-01-15T12:00:00Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "ASIA...",
  "SecretAccessKey" : "...",
  "Token" : "...",
  "Expiration" : "2024-01-15T13:00:00Z"
}
```

---

## Troubleshooting

### Common Issues

**"Unable to locate credentials"**
- Check if IAM role is properly attached
- Verify instance metadata service is accessible
- Ensure role has correct permissions

**"Access Denied"**
- Verify S3 bucket permissions
- Check role policy attachments
- Review trust policy configuration

**"Role not found"**
- Ensure role exists in same account
- Check role name spelling
- Verify region settings

---

## Best Practices

1. **Use specific permissions** instead of wildcards
2. **Rotate roles regularly** for security
3. **Monitor role usage** with CloudTrail
4. **Apply least privilege** principle
5. **Use condition keys** for fine-grained control

---

**Related Topics**: [CLI Automation](./cli-automation.md) | [Security Best Practices](./security-best-practices.md) | [IAM Users](../users/)
