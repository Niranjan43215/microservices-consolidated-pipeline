# microservices-consolidated-pipeline
Consolidated monorepo for the TMS Backend microservices featuring an automated, path-based CI/CD pipeline using GitHub Actions, AWS CloudFormation, and Amazon ECS

This repository hosts a multi-service backend application (monorepo) leveraging an optimized, impact-aware GitHub Actions CI/CD Pipeline. The workflow dynamically targets only modified microservices to drastically reduce build times and AWS compute overhead.

Pipeline Architecture Overview

The pipeline executes conditionally based on changes made within specific directories under `backend/services/` or `backend/shared/`. It handles everything from code scanning to progressive AWS ECS deployments.

# 1. Stage 1: Native Path Analysis (`detect-changes`)
* Triggered exclusively on pushes to the `main` branch.
* Evaluates `git diff` to extract modified files.
* Smart Dependency Resolution: If any files in `backend/shared/` are modified, a full matrix update is queued to rebuild all microservices. Otherwise, only the specific modified service folder triggers a build.

# 2. Stage 2: Build & Push Matrix (`build-and-push`)
* Runs in parallel using GitHub Actions strategy matrices.
* Executes a `gramener/builderrors` code validation scan.
* Archives CloudFormation templates to Amazon S3.
* Authenticates securely to AWS using OIDC (OpenID Connect)—eliminating the need for permanent, risky AWS hardcoded credentials.
* Builds the service Docker image and pushes it to Amazon ECR with a unique timestamped UAT tag (`uat-YYYYMMDD_HHMMSS`).

# 3. Stage 3: CloudFormation Deploy & Verification (`deploy-cfn`)
* Dynamically fetches the newly generated ECR tag.
* Triggers an `aws cloudformation deploy` targeting the monolithic CloudFormation stack (`tms-qa-stack3-04.yaml`).
* Executes sequential rolling updates (`max-parallel: 1`) to avoid stack locking.
* Blocks until Amazon ECS signals `services-stable` status, ensuring zero-downtime health verification.

---

# Supported Microservices

The workflow is mapped to monitor, build, and deploy the following core microservices:

| Microservice Identifier | ECR Repository | Target ECS Service | Source Code Directory |

| `documents` | `qa-documents-service` | `qa-documents-service` | `backend/services/documents/` |
| `operator` | `qa/operator-service` | `qa-operator-service` | `backend/services/operator/` |
| `machine` | `qa/machine-service` | `qa-machine-service` | `backend/services/machine/` |
| `alarm profiles` | `qa/alarm profiles-service` | `qa-alarm profiles-service` | `backend/services/alarm profiles/` |
| `Trek` | `qa/Trek-service` | `qa-Trek-service` | `backend/services/Trek/` |
| `establishments` | `qa/establishments-service` | `qa-establishments-service` | `backend/services/establishments/` |
| `Transport Profile` | `qa/Transport Profile-service` | `qa-Transport Profile-service` | `backend/services/Transport Profile/` |
| `usermgt` | `qa/user-mgt-service` | `qa-user_mgnt-service` | `backend/services/usermgt/` |

---

# Configuration & Prerequisites

# GitHub Actions Environment Variables
To operate successfully, ensure the top-level workflow environment values (`env`) are populated correctly with your AWS infrastructure variables:

* `AWS_REGION`: The target AWS region (e.g., `us-east-1`).
* `AWS_ROLE_ARN`: The IAM Role ARN configured for GitHub OIDC trust.
* `STACK_NAME`: The target AWS CloudFormation monolithic stack name.
* `CFN_S3_BUCKET`: The S3 Bucket utilized for uploading CloudFormation configuration packages.
* `CLUSTER_NAME`: The Amazon ECS cluster managing the microservice fleet.

# Security / IAM Requirements
The GitHub OpenID Connect (OIDC) trust relationship requires an IAM Role with permission policies granting:
* Read/Write permissions to the target Amazon ECR repositories.
* Write capabilities to the deployment Amazon S3 package bucket.
* Capabilities to execute updates on the designated AWS CloudFormation stack.
* Describe/Update properties for Amazon ECS tasks and services.

---

# How to Trigger a Deployment

1. Make your adjustments inside a specific service directory (e.g., `backend/services/usermgt/`).
2. Commit your code modifications.
3. Push your changes directly to the target environment branch:
   ```bash
   git checkout main
   git add .
   git commit -m "feat(usermgt): updated user endpoints"
   git push origin main
