cat > README.md <<'EOF'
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
    C --> D[AWS OIDC Authentication]
    D --> E[AWS IAM Role]
    E --> F[Amazon S3]
    F --> G[Amazon CloudFront]
    G --> H[Live Website]
    C --> I[CloudFront Cache Invalidation]
