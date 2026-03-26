# AWS RDS - Relational Database Service

Amazon RDS makes it easy to set up, operate, and scale a relational database in the cloud.

## 🎯 Learning Objectives

After completing this section, you will master:

- **Database Instances**: Launch and manage RDS instances
- **Security**: Implement database security and encryption
- **Backups**: Configure automated backups and snapshots
- **High Availability**: Set up multi-AZ deployments

## 📚 Module Structure

### **1️⃣ Database Instances**
- [Instance Management](./instances/) - Launch and configure RDS instances
- [Engine Selection](./instances/engines.md) - Choose appropriate database engine
- [Instance Types](./instances/types.md) - Select optimal instance configuration
- [Parameter Groups](./instances/parameters.md) - Fine-tune database settings

### **2️⃣ Security**
- [Network Security](./security/) - VPC and security group configuration
- [Encryption](./security/encryption.md) - Data at rest and in transit
- [Authentication](./security/auth.md) - IAM database authentication
- [Access Control](./security/access.md) - User and permission management

### **3️⃣ Backups**
- [Automated Backups](./backups/) - Configure backup windows and retention
- [Manual Snapshots](./backups/snapshots.md) - Create and manage snapshots
- [Point-in-Time Recovery](./backups/pitr.md) - Restore to specific time
- [Cross-Region Backups](./backups/cross-region.md) - Disaster recovery

## 🚀 Prerequisites

- Completion of [VPC module](../04-vpc/)
- Understanding of database concepts
- Familiarity with networking and security

## ⚡ Quick Start

1. Begin with [Instance Management](./instances/)
2. Configure [Security](./security/)
3. Set up [Backups](./backups/)

## 🌟 Key RDS Features

### Supported Engines
- **MySQL** - Popular open-source database
- **PostgreSQL** - Advanced open-source RDBMS
- **SQL Server** - Microsoft's enterprise database
- **Oracle** - Oracle's enterprise database
- **MariaDB** - MySQL fork with enhanced features
- **Aurora** - AWS high-performance cloud-native database

### High Availability
- **Multi-AZ** - Automatic failover to standby instance
- **Read Replicas** - Scale read operations
- **Global Database** - Cross-region disaster recovery
- **Blue/Green Deployments** - Safe database updates

### Management Features
- **Automated Backups** - Daily backups with configurable retention
- **Manual Snapshots** - User-initiated backup points
- **Point-in-Time Recovery** - Restore to any second within retention period
- **Maintenance Windows** - Scheduled system updates

## 📊 Completion Checklist

- [ ] Launch first RDS instance
- [ ] Configure network security
- [ ] Set up automated backups
- [ ] Implement encryption
- [ ] Create read replicas
- [ ] Test failover scenarios

## 🔗 Use Cases Covered

- Web application databases
- E-commerce platforms
- Content management systems
- Data analytics workloads
- Microservices data persistence

---

**Congratulations!** 🎉 You've completed the core AWS services learning path!

## 🎓 What's Next?

- **Advanced Topics**: Lambda, CloudFormation, ECS
- **DevOps**: CodePipeline, CodeBuild, CloudWatch
- **Security**: Security Hub, GuardDuty, WAF
- **Cost Optimization**: Trusted Advisor, Cost Explorer

---

**Final Assessment**: Deploy a complete 3-tier web application using all learned services!
