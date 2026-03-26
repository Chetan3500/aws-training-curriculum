# AWS IAM - Identity and Access Management

AWS IAM is the foundation of AWS security, controlling who can access what resources and perform which actions.

## 🎯 Learning Objectives

After completing this section, you will understand:

- **IAM Users**: Creating and managing human identities
- **IAM Roles**: Temporary identities for AWS services
- **IAM Policies**: JSON-based permission documents
- **Security Best Practices**: Least privilege and MFA

## 📚 Module Structure

### **1️⃣ IAM Users** 
- [Console Setup](./users/console-setup.md) - Create users via AWS Console
- [CLI Commands](./users/cli-commands.md) - Automate user creation with AWS CLI
- [Deep Dive](./users/deep-dive.md) - Understanding internal mechanics

### **2️⃣ IAM Roles**
- [EC2 S3 Access](./roles/ec2-s3-access.md) - Grant EC2 instances S3 access
- [CLI Automation](./roles/cli-automation.md) - Create and manage roles via CLI
- [Security Best Practices](./roles/security-best-practices.md) - Role security fundamentals

### **3️⃣ IAM Policies**
- [Custom Policies](./policies/custom-policies.md) - Write your own permission policies
- [JSON Structure](./policies/json-structure.md) - Understand policy syntax
- [Least Privilege](./policies/least-privilege.md) - Apply minimum necessary permissions

## 🚀 Prerequisites

- AWS account with root access
- AWS CLI installed and configured
- Basic understanding of JSON

## ⚡ Quick Start

1. Start with [IAM Users Console Setup](./users/console-setup.md)
2. Progress through each module sequentially
3. Complete hands-on exercises in both Console and CLI

## 🔐 Security Focus

IAM is critical for AWS security. Throughout this module:

- ✅ Never use root user for daily operations
- ✅ Always enable MFA on IAM users
- ✅ Apply least privilege principle
- ✅ Use roles instead of long-term credentials when possible

## 📊 Completion Checklist

- [ ] Create IAM user with console access
- [ ] Create IAM role for EC2-S3 access
- [ ] Write and attach custom IAM policy
- [ ] Understand policy evaluation logic
- [ ] Implement security best practices

---

**Next Module**: [S3 - Simple Storage Service](../02-s3/)
