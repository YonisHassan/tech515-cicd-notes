# CI/CD: Continuous Integration and Continuous Deployment

## Overview

As mentioned in the title CI/CD stands for Continuous Integration and Continuous Deployment/Delivery. It's a set of practices that enable teams to deliver code changes more frequently and reliably by automating the build, test, and deployment processes. CI/CD helps reduce manual errors, improve code quality, and accelerate the development lifecycle.

## Core Concepts

### Continuous Integration (CI)

Continuous Integration (CI) is the practice of automatically integrating code changes from multiple contributors into a shared repository several times a day. Each integration is verified by an automated build and automated tests to detect integration errors as quickly as possible.

# Continuous Delivery (CD)

Continuous Delivery (CD) is the practice of automatically deploying code changes to a staging or production environment after passing automated tests. It ensures that code is always in a deployable state.

### Continuous Deployment (CD)

Continuous Deployment to ensure code quality before merging into the main branch

## Continuous Delivery (CD) vs Continuous Deployment (CD)

### Benefits of CI

- Early detection of bugs and integration issues
- Improved code quality through automated testing
- Faster development cycles and quicker feedback loops
- Reduces costs
- Helps maintain a stable and functional codebase

### Benefits of Continuous Delivery (CD)

- Ensures that software can be reliably released at any time
- Produces deployment-ready artifacts that can be deployed to production at any time
- Provides more control with manual approval gates for production deployment

### Benefits of Continuous Deployment (CD)

- Automatically deploys code changes to production as soon as they pass all tests
- Reduces the time between code completion and release to users
- Minimizes manual intervention, reducing the risk of human error during deployment
- Accelerates time-to-market

## Best Practices

### CI Best Practices

- Commit code frequently to the shared repository (at least daily)
- Maintain a single source of truth for your codebase
- Automate the build process to catch errors early
- Keep the build fast (ideally under 10 minutes)
- Write comprehensive unit and integration tests
- Run tests automatically on every commit
- Fix broken builds immediately to maintain code stability
- Use feature branches for new features before merging to main
- Code reviews before merging to ensure quality
- Monitor and log all CI/CD activities for troubleshooting
* **Continuous Delivery**: Automated testing and staging; manual approval required for production deployment.
* **Continuous Deployment**: Fully automated; code goes directly to production after passing all tests without manual approval.
* Continuous Delivery provides more control, while Continuous Deployment accelerates time-to-market.

## CI/CD Pipeline Stages

### Build
* Compile source code from the repository.
* Resolve dependencies and build artifacts.
* Generate executable or deployable packages.
* Run static code analysis and linting.
* Produce build reports and logs.

### Test
* Unit testing: Test individual components and functions.
* Integration testing: Test how different components work together.
* Functional testing: Verify that features work as expected.
* Performance testing: Ensure the application meets performance requirements.
* Security testing: Scan for vulnerabilities and security issues.
* Run tests in parallel to reduce pipeline execution time.

### Deploy
* Deploy to staging environment for testing.
* Run smoke tests to verify deployment success.
* Deploy to production environment.
* Perform health checks and monitoring.
* Enable rollback capabilities in case of failures.
* Update load balancers and DNS if needed.

**Overview:**
Jenkins is an open-source automation server written in Java used for continuous integration and continuous delivery (CI/CD). It supports version control tools such as Git, SVN, and Mercurial, and build tools such as Maven, Gradle, and Ant.

**Key Features:**
- Distributed builds across multiple machines (master-agent architecture)
- Pipeline as Code: Define pipelines in Jenkinsfile for version control
- Extensive plugin ecosystem (over 1800 plugins available)
- Declarative and Scripted pipelines
- Support for containerized workloads (Docker integration)
- Blue Ocean UI for better pipeline visualization
- Built-in security features and role-based access control
- Email notifications and integration with third-party tools

### GitHub Actions

**Overview:**
Native CI/CD solution built into GitHub.

**Key Features:**
- Uses YAML configuration files (.github/workflows)
- Triggers on GitHub events (push, pull request, schedule, etc.)
- Free tier with generous action minutes
- Supports matrix builds and parallel jobs
- Large marketplace of pre-built actions
- Direct integration with GitHub repositories and issues

### GitLab CI/CD

**Overview:**
Native CI/CD platform integrated with GitLab.

**Key Features:**
- Uses .gitlab-ci.yml for pipeline configuration
- Supports shared runners and self-hosted runners
- Built-in container registry and artifact management
- Advanced pipeline features like artifacts, caching, and dependencies
- Includes deployment boards and environment tracking
- Strong focus on security and compliance features

### Azure DevOps

**Overview:**
Microsoft's comprehensive platform for CI/CD and project management.

**Key Features:**
- Includes Azure Pipelines for CI/CD, Azure Repos for version control, and Azure Artifacts
- Supports both YAML and visual pipeline editors
- Integrates seamlessly with Azure cloud services
- Supports multi-stage pipelines with approval gates
- Advanced analytics and reporting capabilities

## Infrastructure as Code (IaC)

Infrastructure as Code treats infrastructure (servers, networks, databases) as code that can be versioned and automated.

**Tools:** Terraform, CloudFormation, Bicep, Ansible, Chef, Puppet

**Benefits:**
- Reproducibility
- Version control
- Faster deployments
- Easier disaster recovery
- Enables infrastructure changes to be reviewed and tested like code
- Crucial for automating environment provisioning in CI/CD pipelines

## Containerization and CI/CD

Containers (Docker) encapsulate applications with their dependencies for consistent deployment across environments.

**Key Points:**
- Docker images are built as part of the CI pipeline
- Container registries (Docker Hub, ECR, ACR) store and manage images
- Container orchestration (Kubernetes) automates deployment, scaling, and management
- Containers enable microservices architecture and improve scalability
- Faster deployments and easier rollbacks with containerized applications

## Security in CI/CD (DevSecOps)

- Integrate security scanning into the CI/CD pipeline from the start (Shift Left)
- Secret management: Store API keys and credentials securely, not in repositories
- Dependency scanning: Regularly scan for vulnerable packages and libraries
- Static Application Security Testing (SAST): Analyze code for security vulnerabilities
- Dynamic Application Security Testing (DAST): Test running applications for security issues
- Container image scanning: Check for vulnerabilities in Docker images
- Code signing and artifact verification ensure authenticity
- Regular security audits and compliance checks

## Monitoring and Feedback

- Set up application monitoring to track performance and errors in production
- Implement logging and centralized log aggregation (ELK Stack, Splunk)
- Use APM (Application Performance Monitoring) tools for detailed insights
- Set up alerts for critical issues and performance degradation
- Create dashboards to visualize key metrics
- Implement distributed tracing for microservices
- Gather user feedback and metrics to inform development decisions
- Use monitoring data to improve CI/CD pipeline efficiency

## Common CI/CD Patterns

- **Trunk-Based Development**: Developers work on short-lived feature branches merged to main frequently
- **Feature Flags**: Toggle features on/off without redeploying code
- **Blue-Green Deployment**: Run two identical production environments; switch traffic between them for zero-downtime deployments
- **Canary Releases**: Gradually roll out changes to a percentage of users to detect issues early
- **Rolling Deployments**: Update instances gradually without taking the service offline
- **GitOps**: Use Git as the single source of truth for infrastructure and application configurations

## Why Build a CI/CD Pipeline?

- Reduces manual errors and increases deployment frequency
- Enables faster feedback loops and quicker bug fixes
- Improves code quality through automated testing
- Reduces time from development to production (faster time-to-market)
- Increases team productivity by automating repetitive tasks
- Enables rollback capabilities for quick recovery from failures
- Improves visibility and traceability of changes
- Reduces operational overhead and deployment risk
- Supports scaling development teams efficiently

## Troubleshooting CI/CD Pipelines

- Check pipeline logs for detailed error messages and stack traces
- Verify environment variables and secrets are properly configured
- Test build and deployment commands locally before running in the pipeline
- Ensure all dependencies are specified and available
- Check resource limits (memory, disk space, timeouts)
- Verify network connectivity and firewall rules for external dependencies
- Use step-by-step debugging to isolate failures
- Monitor pipeline performance and optimize slow stages
- Keep CI/CD tool and plugins updated to latest versions
- Implement comprehensive logging and monitoring for visibility
- Create rollback procedures for failed deployments
- Document common issues and solutions for team reference

---

# Hands-On Project: End-to-End CI/CD Pipeline

## Pipeline Overview
This documentation covers the full automated pipeline: from the initial code push on a development branch to the final deployment on a live production server.

**The Workflow:**

Local `dev` push → **GitHub Webhook** → **Job 1: Test** → **Job 2: Merge** → **Job 3: Deploy** → **Live EC2**

---

## 2. Job 1: CI Test (<yourname>-job1-ci-test)

### Purpose
Acts as the primary gatekeeper. This job pulls the latest code from the `dev` branch and runs the application's test suite.

### Configuration
* **SCM:** Git
* **Repository URL:** `https://github.com/<your-username>/sparta-test-app-cicd.git`
* **Branch Specifier:** `*/dev`
* **Build Trigger:** GitHub hook trigger for GITScm polling.
* **Build Script:**
```bash
  cd app
  npm install
  npm test
```

---

## 3. Job 2: CI Merge (<yourname>-job2-ci-merge)

### Purpose
Once Job 1 passes, this job automates the integration of code into the production-ready `main` branch.

### Configuration
* **Build Trigger:** Build after `job1-ci-test` is stable.
* **SCM Additional Behaviours:**
  * Merge before build:
    * Name of repository: `origin`
    * Branch to merge to: `main`
* **Post-build Actions:**
  * Git Publisher: Push Only If Build Succeeds; Merge Results: `Enabled`.

---

## 4. Job 3: CD Deploy (<yourname>-job3-cd-deploy)

### Purpose
The final stage. It transfers the verified code from the Jenkins workspace to the AWS EC2 instance and restarts the application service.

### Infrastructure Setup

**Production EC2 Instance:**
- **OS:** Ubuntu 22.04 LTS
- **Runtime:** Node.js v20.x
- **Process Manager:** `pm2` installed globally (`npm install -g pm2`)

**Security Group Rules:**
- **Port 22 (SSH):** Restricted to Jenkins Server IP
- **Port 3000 (App):** Allowed from anywhere (0.0.0.0/0) for public access

### Jenkins Configuration

**SSH Credentials:**
To enable secure communication with AWS, configure a "Global Credential" in Jenkins:
- **Kind:** SSH Username with private key
- **ID:** `aws-ec2-key`
- **Username:** `ubuntu`
- **Private Key:** RSA Private Key (from your `.pem` file)

### Job Configuration

**Triggering:**
Job 3 is a downstream project of Job 2. It is configured to "Build after other projects are built," specifically watching `<yourname>-job2-ci-merge`. It only triggers if the merge build is **stable**.

**Deployment Logic:**
Deployment is executed via a shell script using `rsync` and `ssh`. This approach ensures that only the code tested and verified in the Jenkins workspace is deployed, preventing "out-of-sync" issues between GitHub and the live environment.

**Deployment Script (Execute Shell):**
```bash
# 1. Sync files from Jenkins workspace to EC2
# Archive mode, compressed, and bypassing strict host checking for automation
rsync -avz -e "ssh -o StrictHostKeyChecking=no" --exclude 'node_modules' --exclude '.git' . ubuntu@<YOUR_EC2_IP>:/home/ubuntu/app

# 2. Remote execution to restart the service
ssh -o StrictHostKeyChecking=no ubuntu@<YOUR_EC2_IP> << 'EOF'
    cd /home/ubuntu/app
    npm install
    # Restart the app or start it if it's not running
    pm2 delete sparta-app || true
    pm2 start app.js --name "sparta-app"
    pm2 save
EOF
```
* **ID:** `aws-ec2-key`
* **Username:** `ubuntu`
* **Private Key:** RSA Private Key (pasted from your `.pem` file).

---

## 3. Job Configuration

### Triggering
Job 3 is a downstream project of Job 2. It is configured to "Build after other projects are built," specifically watching `job2-ci`. It only triggers if the merge build is **stable**.

### Deployment Logic
Deployment is executed via a shell script using `rsync` and `ssh`. 

> **Note:** I avoided using `git clone` on the production server. This ensures that only the code tested and verified in the Jenkins workspace is deployed, preventing "out-of-sync" issues between GitHub and the live environment.

### Deployment Script (Execute Shell)
```bash
# 1. Sync files from Jenkins workspace to EC2
# Archive mode, compressed, and bypassing strict host checking for automation
rsync -avz -e "ssh -o StrictHostKeyChecking=no" --exclude 'node_modules' --exclude '.git' . ubuntu@<YOUR_EC2_IP>:/home/ubuntu/app

# 2. Remote execution to restart the service
ssh -o StrictHostKeyChecking=no ubuntu@<YOUR_EC2_IP> << 'EOF'
    cd /home/ubuntu/app
    npm install
    # Restart the app or start it if it's not running
    pm2 delete sparta-app || true
    pm2 start app.js --name "sparta-app"
    pm2 save
EOF

``` 

![Task Flow Chart](./jenkins_job_flow.png)
