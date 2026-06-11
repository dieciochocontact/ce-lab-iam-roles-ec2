# M2.05 - IAM Roles for EC2

## Learning Objectives
- Create IAM role for EC2 instances
- Attach policies to IAM roles
- Assign IAM role to running EC2 instance
- Test AWS API access using role
- Verify security without hardcoded credentials

## Description
This lab creates an IAM role that allows an EC2 instance to access S3 and CloudWatch without hardcoded credentials. The role follows least privilege — only the minimum permissions needed are granted.

## Architecture

```mermaid
graph LR
    A[EC2 Instance] -->|assumes| B[IAM Role]
    B --> C[S3 Read/Write]
    B --> D[CloudWatch Logs]
    E[Trust Policy] -->|who can use it| B
    F[Permissions Policy] -->|what it can do| B
```

## Why IAM Roles over Access Keys
Access keys are static credentials stored on the server. If someone hacks the instance they can steal the keys and access the entire AWS account. IAM roles provide temporary credentials managed automatically by AWS — nothing to steal.

## Components Created
- **Trust policy** — allows EC2 service to assume the role
- **Permissions policy** — grants S3 read/write and CloudWatch access
- **IAM Role** — ec2-s3-cloudwatch-role
- **Instance Profile** — ec2-s3-cloudwatch-profile
- **S3 Bucket** — bootcamp-iam-roles-dieciocho

## Security Best Practices
- Least privilege — only S3 and CloudWatch permissions, nothing else
- No hardcoded credentials in the instance
- Temporary credentials rotated automatically by AWS
- Role scoped to specific S3 bucket only

## Test Results
- aws sts get-caller-identity shows assumed-role ✅
- S3 file upload successful without aws configure ✅
- CloudWatchAgentServerPolicy attached ✅