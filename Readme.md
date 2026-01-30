2 to S3 Automated Backup Project

## 1. Project Title

**EC2 to S3 Automated Backup with IAM, Versioning, and Lifecycle Policies**

---

## 2. Problem Statement

In real-world production environments, EC2 instances generate important application data and logs that must be backed up securely and cost‑effectively. Manual backups are error‑prone and not scalable. The challenge is to:

* Securely allow EC2 to upload data to S3
* Maintain backup history
* Optimize long‑term storage cost

---

## 3. Solution Overview

This project implements an automated backup solution where:

* An EC2 instance uploads data to Amazon S3
* IAM Role is used instead of access keys for security
* S3 Versioning maintains file history
* S3 Lifecycle rules move older versions to cheaper storage

---

## 4. Architecture Overview

**Flow:**
EC2 Instance → IAM Role → S3 Bucket

* EC2 runs AWS CLI
* IAM Role grants S3 access
* Data is synced to S3
* Versioning keeps older copies
* Lifecycle transitions old data

---

## 5. AWS Services Used

* **Amazon EC2** – Application server and data source
* **IAM Role** – Secure permission management without access keys
* **Amazon S3** – Backup storage
* **S3 Versioning** – Object history management
* **S3 Lifecycle Rules** – Storage cost optimization
* **Amazon EFS** – Shared file system across multiple EC2 instances
* **Auto Scaling Group (ASG)** – Automatic scale‑out and scale‑in based on load
* **Amazon CloudWatch** – Monitoring, metrics, and scaling triggers

---

## 6. Implementation Steps (High Level)

1. Launched EC2 instance
2. Created S3 bucket for backups
3. Created IAM role with S3 permissions
4. Attached IAM role to EC2 instance
5. Installed AWS CLI on EC2
6. Synced EC2 data to S3 using aws s3 sync
7. Enabled S3 versioning
8. Configured lifecycle rules for noncurrent objects

---

## 7. Key Commands Used

```bash
aws s3 ls
aws s3 sync ~/app-data s3://<bucket-name>/ec2-backup/
aws s3 ls s3://<bucket-name>/
```

---

## 8. Security Best Practices Followed

* No hardcoded AWS access keys
* IAM Role attached directly to EC2
* Least privilege permissions
* Public access blocked on S3 bucket

---

## 9. Cost Optimization Techniques

* S3 Versioning for controlled backups
* Lifecycle rules to move noncurrent versions to Standard‑IA / Glacier
* EC2 stopped when not in use

---

## 10. Screenshots

Screenshots included in this repository:

* EC2 instance running and stopped states
* IAM role attached to EC2
* S3 bucket with uploaded data
* Versioning enabled
* Lifecycle rule configuration

---

## 11. Extended Architecture (What Was Also Implemented)

Along with the core EC2 to S3 backup flow, the project also includes:

* **Amazon EFS** mounted on multiple EC2 instances to demonstrate shared storage in a scalable architecture
* **Auto Scaling Group (ASG)** created using a launch template and AMI to automatically add or remove EC2 instances
* **CloudWatch metrics** (CPU utilization) used by ASG for automatic scaling decisions

These components demonstrate real‑world production concepts such as high availability, scalability, and monitoring.

---

## 12. Future Improvements

* Automate backups using cron jobs
* Restore testing from S3 / Glacier
* Encrypt S3 objects using KMS
* Add Application Load Balancer (ALB)
* Integrate CI/CD pipeline

---

## 12. Conclusion

This project demonstrates a real‑world AWS backup architecture focusing on security, automation, and cost optimization. It reflects common DevOps practices used in production environments.

