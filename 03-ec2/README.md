# AWS EC2 - Elastic Compute Cloud

Amazon EC2 provides scalable virtual servers in the AWS cloud.

## 🎯 Learning Objectives

After completing this section, you will master:

- **EC2 Instances**: Launch and manage virtual servers
- **Security Groups**: Control network access to instances
- **Key Pairs**: Secure SSH access to instances
- **Instance Types**: Choose the right instance for your needs

## 📚 Module Structure

### **1️⃣ EC2 Instances**
- [Instance Management](./instances/) - Launch, configure, and manage EC2 instances
- [Instance Types](./instances/types.md) - Choose appropriate instance types
- [Instance Lifecycle](./instances/lifecycle.md) - Start, stop, terminate instances

### **2️⃣ Security Groups**
- [Network Security](./security-groups/) - Configure firewall rules
- [Inbound/Outbound Rules](./security-groups/rules.md) - Control traffic flow
- [Best Practices](./security-groups/best-practices.md) - Security recommendations

### **3️⃣ Key Pairs**
- [SSH Access](./key-pairs/) - Generate and manage SSH keys
- [Secure Connection](./key-pairs/ssh.md) - Connect to instances securely
- [Key Management](./key-pairs/management.md) - Best practices for key handling

## 🚀 Prerequisites

- Completion of [IAM module](../01-iam/)
- Understanding of [VPC concepts](../04-vpc/)
- Basic knowledge of Linux/Windows command line

## ⚡ Quick Start

1. Begin with [Instance Management](./instances/)
2. Learn about [Security Groups](./security-groups/)
3. Master [Key Pairs](./key-pairs/)

## 🌟 Key EC2 Features

### Instance Types
- **General Purpose** (t3, m5) - Balanced compute, memory, networking
- **Compute Optimized** (c5, c6g) - High-performance processors
- **Memory Optimized** (r5, x1) - Large memory workloads
- **Storage Optimized** (i3, d3) - High-speed storage

### Pricing Models
- **On-Demand** - Pay per second
- **Reserved** - Up to 72% savings
- **Spot** - Up to 90% savings
- **Dedicated** - Physical servers

### Storage Options
- **EBS** - Elastic Block Store (persistent)
- **Instance Store** - Temporary local storage
- **EFS** - Elastic File System (shared)

## 📊 Completion Checklist

- [ ] Launch first EC2 instance
- [ ] Configure security groups
- [ ] Set up SSH key pairs
- [ ] Understand instance lifecycle
- [ ] Connect to instance successfully
- [ ] Implement security best practices

## 🔗 Use Cases Covered

- Web application hosting
- Development and testing environments
- Data processing workloads
- High-performance computing
- Microservices deployment

---

**Next Module**: [VPC - Virtual Private Cloud](../04-vpc/)
