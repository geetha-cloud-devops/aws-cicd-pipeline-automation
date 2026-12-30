
# AWS CI/CD Pipeline Automation

## Project Overview

This project demonstrates automated deployment of a static website using AWS services and GitHub Actions.

The website is hosted on Amazon S3 and delivered globally using Amazon CloudFront.

## Technologies Used

- AWS EC2 (Ubuntu)
- Amazon S3
- Amazon CloudFront
- AWS IAM
- Git and GitHub
- GitHub Actions
- AWS OIDC Authentication
- Linux

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[AWS OIDC]
    D --> E[AWS IAM Role]
    E --> F[Amazon S3]
    F --> G[Amazon CloudFront]
    G --> H[Live Website]
```
## Deployment Steps

1. Create AWS EC2 instance.
2. Create GitHub repository.
3. Configure AWS S3 bucket.
4. Configure CloudFront distribution.
5. Configure IAM OIDC authentication.
6. Create GitHub Actions workflow.
7. Automatically deploy website to S3.
8. Invalidate CloudFront cache.

## S3 Bucket
geetha-aws-cicd-website-2026

## CloudFront Distribution
E3OPEDUXAN362T

## Live Website
https://detpe193dlpj.cloudfront.net

## Author
Geetha V

AWS | Linux | Cloud Computing | DevOps

## Live Website Screenshot

![Live Website](screenshots/website-live.png)
