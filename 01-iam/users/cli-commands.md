# IAM Users - CLI Commands

## 1️⃣ One-Line Overview

We will **automate IAM user creation and management using AWS CLI commands**.

---

## 2️⃣ CLI Commands Reference

### Create IAM User

```bash
aws iam create-user --user-name lab-user-cli
```

**What it does**: Creates a new IAM user in the AWS account.

**Output Example**:
```json
{
    "User": {
        "Path": "/",
        "UserName": "lab-user-cli",
        "UserId": "AIDACKCEVSQ6C2EXAMPLE",
        "Arn": "arn:aws:iam::123456789012:user/lab-user-cli",
        "CreateDate": "2024-01-15T10:30:00Z"
    }
}
```

---

### Attach Policy to User

```bash
aws iam attach-user-policy \
--user-name lab-user-cli \
--policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

**What it does**: Attaches the AdministratorAccess policy to the user, granting full permissions.

**Common Policy ARNs**:
- `arn:aws:iam::aws:policy/AdministratorAccess` - Full admin access
- `arn:aws:iam::aws:policy/ReadOnlyAccess` - Read-only access
- `arn:aws:iam::aws:policy/PowerUserAccess` - Full access except IAM/Users

---

### Create Login Profile (Password)

```bash
aws iam create-login-profile \
--user-name lab-user-cli \
--password TempPassword123! \
--password-reset-required
```

**What it does**: Creates a password for console access.

**Important**: Use `--password-reset-required` to force password change on first login.

---

### List Users

```bash
aws iam list-users
```

**Output Example**:
```json
{
    "Users": [
        {
            "Path": "/",
            "UserName": "lab-user-cli",
            "UserId": "AIDACKCEVSQ6C2EXAMPLE",
            "Arn": "arn:aws:iam::123456789012:user/lab-user-cli",
            "CreateDate": "2024-01-15T10:30:00Z"
        }
    ]
}
```

---

### Get User Information

```bash
aws iam get-user --user-name lab-user-cli
```

---

### List Attached User Policies

```bash
aws iam list-attached-user-policies --user-name lab-user-cli
```

---

### Detach Policy from User

```bash
aws iam detach-user-policy \
--user-name lab-user-cli \
--policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

---

### Delete Login Profile

```bash
aws iam delete-login-profile --user-name lab-user-cli
```

---

### Delete User

```bash
aws iam delete-user --user-name lab-user-cli
```

**⚠️ Warning**: This permanently deletes the user and cannot be undone.

---

## 3️⃣ Advanced CLI Operations

### Create Access Keys

```bash
aws iam create-access-key --user-name lab-user-cli
```

**Output Example**:
```json
{
    "AccessKey": {
        "UserName": "lab-user-cli",
        "AccessKeyId": "AKIAIOSFODNN7EXAMPLE",
        "Status": "Active",
        "SecretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
        "CreateDate": "2024-01-15T10:35:00Z"
    }
}
```

---

### List Access Keys

```bash
aws iam list-access-keys --user-name lab-user-cli
```

---

### Delete Access Key

```bash
aws iam delete-access-key \
--user-name lab-user-cli \
--access-key-id AKIAIOSFODNN7EXAMPLE
```

---

## 4️⃣ Script Examples

### Complete User Creation Script

```bash
#!/bin/bash

USER_NAME="developer-user"
POLICY_ARN="arn:aws:iam::aws:policy/PowerUserAccess"

# Create user
echo "Creating user: $USER_NAME"
aws iam create-user --user-name $USER_NAME

# Attach policy
echo "Attaching policy: $POLICY_ARN"
aws iam attach-user-policy \
    --user-name $USER_NAME \
    --policy-arn $POLICY_ARN

# Create access keys
echo "Creating access keys..."
aws iam create-access-key --user-name $USER_NAME

echo "User $USER_NAME created successfully!"
```

---

### User Cleanup Script

```bash
#!/bin/bash

USER_NAME="lab-user-cli"

# Detach all policies
echo "Detaching policies..."
aws iam list-attached-user-policies --user-name $USER_NAME \
    --query 'AttachedPolicies[*].PolicyArn' \
    --output text | while read policy; do
    aws iam detach-user-policy \
        --user-name $USER_NAME \
        --policy-arn "$policy"
done

# Delete access keys
echo "Deleting access keys..."
aws iam list-access-keys --user-name $USER_NAME \
    --query 'AccessKeyMetadata[*].AccessKeyId' \
    --output text | while read key_id; do
    aws iam delete-access-key \
        --user-name $USER_NAME \
        --access-key-id "$key_id"
done

# Delete login profile
echo "Deleting login profile..."
aws iam delete-login-profile --user-name $USER_NAME 2>/dev/null || true

# Delete user
echo "Deleting user..."
aws iam delete-user --user-name $USER_NAME

echo "User $USER_NAME cleaned up successfully!"
```

---

## 5️⃣ Best Practices

1. **Never hardcode credentials** in scripts
2. **Use AWS profiles** for different environments
3. **Rotate access keys regularly**
4. **Use MFA for sensitive operations**
5. **Apply least privilege principle**

---

## 6️⃣ Troubleshooting

### Common Errors

**"User already exists"**
```bash
aws iam get-user --user-name lab-user-cli
```

**"Policy not found"**
```bash
aws iam list-policies --scope AWS --query 'Policies[?contains(PolicyName, `Admin`)]'
```

**"Access denied"**
- Check your own IAM permissions
- Ensure you have `iam:*` permissions

---

## 7️⃣ Next Steps

- Practice with different policy types
- Learn about IAM groups for user management
- Explore IAM roles for service-to-service authentication
- Study IAM policy evaluation logic

---

**Related Topics**: [IAM Deep Dive](./deep-dive.md) | [IAM Roles](../roles/) | [IAM Policies](../policies/)
