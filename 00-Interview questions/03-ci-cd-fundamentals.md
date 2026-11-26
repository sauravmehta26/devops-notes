# Phase 0 — DevOps Fundamentals
## Lesson 3: CI/CD Fundamentals

This is an important lesson because **CI/CD will later connect Git → Jenkins/GitHub Actions → Docker → Kubernetes → AWS**.

We'll understand the concept first, then interview questions.

---

# 1. What problem does CI/CD solve?

Imagine 10 developers are working on the same application.

Every day they make code changes.

Without automation:

```text
Developer writes code
       ↓
Send code to another person
       ↓
Someone builds it manually
       ↓
Someone tests it manually
       ↓
Someone copies files to server
       ↓
Someone restarts application
       ↓
Someone checks whether it works
```

Problems:

- slow
- human errors
- inconsistent deployments
- bugs discovered late
- difficult to know which version is deployed
- difficult to reproduce a deployment

CI/CD automates much of this flow.

---

# 2. The basic CI/CD pipeline

Think of a pipeline like an automated factory:

```text
Developer
    ↓
git push
    ↓
Pipeline starts
    ↓
Checkout code
    ↓
Build
    ↓
Test
    ↓
Quality/Security checks
    ↓
Package
    ↓
Create artifact
    ↓
Deploy
    ↓
Verify
    ↓
Monitor
```

The exact stages vary by company, but the principle remains the same.

---

# 3. What is CI?

**CI = Continuous Integration**

The key idea is:

> Developers integrate their code changes frequently into a shared repository, and automated processes build and test those changes.

Example:

```text
Developer A ──┐
Developer B ──┼──→ Git Repository
Developer C ──┘
                     ↓
                CI Pipeline
                     ↓
                  Build
                     ↓
                   Tests
                     ↓
                  Feedback
```

Suppose you push Java code.

The CI system might:

```text
1. Checkout Git repository
2. Install dependencies
3. Compile Java code
4. Run unit tests
5. Run static analysis
6. Package application
```

If something fails, the developer gets feedback quickly.

---

# 4. Why "Continuous"?

It doesn't mean:

> "The system runs continuously every second."

It means code integration happens **frequently and consistently**.

For example:

```text
Monday
Developer pushes
   ↓
CI

Tuesday
Developer pushes
   ↓
CI

Wednesday
Developer pushes
   ↓
CI
```

Every change is automatically validated.

---

# 5. What is CD?

CD can mean two related things:

### Continuous Delivery

or

### Continuous Deployment

This is one of the most common interview traps.

---

# 6. Continuous Delivery

With Continuous Delivery:

```text
Code
 ↓
Build
 ↓
Test
 ↓
Package
 ↓
Deploy to staging
 ↓
Validation
 ↓
READY FOR PRODUCTION
```

The application is always kept in a state where it **can be deployed to production**.

But production deployment may require manual approval.

Example:

```text
Pipeline
   ↓
Production deployment
   ↓
[ APPROVE ]
   ↓
Production
```

---

# 7. Continuous Deployment

Continuous Deployment goes one step further.

```text
Code
 ↓
Build
 ↓
Test
 ↓
Package
 ↓
Staging
 ↓
Automated validation
 ↓
Production
```

If all required checks pass, production deployment happens automatically.

No manual approval for every release.

---

# 8. Easy way to remember

Think:

### Continuous Delivery

> **"The software is ready to deliver."**

### Continuous Deployment

> **"The software is automatically delivered."**

This distinction is extremely useful in interviews.

---

# 9. CI/CD pipeline stages

Let's understand the common stages.

## Stage 1 — Source

Developer pushes code:

```bash
git push
```

This can trigger the pipeline.

---

## Stage 2 — Build

The pipeline compiles/packages the application.

For a Java application:

```text
Source code
     ↓
Maven
     ↓
JAR
```

For example:

```bash
mvn clean package
```

---

## Stage 3 — Test

Automated tests run.

For example:

```text
Unit tests
Integration tests
API tests
```

If tests fail:

```text
Pipeline → FAILED
```

Usually the pipeline should not continue to deployment.

---

# 10. Quality and security checks

Modern pipelines often include:

```text
Static code analysis
Dependency scanning
Security scanning
Code coverage
```

For example:

```text
SonarQube
Snyk
Trivy
```

We'll study these concepts later.

---

# 11. Artifact

This is a **very important DevOps concept**.

After building an application, you need a versioned output that can be deployed.

That output is called an **artifact**.

Example:

```text
Java source code
      ↓
     Maven
      ↓
application.jar
```

The `.jar` is an artifact.

Other examples:

```text
Docker image
ZIP package
WAR file
binary
```

The basic idea:

> **Source code is used to produce a deployable artifact.**

---

# 12. Artifact repository

Where do we store artifacts?

In an artifact repository.

Examples include:

- JFrog Artifactory
- Sonatype Nexus
- AWS ECR for container images
- GitHub Packages

For Docker:

```text
Source
  ↓
Docker build
  ↓
Docker image
  ↓
Container registry
```

For example:

```text
myapp:1.0
myapp:1.1
myapp:1.2
```

Each version can be tracked.

---

# 13. Deployment

Once we have a validated artifact:

```text
Artifact
   ↓
Deployment
   ↓
Environment
```

Possible environments:

```text
Development
     ↓
QA/Test
     ↓
Staging
     ↓
Production
```

Not every company uses exactly this structure.

---

# 14. Pipeline failure

Suppose:

```text
Build       ✅
Tests       ❌
Deployment  ⛔
```

The pipeline should normally stop.

Why?

Because deploying code that failed required validation is dangerous.

A good pipeline acts as a **quality gate**.

---

# 15. Pipeline trigger

How does the pipeline know that code changed?

Common mechanisms:

### Webhook

Git provider sends an HTTP request to the CI system.

```text
Developer
   ↓
git push
   ↓
GitHub
   ↓
Webhook
   ↓
Jenkins
   ↓
Pipeline
```

### Polling

CI system periodically checks the repository:

```text
Jenkins
   ↓
"Has anything changed?"
   ↓
Git
```

Webhooks are generally more efficient because the pipeline can be triggered immediately when an event occurs.

---

# 16. Jenkins vs GitHub Actions

You will learn both.

### Jenkins

Jenkins is a CI/CD automation server.

It can:

- build applications
- run tests
- create artifacts
- deploy applications
- execute scripts
- integrate with many tools

Pipeline configuration is commonly stored in:

```text
Jenkinsfile
```

---

### GitHub Actions

GitHub Actions is GitHub's automation platform.

Workflows are generally defined in:

```text
.github/workflows/
```

Example:

```text
push
  ↓
GitHub Actions
  ↓
Build
  ↓
Test
  ↓
Docker build
  ↓
Deploy
```

We'll study both in a dedicated phase.

---

# 17. CI/CD and DevOps

Remember the hierarchy:

```text
                    DEVOPS
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
      CI/CD      Infrastructure    Monitoring
                     as Code
                        │
                ┌───────┴───────┐
                ↓               ↓
            Terraform        Ansible
```

CI/CD is **one major component of DevOps**, not the definition of DevOps.

---

# 18. A real-world example

Suppose you're working on an e-commerce application.

You modify:

```text
PaymentService.java
```

Then:

```bash
git add .
git commit -m "Fix payment validation"
git push
```

Pipeline:

```text
Git Push
   ↓
Webhook
   ↓
CI Pipeline
   ↓
Checkout
   ↓
Maven Build
   ↓
Unit Tests
   ↓
SonarQube
   ↓
Package JAR
   ↓
Docker Build
   ↓
Push Image to Registry
   ↓
Deploy to Kubernetes
   ↓
Health Check
   ↓
Monitoring
```

**This is the kind of complete picture you eventually need to be able to explain in an interview.**

---

# Interview Questions

Put these into:

```text
00-devops-foundation/
03-ci-cd-fundamentals.md
```

## 🔴 P1 — Must Know

### Q1. What is CI/CD?

> CI/CD is a software delivery practice that automates activities such as code integration, building, testing, packaging, and deployment. It helps teams deliver software faster, consistently, and with fewer manual errors.

---

### Q2. What is Continuous Integration?

> Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically building and testing those changes. It helps detect integration problems early.

---

### Q3. What is Continuous Delivery?

> Continuous Delivery automatically builds, tests, and prepares software so that it is always ready to be deployed to production. Production deployment may still require manual approval.

---

### Q4. What is Continuous Deployment?

> Continuous Deployment automatically deploys successfully validated changes to production without requiring manual approval for each release.

---

### Q5. Continuous Delivery vs Continuous Deployment?

| Continuous Delivery | Continuous Deployment |
|---|---|
| Software is automatically prepared for release | Software is automatically released |
| Manual production approval may exist | No manual approval for each release |
| Always deployable | Automatically deployed after validation |

---

### Q6. What is a CI/CD pipeline?

> A CI/CD pipeline is an automated sequence of stages that takes source code through activities such as build, testing, packaging, and deployment. Each stage can act as a quality gate before the next stage runs.

---

### Q7. What is an artifact?

> An artifact is a versioned output produced by the build process that can be stored and used for deployment. Examples include a JAR file, Docker image, ZIP package, or compiled binary.

---

### Q8. Why are artifacts important?

> Artifacts provide a consistent and versioned output that can be promoted across environments. Instead of rebuilding the application differently for each environment, we can deploy the same validated artifact.

**That last point is particularly important.**

---

# 🟠 P2 — Frequently Asked

### Q9. What happens when a CI pipeline fails?

> The failed stage should normally stop the pipeline from progressing to later stages such as deployment. We check the logs, identify the root cause, fix the issue, and run the pipeline again.

---

### Q10. What is a webhook?

> A webhook is an HTTP callback used to notify another system when an event occurs. In CI/CD, a Git repository can send a webhook to Jenkins or another CI system when code is pushed, triggering a pipeline.

---

### Q11. Webhook vs polling?

> With a webhook, the Git platform immediately notifies the CI system when an event occurs. With polling, the CI system periodically checks the repository for changes. Webhooks generally provide faster triggering and avoid unnecessary repeated checks.

---

### Q12. Why should we automate deployment?

> Automated deployment makes releases repeatable and consistent, reduces human errors, saves time, and provides a standardized process for deploying applications.

---

### Q13. What is a quality gate?

> A quality gate is a condition that must be satisfied before the pipeline can proceed. For example, a pipeline may require all unit tests to pass and security or code-quality checks to meet defined thresholds before deployment.

---

# 💎 P3 — High-value Interview Questions

### Q14. Why shouldn't we build the application again for every environment?

> Rebuilding can produce a different artifact due to differences in dependencies, build tools, or configuration. A better approach is to build and validate one versioned artifact and promote that same artifact across environments.

Remember:

```text
Build once
      ↓
Test
      ↓
Promote
      ↓
Deploy
```

Not:

```text
Build → Dev
Build → QA
Build → Staging
Build → Production
```

---

### Q15. What happens from `git push` to production?

A strong high-level answer:

> A code push can trigger a CI/CD pipeline through a webhook or another trigger. The pipeline checks out the code, builds it, runs automated tests and quality checks, creates a versioned artifact, and then deploys the validated artifact to the required environment. After deployment, health checks and monitoring help verify the release.

---

### Q16. How would you design a basic CI/CD pipeline?

Think:

```text
Git
 ↓
Webhook
 ↓
CI
 ↓
Build
 ↓
Unit Test
 ↓
Security/Quality Checks
 ↓
Artifact
 ↓
Staging
 ↓
Integration Tests
 ↓
Approval / Automated Gate
 ↓
Production
 ↓
Monitoring
```

Don't memorize this as a single answer. Understand **why each stage exists**.

---

# 🚨 Scenario Questions

These are especially important for your eventual DevOps interviews.

### Scenario 1

> The application builds successfully, but automated tests fail. Should it be deployed?

**Expected thinking:**

No, unless the failed test is intentionally non-blocking and the organization has explicitly defined that behavior. Normally, failed required tests should block deployment.

---

### Scenario 2

> Your application works in development but fails in production. What would you investigate?

Think about:

```text
Configuration
Environment variables
Dependencies
Infrastructure
Network
Permissions
Database
Secrets
Artifact/version
```

Don't immediately say:

> "Restart the server."

That's poor troubleshooting.

---

### Scenario 3

> A developer pushed code, but the pipeline didn't start. What would you check?

Think:

```text
Git push
   ↓
Webhook/trigger
   ↓
CI server
   ↓
Pipeline configuration
   ↓
Runner/agent
```

---

# 🧠 One principle to remember

The most important CI/CD concept from today's lesson is:

> **Automate the path from code to a validated, versioned artifact and then safely promote that artifact toward production.**

That's the foundation we'll build Jenkins and GitHub Actions on.

---

## Git progress

```text
Phase 0 — DevOps Fundamentals

[✅] Lesson 1 — What is DevOps?
[✅] Lesson 2 — SDLC, Agile & DevOps Lifecycle
[✅] Lesson 3 — CI/CD Fundamentals
[ ] Lesson 4 — DevOps Tools & Their Roles
[ ] Lesson 5 — Environments, Releases & Deployment Strategies
[ ] Phase 0 Interview Revision
```

### Next lesson

**Lesson 4 — DevOps Tools: Git, Jenkins, Docker, Kubernetes, Terraform, Ansible, AWS, Prometheus/Grafana**

We'll understand **what each tool actually does, why it exists, where it fits in the lifecycle, and how they connect together**. Then we'll do the interview questions.