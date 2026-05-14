Lab M4.06 - Use Community Modules
Course: Cloud Engineering Bootcamp - Week 4 Estimated Time: 45-60 minutes

🎯 Objectives
Use modules from Terraform Registry
Understand module versioning
Combine multiple community modules
Compare community vs custom modules

## Overview

The project provisions:

- AWS VPC with public and private subnets
- EC2 web server running Apache
- Security groups for web and database access
- S3 bucket with encryption enabled
- MySQL RDS database instance

## Modules Used

- terraform-aws-modules/vpc/aws
- terraform-aws-modules/ec2-instance/aws
- terraform-aws-modules/security-group/aws
- terraform-aws-modules/s3-bucket/aws
- terraform-aws-modules/rds/aws

## Technologies

- Terraform >= 1.6
- AWS Provider ~> 5.0
- AWS EC2, VPC, S3, and RDS

## Commands

Initialize Terraform:

```bash
terraform init

Validate configuration:

terraform validate

Preview infrastructure changes:

terraform plan

Deploy infrastructure:

terraform apply

Destroy infrastructure:

terraform destroy