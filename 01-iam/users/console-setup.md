# IAM Users - Console Setup

## 1️⃣ One-Line Overview

We will **create an IAM user, assign permissions, and test access using Console and CLI**.

---

## 2️⃣ Steps (Console Practice — No Explanation)

**Step 1** — Login to AWS Console as **Root User**

**Step 2** — Search **IAM** in the AWS services search bar

**Step 3** — Open **IAM Dashboard**

**Step 4** — Click **Users** in the left menu

**Step 5** — Click **Create User**

**Step 6** — Enter username: `lab-user`

**Step 7** — Select **Provide user access to AWS Management Console**

**Step 8** — Choose **Custom password**

**Step 9** — Click **Next**

**Step 10** — Select **Attach policies directly**

**Step 11** — Choose policy **AdministratorAccess**

**Step 12** — Click **Next → Create User**

**Step 13** — Copy the **login URL**

**Step 14** — Sign out from root account

**Step 15** — Login using the new IAM user

---

## 3️⃣ What Actually Happened Internally (Deep)

When you created the user:

1. AWS created a **new identity object inside the IAM service**.
2. IAM stored the identity with:
   - User ID
   - ARN
   - Credentials metadata.
3. AWS generated a **principal entity**.

Example ARN format:

```
arn:aws:iam::ACCOUNT_ID:user/lab-user
```

4. The **AdministratorAccess policy** was attached.

Policies are JSON documents that define permissions and actions allowed on AWS resources. ([AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com))

Example simplified policy structure:

```
{
 "Effect": "Allow",
 "Action": "*",
 "Resource": "*"
}
```

5. When the user signs in:

AWS performs **two security checks**

**Authentication**

→ verifying identity.

**Authorization**

→ checking permissions against policies.

IAM is the service responsible for **controlling who can access AWS resources and what actions they can perform**. ([AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html?utm_source=chatgpt.com))

---

## 4️⃣ CLI Reproduction

Now reproduce the user creation using CLI.

### Step 1 — Create IAM User

```bash
aws iam create-user --user-name lab-user-cli
```

This command creates a new IAM user in the AWS account. ([AWS Documentation](https://docs.aws.amazon.com/cli/latest/reference/iam/create-user.html?utm_source=chatgpt.com))

---

### Step 2 — Attach Admin Policy

```
aws iam attach-user-policy \
--user-name lab-user-cli \
--policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

---

### Step 3 — Create Login Password

```
aws iam create-login-profile \
--user-name lab-user-cli \
--password TempPassword123!
```

---

### Step 4 — Verify User

```
aws iam list-users
```

---

## 5️⃣ Service Deep Dive

Service: **AWS IAM (Identity and Access Management)**

Purpose:

Control **authentication and authorization** across AWS.

IAM manages:

- Users
- Groups
- Roles
- Policies
- Access Keys
- MFA devices

IAM acts as the **central security layer of AWS infrastructure**. ([AWS Documentation](https://docs.aws.amazon.com/cli/latest/reference/iam/?utm_source=chatgpt.com))

---

### IAM Core Components

**Users**: Human identities.

**Groups**: Collection of users.

**Roles**: Temporary identities used by services.

**Policies**: Permission documents written in JSON.

**Credentials**: Passwords or access keys.

---

## 6️⃣ Use Cases

IAM is used for:

1. Creating **admin users**
2. Granting developers access to services
3. Allowing EC2 instances to access S3
4. Secure cross-account access
5. Controlling API access
6. Enforcing least-privilege permissions

Example:

Developer role → access S3 but not billing.

---

## 7️⃣ Advanced Information / Assets

### IAM Global Service

IAM is **global**, not region-based.

Once created, users exist across all regions.

---

### Security Best Practices

Never use **root user daily**.

Always:

- Create IAM admin user
- Enable MFA
- Apply least privilege

---

### IAM Limits

Default limits:

Users per account = **5000**

Groups per account = **300**

---

### Pricing

IAM is **completely free**.

You only pay for the AWS services the users access.

---

## Your Next Move

Before we continue, do the **Console steps** first.

After that tell me:

- ✅ Done
- ❌ Error (tell me where)

Then we will continue with the **next IAM practice**, which will reveal **one of the most important IAM mechanics engineers must understand**:

**IAM Roles vs IAM Users** (very critical for cloud jobs).
