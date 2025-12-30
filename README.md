# AWS Infrastructure as Code – DevOps Assessment

**Candidate Name:** Eddie Oyagbesan  
**Role:** Remote DevOps Engineer Assessment  
**Tooling:** Terraform, AWS  

---

## Overview

This repository contains an Infrastructure as Code (IaC) solution built using **Terraform** to provision a **secure, scalable, and highly available web application infrastructure on AWS**.

The solution follows AWS and Terraform best practices, focusing on:
- Modularity and reusability
- Security and least-privilege access
- High availability across multiple Availability Zones
- Environment-specific configuration
- Automation and maintainability

---

## Architecture Description

The infrastructure provisions the following components:

- **Virtual Private Cloud (VPC)**  
  - Public and private subnets across multiple Availability Zones  
  - Internet Gateway for public access  
  - Route tables to control traffic flow  

- **Application Load Balancer (ALB)**  
  - Deployed in public subnets  
  - Distributes incoming traffic to application instances  
  - Improves availability and fault tolerance  

- **Auto Scaling Group (ASG)**  
  - EC2 application servers running in private subnets  
  - Automatically scales based on demand  
  - Uses Launch Templates for consistency  

- **Amazon RDS**  
  - Relational Database deployed in private subnets  
  - Not publicly accessible  
  - Encrypted at rest  

- **Amazon S3**  
  - Used for static assets  
  - Server-side encryption enabled  

- **Security Groups & IAM**  
  - Security groups follow least-privilege principles  
  - IAM roles scoped only to required permissions  

---

## Directory Structure

```text
.
├── modules/
│   └── vpc/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── envs/
│   └── dev/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
├── architecture/
│   └── architecture-diagram.png  (optional)
├── README.md