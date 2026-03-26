# Getting Started with AWS

Before diving into AWS services, let's set up your environment and understand the prerequisites.

## 🎯 Objectives

- Set up AWS account
- Install and configure AWS CLI
- Understand basic AWS concepts
- Set up security best practices

## 📋 Prerequisites Checklist

- [ ] AWS Account (Free Tier eligible)
- [ ] Computer with internet access
- [ ] Basic command-line knowledge
- [ ] Credit card (for AWS account verification)

---

## 🚀 Quick Start Guide

### 1. Create AWS Account

1. Visit [AWS Console](https://console.aws.amazon.com/)
2. Click "Create a Free Account"
3. Follow registration process
4. Verify email and phone number
5. Select Free Tier plan

### 2. Install AWS CLI

#### Windows
```powershell
# Download and run installer
# OR use Chocolatey
choco install awscli
```

#### macOS
```bash
# Using Homebrew
brew install awscli

# Using pip
pip install awscli
```

#### Linux
```bash
# Using apt (Ubuntu/Debian)
sudo apt update
sudo apt install awscli

# Using yum (Amazon Linux/CentOS)
sudo yum install awscli
```

### 3. Configure AWS CLI

```bash
aws configure
```

You'll need:
- **AWS Access Key ID**: Get from IAM console
- **AWS Secret Access Key**: Get from IAM console
- **Default region**: `us-east-1` (recommended for beginners)
- **Default output format**: `json`

---

## 🔐 Security Setup

### Create IAM User

1. Sign in to AWS Console as **Root User**
2. Navigate to **IAM service**
3. Create a new user with **AdministratorAccess**
4. Generate access keys for CLI usage
5. **Never use root user for daily operations**

### Enable MFA

1. Go to IAM → Users → Your User
2. Click "Security credentials"
3. Expand "Multi-factor authentication"
4. Add MFA device (recommended: Virtual MFA app)

---

## 🛠️ Essential Tools

### Recommended Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **AWS CLI** | Command-line interface | See above |
| **AWS Console** | Web management interface | Browser-based |
| **CloudShell** | Browser-based terminal | Built-in to console |
| **Visual Studio Code** | Code editor | `code.visualstudio.com` |
| **AWS Toolkit** | VS Code extension | VS Code marketplace |

### Optional Tools

- **Terraform** - Infrastructure as Code
- **AWS CDK** - Cloud Development Kit
- **Docker** - Containerization
- **Git** - Version control

---

## 📚 Basic AWS Concepts

### AWS Global Infrastructure

```
AWS Global
├── Regions (Geographic areas)
│   ├── us-east-1 (N. Virginia)
│   ├── us-west-2 (Oregon)
│   ├── eu-west-1 (Ireland)
│   └── ap-southeast-1 (Singapore)
└── Availability Zones
    ├── Multiple data centers per region
    └── Isolated from each other
```

### Core Services Overview

| Service | Purpose | Use Case |
|---------|---------|----------|
| **IAM** | Identity & Access Management | User authentication |
| **EC2** | Virtual Servers | Compute resources |
| **S3** | Object Storage | File storage |
| **VPC** | Virtual Network | Network isolation |
| **RDS** | Managed Databases | Data persistence |

### Pricing Model

- **Pay-as-you-go**: Pay for what you use
- **Free Tier**: 12 months of free services
- **Reserved Instances**: Discount for commitment
- **Spot Instances**: Unused capacity at lower price

---

## 🎯 Learning Path

### Phase 1: Foundation (Week 1)
- Complete this getting started guide
- Understand AWS global infrastructure
- Set up security best practices

### Phase 2: Core Services (Weeks 2-4)
- **IAM** - Identity and Access Management
- **S3** - Simple Storage Service
- **EC2** - Elastic Compute Cloud
- **VPC** - Virtual Private Cloud

### Phase 3: Advanced Services (Weeks 5-8)
- **RDS** - Relational Database Service
- **Lambda** - Serverless computing
- **CloudFormation** - Infrastructure as Code
- **CloudWatch** - Monitoring and logging

---

## 🔍 Verification Steps

### Test AWS CLI Installation

```bash
# Check version
aws --version

# Test connectivity
aws sts get-caller-identity
```

Expected output:
```json
{
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-username"
}
```

### Test AWS Console Access

1. Sign in with your IAM user (not root)
2. Navigate to different services
3. Verify you can access basic functions

---

## 📊 Cost Management

### Set Up Billing Alerts

1. Go to **Billing Dashboard**
2. Set up **Budgets**
3. Configure **CloudWatch alarms**
4. Set spending limits

### Free Tier Monitoring

- Track your free tier usage
- Set alerts before limits are reached
- Review billing reports regularly

---

## 🚨 Common Pitfalls

### ❌ Don't Do This

- Use root user for daily operations
- Share access keys publicly
- Leave resources running unused
- Ignore security best practices
- Skip setting up MFA

### ✅ Do This Instead

- Create IAM users for daily use
- Use roles for AWS services
- Monitor resource usage
- Enable security features
- Follow least privilege principle

---

## 🆘 Getting Help

### Official Resources

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Free Tier Guide](https://aws.amazon.com/free/)
- [AWS Support Center](https://aws.amazon.com/support/)
- [AWS Forums](https://forums.aws.amazon.com/)

### Community Resources

- [AWS Reddit](https://www.reddit.com/r/aws/)
- [Stack Overflow AWS tag](https://stackoverflow.com/questions/tagged/aws)
- [AWS YouTube Channel](https://www.youtube.com/user/AmazonWebServices)

---

## 📝 Next Steps

Once you've completed this setup:

1. **Start with IAM module** - [01-iam](../01-iam/)
2. **Progress to S3** - [02-s3](../02-s3/)
3. **Continue with EC2** - [03-ec2](../03-ec2/)

---

**Ready to start your AWS journey?** 🚀

Begin with [IAM Users Console Setup](../01-iam/users/console-setup.md)
