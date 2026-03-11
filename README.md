# CI/CD: Jenkins → ECR → ASG rolling deploy (ci-cd-tomcat)

**1-line summary**  
Automated Jenkins pipeline that builds a Java WAR, creates a Docker image, pushes it to ECR, and triggers a controlled rolling deploy across Auto Scaling instances using AWS SSM.

---

## Problem
Manual deploys caused downtime and configuration drift. We need reproducible, traceable builds and a safe, auditable rolling deploy that can rollback fast.

---

## What I built
- Multi-stage `Dockerfile` that builds the WAR (Maven) and produces a runtime Tomcat image.
- `Jenkinsfile` implementing: checkout → build → unit-tests → image-build → push → deploy (SSM).
- `smoke-test.sh` that validates the deployed service.
- Runbook for deploy, health checks, and rollback steps.

---

## Repo structure
