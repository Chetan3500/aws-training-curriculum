# IAM Roles - CLI Automation

## 1️⃣ One-Line Overview

We will **automate IAM role creation, management, and deployment using AWS CLI and scripting**.

---

## 2️⃣ CLI Commands for Role Management

### Create Trust Policy File

```bash
cat > trust-policy.json << EOF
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
EOF
```

---

### Create IAM Role

```bash
aws iam create-role \
  --role-name EC2-S3-ReadRole-cli \
  --assume-role-policy-document file://trust-policy.json \
  --description "Role for EC2 instances to read S3 buckets"
```

---

### Attach Policy to Role

```bash
aws iam attach-role-policy \
  --role-name EC2-S3-ReadRole-cli \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

---

### Create Instance Profile

```bash
aws iam create-instance-profile \
  --instance-profile-name EC2-S3-Profile
```

---

### Add Role to Instance Profile

```bash
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2-S3-Profile \
  --role-name EC2-S3-ReadRole-cli
```

---

## 3️⃣ Automation Scripts

### Complete Role Setup Script

```bash
#!/bin/bash

set -e

ROLE_NAME="EC2-S3-ReadRole"
INSTANCE_PROFILE="EC2-S3-Profile"
POLICY_ARN="arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"

echo "Creating IAM role: $ROLE_NAME"

# Create trust policy
cat > trust-policy.json << EOF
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
EOF

# Create role
aws iam create-role \
  --role-name "$ROLE_NAME" \
  --assume-role-policy-document file://trust-policy.json \
  --description "Role for EC2 instances to access S3"

# Attach policy
echo "Attaching policy: $POLICY_ARN"
aws iam attach-role-policy \
  --role-name "$ROLE_NAME" \
  --policy-arn "$POLICY_ARN"

# Create instance profile
echo "Creating instance profile: $INSTANCE_PROFILE"
aws iam create-instance-profile \
  --instance-profile-name "$INSTANCE_PROFILE"

# Add role to instance profile
echo "Adding role to instance profile"
aws iam add-role-to-instance-profile \
  --instance-profile-name "$INSTANCE_PROFILE" \
  --role-name "$ROLE_NAME"

# Clean up
rm trust-policy.json

echo "Role setup complete!"
echo "Role ARN: $(aws iam get-role --role-name $ROLE_NAME --query 'Role.Arn' --output text)"
```

---

### Role Cleanup Script

```bash
#!/bin/bash

set -e

ROLE_NAME="EC2-S3-ReadRole"
INSTANCE_PROFILE="EC2-S3-Profile"

echo "Cleaning up role: $ROLE_NAME"

# Remove role from instance profile
aws iam remove-role-from-instance-profile \
  --instance-profile-name "$INSTANCE_PROFILE" \
  --role-name "$ROLE_NAME" || true

# Delete instance profile
aws iam delete-instance-profile \
  --instance-profile-name "$INSTANCE_PROFILE" || true

# List attached policies
POLICIES=$(aws iam list-attached-role-policies \
  --role-name "$ROLE_NAME" \
  --query 'AttachedPolicies[*].PolicyArn' \
  --output text)

# Detach policies
for policy in $POLICIES; do
  echo "Detaching policy: $policy"
  aws iam detach-role-policy \
    --role-name "$ROLE_NAME" \
    --policy-arn "$policy"
done

# Delete role
aws iam delete-role \
  --role-name "$ROLE_NAME" || true

echo "Cleanup complete!"
```

---

## 4️⃣ Advanced Role Management

### Create Custom Policy

```bash
cat > s3-limited-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ]
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name S3LimitedAccess \
  --policy-document file://s3-limited-policy.json
```

---

### Cross-Account Role

```bash
cat > cross-account-trust.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::ACCOUNT_ID:root"},
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {"sts:ExternalId": "unique-external-id"}
      }
    }
  ]
}
EOF
```

---

### Role with Conditions

```bash
cat > time-based-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {"aws:CurrentTime": "2024-01-01T00:00:00Z"},
        "DateLessThan": {"aws:CurrentTime": "2024-12-31T23:59:59Z"}
      }
    }
  ]
}
EOF
```

---

## 5️⃣ Monitoring and Validation

### Test Role Assumption

```bash
aws sts assume-role \
  --role-arn "arn:aws:iam::123456789012:role/EC2-S3-ReadRole" \
  --role-session-name "test-session"
```

---

### List Roles

```bash
aws iam list-roles \
  --query 'Roles[?contains(RoleName, `EC2`)].{Name:RoleName,ARN:Arn,CreateDate:CreateDate}'
```

---

### Get Role Information

```bash
aws iam get-role \
  --role-name EC2-S3-ReadRole \
  --query 'Role.{Name:RoleName,ARN:Arn,Description:Description,LastUsed:RoleLastUsed}'
```

---

### List Attached Policies

```bash
aws iam list-attached-role-policies \
  --role-name EC2-S3-ReadRole \
  --query 'AttachedPolicies[*].{PolicyName:PolicyName,ARN:PolicyArn}'
```

---

## 6️⃣ Integration with EC2

### Launch EC2 with Role

```bash
aws ec2 run-instances \
  --image-id ami-12345678 \
  --instance-type t2.micro \
  --iam-instance-profile Name=EC2-S3-Profile \
  --key-name my-key-pair \
  --security-group-ids sg-12345678 \
  --subnet-id subnet-12345678 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=TestInstance}]'
```

---

### Update Existing EC2 Instance Role

```bash
aws ec2 associate-iam-instance-profile \
  --iam-instance-profile Name=EC2-S3-Profile \
  --instance-id i-1234567890abcdef0
```

---

### Test Role from EC2

```bash
# SSH into EC2 instance
ssh -i my-key-pair.pem ec2-user@INSTANCE_IP

# Test S3 access
aws s3 ls
aws s3 cp s3://my-bucket/test.txt .
```

---

## 7️⃣ Best Practices

### Principle of Least Privilege

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::specific-bucket/specific-path/*"
    }
  ]
}
```

---

### Use External IDs for Cross-Account

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::ACCOUNT:root"},
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {"sts:ExternalId": "unique-random-string"}
      }
    }
  ]
}
```

---

### Rotate Roles Regularly

```bash
# Script to check old roles
aws iam list-roles \
  --query 'Roles[?CreateDate<`2023-01-01`].RoleName' \
  --output text
```

---

### Use MFA for Sensitive Operations

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {"aws:MultiFactorAuthPresent": "true"}
      }
    }
  ]
}
```

---

## 8️⃣ Troubleshooting

### Common Issues

**"Role not found"**
```bash
aws iam get-role --role-name ROLE_NAME
```

**"Policy not attached"**
```bash
aws iam list-attached-role-policies --role-name ROLE_NAME
```

**"Instance profile not found"**
```bash
aws iam list-instance-profiles --query 'InstanceProfiles[*].InstanceProfileName'
```

---

### Debug Role Assumption

```bash
# Check who can assume role
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::ACCOUNT:user/test-user" \
  --action-names "sts:AssumeRole" \
  --resource-arns "arn:aws:iam::ACCOUNT:role/ROLE_NAME"
```

---

**Related Topics**: [EC2 S3 Access](./ec2-s3-access.md) | [Security Best Practices](./security-best-practices.md) | [IAM Users](../users/)
