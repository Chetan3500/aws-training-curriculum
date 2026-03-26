# AWS S3 - Simple Storage Service

Amazon S3 is AWS's object storage service, designed for storing vast amounts of unstructured data with high durability and scalability.

## 🎯 Learning Objectives

After completing this section, you will master:

- **Bucket Management**: Creating and configuring S3 buckets
- **Object Operations**: Upload, download, and manage files
- **Static Website Hosting**: Host websites directly from S3
- **Security & Access**: Control access to S3 resources

## 📚 Module Structure

### **1️⃣ S3 Basics**
- [Bucket Creation](./basics/bucket-creation.md) - Create and configure S3 buckets
- [Object Operations](./basics/object-operations.md) - Upload, download, and manage files
- [CLI Commands](./basics/cli-commands.md) - S3 operations via AWS CLI

### **2️⃣ Static Website Hosting**
- [Hosting Setup](./static-websites/hosting-setup.md) - Enable static website hosting
- [Public Access](./static-websites/public-access.md) - Configure safe public access
- [Bucket Policies](./static-websites/bucket-policies.md) - Write website access policies

## 🚀 Prerequisites

- Completion of [IAM module](../01-iam/)
- Understanding of AWS permissions
- Basic knowledge of web concepts (for website hosting)

## ⚡ Quick Start

1. Begin with [Bucket Creation](./basics/bucket-creation.md)
2. Learn [Object Operations](./basics/object-operations.md)
3. Advance to [Static Website Hosting](./static-websites/hosting-setup.md)

## 🌟 Key S3 Features

### **Storage Classes**
- **Standard** - Frequently accessed data
- **Standard-IA** - Infrequent access
- **Glacier** - Archival storage
- **Deep Archive** - Long-term backup

### **Core Concepts**
- **Buckets** - Containers for objects
- **Objects** - Files with data and metadata
- **Keys** - Unique object identifiers
- **Regions** - Geographic location of buckets

### **Security Features**
- **Block Public Access** - Default security setting
- **Bucket Policies** - JSON-based access control
- **IAM Integration** - User and role-based permissions
- **Encryption** - Data protection at rest and in transit

## 📊 Completion Checklist

- [ ] Create S3 bucket with proper configuration
- [ ] Upload, download, and manage objects
- [ ] Configure static website hosting
- [ ] Set up bucket policies for public access
- [ ] Understand S3 consistency model
- [ ] Implement lifecycle policies

## 🔗 Use Cases Covered

- Static website hosting
- Application asset storage
- Backup and recovery
- Data lake foundation
- Content distribution

---

**Next Module**: [EC2 - Elastic Compute Cloud](../03-ec2/)
