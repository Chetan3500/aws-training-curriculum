# IAM Users - Deep Dive

## 1️⃣ One-Line Overview

We will **explore the internal mechanics of IAM users, authentication, and authorization in AWS**.

---

## 2️⃣ IAM User Architecture

### User Identity Creation

When you create an IAM user, AWS performs several operations:

#### 1. Identity Object Creation
```json
{
  "User": {
    "Path": "/",
    "UserName": "lab-user",
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Arn": "arn:aws:iam::123456789012:user/lab-user",
    "CreateDate": "2024-01-15T10:30:00Z"
  }
}
```

#### 2. Internal Storage Components
- **User ID**: Unique identifier within AWS
- **ARN**: Amazon Resource Name for global identification
- **Path**: Hierarchical organization (optional)
- **Metadata**: Creation date, last activity, etc.

#### 3. Principal Entity Generation
AWS creates a **principal** that can make requests to AWS services.

---

## 3️⃣ Authentication Flow

### Console Authentication

```
1. User enters credentials
   ↓
2. IAM validates username/password
   ↓
3. AWS STS generates temporary session token
   ↓
4. Console receives session credentials
   ↓
5. User can access AWS Management Console
```

### API Authentication

```
1. Application signs request with access keys
   ↓
2. AWS verifies signature using stored credentials
   ↓
3. IAM checks user permissions
   ↓
4. API request is processed or denied
```

---

## 4️⃣ Authorization Mechanism

### Policy Evaluation Logic

AWS follows a strict order when evaluating permissions:

#### 1️⃣ Explicit Deny (Highest Priority)
```json
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "*"
}
```

#### 2️⃣ Explicit Allow
```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "*"
}
```

#### 3️⃣ Implicit Deny (Default)
If no policy allows the action, it's denied by default.

### Policy Combination Logic

When multiple policies apply to a user:

```mermaid
graph TD
    A[Request] --> B{Any Explicit Deny?}
    B -->|Yes| C[DENY]
    B -->|No| D{Any Explicit Allow?}
    D -->|Yes| E[ALLOW]
    D -->|No| F[IMPLICIT DENY]
```

---

## 5️⃣ Credential Types

### Password-Based Authentication
- **Purpose**: Console access
- **Storage**: Encrypted in IAM
- **Rotation**: Manual or automatic policies
- **MFA**: Can be enforced

### Access Key Authentication
- **Purpose**: Programmatic access (CLI, SDK)
- **Components**: Access Key ID + Secret Access Key
- **Storage**: User-managed
- **Rotation**: Recommended every 90 days

### Session Tokens
- **Purpose**: Temporary elevated access
- **Duration**: Configurable (15 min - 12 hours)
- **Generation**: AWS STS
- **Use Case**: Cross-account access, federation

---

## 6️⃣ Security Boundaries

### Account-Level Isolation
```
Account A (123456789012)
├── Users can only access Account A resources
├── Policies apply within Account A only
└── Cross-account requires explicit roles

Account B (987654321098)
├── Complete isolation from Account A
├── Separate users and policies
└── Independent billing and quotas
```

### Service Control Policies (SCP)
For organizations using AWS Organizations:
- Apply restrictions across multiple accounts
- Override individual IAM permissions
- Provide guardrails for compliance

---

## 7️⃣ Performance & Scaling

### IAM Global Distribution
- **Replication**: User data replicated globally
- **Latency**: Authentication typically < 100ms
- **Consistency**: Strong consistency for user operations
- **Availability**: 99.99% SLA

### Throttling Limits
```
Authentication requests: 1000/second
Policy evaluations: 1000/second
User creation: 5/second (burst 10)
```

### Caching Mechanisms
- **Policy Cache**: 5-minute TTL for permission checks
- **Credential Cache**: Session tokens cached in memory
- **DNS Caching**: IAM endpoints cached at client level

---

## 8️⃣ Advanced Concepts

### Identity Federation
```
External Identity Provider (SAML/OIDC)
    ↓
AWS STS AssumeRoleWithWebIdentity
    ↓
Temporary AWS Credentials
    ↓
AWS Services Access
```

### Instance Profiles
```
EC2 Instance
    ↓
Instance Metadata Service (169.254.169.254)
    ↓
IAM Role Credentials
    ↓
AWS Service Access
```

### Service-Linked Roles
- **Created By**: AWS services automatically
- **Purpose**: Service-to-service communication
- **Management**: AWS-managed permissions
- **Examples**: EC2 for SSM, RDS for S3 backup

---

## 9️⃣ Monitoring & Auditing

### CloudTrail Integration
```json
{
  "eventSource": "iam.amazonaws.com",
  "eventName": "CreateUser",
  "userIdentity": {
    "type": "IAMUser",
    "userName": "admin-user"
  },
  "requestParameters": {
    "userName": "new-user"
  }
}
```

### Access Analyzer
- **Purpose**: Identify unintended resource access
- **Scope**: Cross-account and public access
- **Automation**: Continuous monitoring
- **Alerts**: SNS notifications for findings

---

## 🔟 Best Practices Deep Dive

### Principle of Least Privilege
```json
// ❌ Too permissive
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}

// ✅ Specific permissions
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::my-app-bucket/*"
}
```

### Credential Management
1. **Never hardcode credentials** in code
2. **Use IAM roles** for AWS services
3. **Rotate access keys** regularly
4. **Enable MFA** for all human users
5. **Monitor CloudTrail** for suspicious activity

### Organizational Structure
```
/
├── developers/
│   ├── frontend-dev/
│   ├── backend-dev/
│   └── devops/
├── applications/
│   ├── web-app/
│   └── api-service/
└── roles/
    ├── readonly/
    └── admin/
```

---

## 📊 Metrics & KPIs

### Security Metrics
- **Users without MFA**: Monitor and enforce
- **Old access keys**: Rotate > 90 days
- **Over-privileged users**: Review policies
- **Failed login attempts**: Detect brute force

### Operational Metrics
- **User creation rate**: Track growth
- **Policy changes**: Monitor for drift
- **Cross-account access**: Audit regularly
- **Service-linked roles**: Ensure proper cleanup

---

**Related Topics**: [Console Setup](./console-setup.md) | [CLI Commands](./cli-commands.md) | [IAM Roles](../roles/)
