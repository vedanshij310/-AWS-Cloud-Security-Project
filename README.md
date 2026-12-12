# AWS Cloud Security Project

This project demonstrates practical AWS cloud security concepts using
Amazon S3 and AWS Identity and Access Management (IAM).

## Objectives

The project focuses on:

- IAM users, roles and permissions
- Principle of least privilege
- Amazon S3 security
- S3 Block Public Access
- Secure bucket policies
- Encryption at rest
- Secure data transmission
- MFA and access-key security

## Technologies

- Amazon Web Services (AWS)
- Amazon S3
- AWS IAM
- IAM Policies
- S3 Bucket Policies
- JSON

## IAM Implementation

A least-privilege IAM policy is included in `iam-policy.json`.

The policy grants only the S3 permissions required to:

- List the bucket
- Retrieve objects
- Upload objects

This demonstrates restricting permissions rather than providing
unnecessary administrator access.

## S3 Security

The project demonstrates securing an Amazon S3 bucket by:

1. Enabling Block Public Access
2. Restricting access using IAM
3. Applying bucket policies
4. Using encryption at rest
5. Requiring HTTPS for secure communication

The `bucket-policy.json` file demonstrates how insecure transport can
be denied.

## Security Principles

The project applies important cloud-security principles including:

- Least privilege
- Identity and access management
- Secure storage
- Encryption
- Access control
- MFA
- Reduction of long-lived credentials

## Purpose

This project demonstrates hands-on understanding of AWS cloud
security and secure configuration of cloud storage and identity
permissions.

The policies in this repository are demonstration templates. Resource
ARNs must be replaced with actual AWS resource names before deployment.
