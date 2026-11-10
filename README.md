# proyecto-devops-aks

A minimal CI/CD pipeline skeleton with GitHub Actions, intended as the starting point for deploying microservices to Azure Kubernetes Service (AKS).

*Esqueleto de pipeline CI/CD con GitHub Actions pensado para desplegar en Azure Kubernetes Service.*

## Current state

The repository contains a single workflow, `.github/workflows/deploy.yml`. It triggers on every push to `main` and runs on `ubuntu-latest` with three steps:

1. Check out the code (`actions/checkout@v3`).
2. "Build application": a placeholder `echo` command.
3. "Deploy to AKS": a placeholder `echo` command.

The build and deploy steps are placeholders. There is no application code, container image, Kubernetes manifest or Azure authentication in this repository yet.

## Structure

```
proyecto-devops-aks/
├── .github/workflows/deploy.yml   # CI/CD workflow (placeholder steps)
└── README.md
```

## Running it

Push a commit to `main` and check the **Actions** tab. To turn it into a real deployment, the placeholder steps would be replaced by a container build and an AKS deploy step with Azure credentials stored as GitHub secrets.
