# ICP-3F5078D1-2026-REPO
A practical DevOps project focused on building, deploying, automating and managing a containerised application.

## Project Tasks

### Task 1 – Docker: Application Containerisation
Review, improve, build and test the existing Flask application container.

### Task 2 – Kubernetes: Application Deployment
Deploy the containerised application to Kubernetes and configure services, replicas and health checks.

### Task 3 – Terraform: Infrastructure as Code
Provision and manage AWS infrastructure using Terraform, including networking, container registry and remote state.

### Task 4 – CI/CD and GitOps Automation
Build an automated CI/CD pipeline using GitHub Actions, Amazon ECR and ArgoCD.

## Application

The project starts with an existing Flask application and Docker configuration in the `app/` directory.

## Repository Structure

```text
.
├── app/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── .gitignore
└── README.md
```

## Project Approach

Each task builds on the output of the previous task. Existing work is retained where appropriate, and each stage is validated and documented before moving forward.
