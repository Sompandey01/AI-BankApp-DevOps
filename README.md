<div align="center">

# DevSecOps Banking Application

A high-performance, containerized financial platform built with Spring Boot 3, Java 21, and integrated Contextual AI. This project implements a secure "DevSecOps Pipeline" using GitHub Actions, OIDC authentication, and AWS managed services.

[![Java Version](https://img.shields.io/badge/Java-21-blue.svg)](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.1-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-orange.svg)](.github/workflows/devsecops-main.yml)
[![AWS OIDC](https://img.shields.io/badge/Security-OIDC-red.svg)](#phase-2-security-and-identity-configuration)

</div>

![dashboard](screenshots/1.png)

## Table of Contents

1. [Project Structure](#project-structure)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [CI/CD and Security Pipeline](#cicd-and-security-pipeline)
5. [Deployment Option A: AWS EC2 + Docker Compose](#deployment-option-a-aws-ec2--docker-compose)
6. [Deployment Option B: Amazon EKS with Terraform, Helm and Argo CD](#deployment-option-b-amazon-eks-with-terraform-helm-and-argo-cd)
7. [Observability](#observability)
8. [Reliability and Security Hardening](#reliability-and-security-hardening)
9. [Load Testing and Rollback Demo](#load-testing-and-rollback-demo)
10. [Operational Verification](#operational-verification)
11. [Credits](#credits)

## Project Structure

```
.
├── src/                     Spring Boot 3 application (Java 21)
├── Dockerfile               Multi-stage build, non-root runtime user
├── docker-compose.yml       Local run: app + MySQL + Ollama
├── .github/workflows/       CI/CD: ci.yml, build.yml, cd.yml, devsecops-main.yml
├── terraform/               VPC, EKS, EBS CSI driver and ECR (S3 state with native locking)
├── helm/bankapp/            Helm chart: app, MySQL, Ollama, HPA, PodDisruptionBudget
├── k8s/
│   ├── app/                 The same app as plain manifests (kind/minikube, or no Helm)
│   └── monitoring/          PodMonitor, alert rules, Grafana dashboard
├── argocd/                  App-of-apps: chart, metrics-server, Prometheus stack, monitoring
├── loadtest/                k6 load test and a results template
├── docs/                    EKS runbook and rollback demo
├── scripts/                 Ollama setup script
└── Makefile                 make up / status / loadtest / down
```

## Architecture

The same application can be deployed two ways. Both are driven by the same GitHub Actions pipeline.

### Option A: AWS EC2 + Docker Compose

```mermaid
graph TD
    subgraph "External Control Plane"
        GH[GitHub Actions]
        User[User Browser]
    end

    subgraph "AWS Infrastructure (VPC)"
        subgraph "Application Tier"
            AppEC2[App EC2 - Ubuntu/Docker]
            DB[(MySQL 8.0 Container)]
        end

        subgraph "Artificial Intelligence Tier"
            Ollama[Ollama EC2 - AI Engine]
        end

        subgraph "Identity & Secrets"
            Secrets[AWS Secrets Manager]
            OIDC[IAM OIDC Provider]
        end

        subgraph "Registry"
            ECR[Amazon ECR]
        end
    end

    GH -->|1. OIDC Authentication| OIDC
    GH -->|2. Push Scanned Image| ECR
    GH -->|3. SSH Orchestration| AppEC2
    GH -->|4. DAST Scan| AppEC2
    
    User -->|Port 8080| AppEC2
    AppEC2 -->|JDBC Connection| DB
    AppEC2 -->|REST Integration| Ollama
    AppEC2 -->|Runtime Secrets| Secrets
    AppEC2 -->|Pull Image| ECR
```

### Option B: Amazon EKS with GitOps

```mermaid
graph LR
    Dev[Developer push] --> GH[GitHub Actions<br/>9 security gates]
    GH -->|OIDC| ECR[Amazon ECR]
    GH -->|commit image tag| Git[(Git: helm/bankapp/values.yaml)]
    Git --> Argo[Argo CD in EKS]
    Argo --> App[BankApp pods<br/>HPA 2-5]
    Argo --> Mon[Prometheus + Grafana]
    App --> DB[(MySQL StatefulSet)]
    App --> AI[Ollama]
    NLB[AWS Network Load Balancer] --> App
    Mon -.scrapes :9090.-> App
```

CI never touches the cluster. The pipeline writes the new image tag to Git, and Argo CD syncs it.

## Technology Stack

| Area | Tools |
| :--- | :--- |
| Application | Java 21, Spring Boot 3.4.1, Spring Security, Thymeleaf, MySQL 8.0, Ollama (TinyLlama) |
| Containers | Docker (multi-stage build, non-root user), Docker Compose |
| CI/CD and security | GitHub Actions, GitHub OIDC, Gitleaks, Checkstyle, Semgrep, OWASP Dependency-Check, Trivy, OWASP ZAP |
| AWS | EC2, ECR, VPC, IAM OIDC, Secrets Manager, EKS, EBS CSI driver, Network Load Balancer |
| Infrastructure as code | Terraform (modules for VPC and EKS, S3 backend with native state locking) |
| Kubernetes | Helm, Kustomize, HPA, PodDisruptionBudget, readiness/liveness/startup probes |
| GitOps | Argo CD (app-of-apps, automated sync, self-heal) |
| Observability | Prometheus, Grafana, Alertmanager (kube-prometheus-stack), Spring Boot Actuator and Micrometer |
| Testing | k6 load test |

---

## CI/CD and Security Pipeline

The DevSecOps lifecycle is orchestrated through the [DevSecOps Main Pipeline](.github/workflows/devsecops-main.yml), which securely sequences three modular workflows: [CI](.github/workflows/ci.yml), [Build](.github/workflows/build.yml), and [CD](.github/workflows/cd.yml). Together they enforce **9 sequential security gates** before any code reaches production. Every `git push` to the `main` or `devsecops` branch triggers the full pipeline automatically.

| Gate | Job | Tool | Action |
| :---: | :--- | :--- | :--- |
| 1 | `gitleaks` | Gitleaks | **Strict**: Fails if any secrets are found in history. |
| 2 | `lint` | Checkstyle | **Audit**: Reports style violations but doesn't block (Google Style). |
| 3 | `sast` | Semgrep | **Strict**: Scans code for vulnerabilities. Fails on findings. |
| 4 | `sca` | OWASP Dependency Check | **Strict**: Fails if any dependency has CVSS > 7.0. |
| 5 | `build` | Maven | Standard build and test stage. |
| 6 | `image_scan` | Trivy | **Strict**: Scans Docker image layers. Fails on any High/Critical CVE. |
| 7 | `push_to_ecr` | Amazon ECR | Pushes the verified image to AWS ECR using OIDC. |
| 8 | `deploy` | SSH / Docker Compose | Fetches secrets from AWS Secrets Manager and recreates the container. |
| 9 | `dast` | OWASP ZAP | **Audit Mode**: Comprehensive scan that reports findings as artifacts, but does not block the pipeline. |
| + | `gitops-bump` | GitHub Actions | Runs after the build gates pass. Writes the new image tag to `helm/bankapp/values.yaml` (and `k8s/app`) so Argo CD deploys it to EKS. |

All scan reports (OWASP, Trivy, ZAP) are uploaded as downloadable **Artifacts** in each GitHub Actions run, YOu can look into the **Artifacts**.

- CI/CD

   ![github-actions](screenshots/16.png)

- Artifacts

   ![artifacts](screenshots/26.png)
   
---

## Deployment Option A: AWS EC2 + Docker Compose

### Phase 1: AWS Infrastructure Initialization

1. **Container Registry (ECR)**:

   - Establish a private ECR repository named `devsecops-bankapp`.

      ![ECR](screenshots/2.png)

2. **Application Server (EC2)**:

   - Deploy an Ubuntu 22.04 instance with below `User Data`.

      ```bash
      #!/bin/bash

      sudo apt update 
      sudo apt install -y docker.io docker-compose-v2 jq
      sudo usermod -aG docker ubuntu
      sudo newgrp docker
      sudo snap install aws-cli --classic
      ```

   - Configure Security Group to open inbound rule for Port 22 (Management) and Port 8080 (Service).

      > Better to give `name` to Security Group created.

   - Create an IAM Instance Profile(IAM EC2 role) containing permissions:
     - `AmazonEC2ContainerRegistryPowerUser`
     - `AWSSecretsManagerClientReadOnlyAccess`

        ![Permissions](screenshots/3.png)

   - Attach it to Application EC2. Select EC2 -> Actions -> Security -> Modify IAM role -> Attach created IAM role.

      ![IAM role](screenshots/4.png)
   
   - Connect to EC2 Instance and Run below command to check whether IAM role is working or not.

      ```bash
      aws sts get-caller-identity
      ```

      You will get your account details with IAM role assumed.

3. **AI Engine Tier (Ollama)**:
   - Deploy a dedicated Ubuntu EC2 instance.
   - Open Inbound Port `11434` from the Application EC2 Security Group.

      > Better to give `name` to Security Group created.
    
      ![ollama-sg](screenshots/8.png)

   - Automate initialization using the [ollama-setup.sh](scripts/ollama-setup.sh) script via EC2 User Data.
    
      ![user-data](screenshots/9.png)

   - Verify the AI engine is responsive and the model is pulled in `AI engine EC2`:

     ```bash
     ollama list
     ```

      ![ollama-list](screenshots/21.png)

---

### Phase 2: Security and Identity Configuration

The deployment pipeline utilizes OpenID Connect (OIDC) for secure, keyless authentication between GitHub and AWS.

1. **IAM Identity Provider**:
   - Provider URL: `https://token.actions.githubusercontent.com`
   - Audience: `sts.amazonaws.com`

      ![identity-provider](screenshots/10.png)

2. **Deployment Role**:
   - Click on created `Identity provider`
   - Asign & Create a role named `GitHubActionsRole`.
   - Enter following details:
      - `Identity provider`: Select created one.
      - `Audience`: Select created one.
      - `GitHub organization`: Your GitHub Username or Orgs Name where this repo is located.
      - `GitHub repository`: Write the Repository name of this project. `(e.g, DevSecOps-Bankapp)`
      - `GitHub branch`: branch to use for this project `(e.g, devsecops)`
      - Click on `Next`

      ![role](screenshots/11.png)

   - Assign `AmazonEC2ContainerRegistryPowerUser` permissions.

      ![iam permission](screenshots/12.png)

   - Click on `Next`, Enter name of role and click on `Create role`.

      ![iam role](screenshots/13.png)

---

### Phase 3: Secrets and Pipeline Configuration

#### 1. AWS Secrets Manager
Create a secret named `bankapp/prod-secrets` in `Other type of secret` with the following key-value pairs:

| Secret Key | Description | Sample/Default Value |
| :--- | :--- | :--- |
| `DB_HOST` | The MySQL container service name | `db` |
| `DB_PORT` | The database port | `3306` |
| `DB_NAME` | The application database name | `bankappdb` |
| `DB_USER` | The database username | `bankuser` |
| `DB_PASSWORD` | The database password | `Test@123` |
| `OLLAMA_URL` | The private URL for the AI tier | `http://<PRIVATE-IP>:11434` |

![aws-ssm](screenshots/14.png)

#### 2. GitHub Repository Secrets
Configure the following Action Secrets within your GitHub repository settings:

| Secret Name | Description |
| :--- | :--- |
| `AWS_ROLE_ARN` | The ARN of the `GitHubActionsRole` |
| `AWS_REGION` | The AWS region where resources are deployed |
| `AWS_ACCOUNT_ID` | Your 12-digit AWS account number |
| `ECR_REPOSITORY` | The name of the ECR repository (`devsecops-bankapp`) |
| `EC2_HOST` | The public IP address of the Application EC2 |
| `EC2_USER` | The SSH username (default is `ubuntu`) |
| `EC2_SSH_KEY` | The content of your private SSH key (`.pem` file) |
| `NVD_API_KEY` | Free API key from [nvd.nist.gov](https://nvd.nist.gov/developers/request-an-api-key) for OWASP SCA scans |

> **Note**: The `NVD_API_KEY` raises the NVD API rate limit from ~5 requests/30s to 50 requests/30s, reducing the OWASP Dependency Check scan time from 30+ minutes to under 8 minutes. Without it the SCA job will time out.

#### Obtaining the NVD API Key

**Step 1: Request the API Key**
- Go to [https://nvd.nist.gov/developers/request-an-api-key](https://nvd.nist.gov/developers/request-an-api-key).
- Enter your `Organzation name`, `email address`, and select `organization type`.
- Accept **Terms of Use** and Click **Submit**.

   ![request](screenshots/22.png)

**Step 2: Activate the API Key**
- Check your email inbox for a message from `nvd-noreply@nist.gov`.

   ![email](screenshots/25.png)

- Click the **activation link** in the email.
- Enter `UUID` provided in email and Enter `Email` to activate
- The link confirms your key and marks it as active.  

   ![api-activate](screenshots/23.png)

**Step 3: Get the API Key**
- After clicking the activation link, the page will generate your API key.
- Copy and save it securely.

   ![api-key](screenshots/24.png)

**Step 4: Add as GitHub Secret**
- Go to your repository on GitHub.
- Navigate to **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
- Name: `NVD_API_KEY`
- Value: Paste the copied API key.
- Click **Add Secret**.

![github-secret](screenshots/15.png)

---

## Deployment Option B: Amazon EKS with Terraform, Helm and Argo CD

The repository includes everything needed to run the application on Kubernetes. See
[docs/EKS-GITOPS.md](docs/EKS-GITOPS.md) for the full runbook.

| Step | What | Where |
| :---: | :--- | :--- |
| 1 | Create the Terraform state bucket (S3-native locking, no DynamoDB) | `terraform/bootstrap/` |
| 2 | Create the VPC, EKS cluster with a managed node group, EBS CSI driver and ECR repository | `terraform/` |
| 3 | Install Argo CD and apply the app-of-apps | `argocd/app-of-apps.yaml` |
| 4 | Argo CD deploys the Helm chart, metrics-server and the monitoring stack | `helm/bankapp/`, `argocd/apps/` |
| 5 | Every push that passes the security gates updates the image tag in Git, and Argo CD syncs it | `gitops-bump` job |

```bash
export MYSQL_ROOT_PASSWORD='<strong>' MYSQL_PASSWORD='<strong>'
make up        # bucket -> cluster -> Argo CD -> secret -> GitOps
make status
make down      # always tear down when finished (EKS, NAT and the load balancer cost money)
```

Required GitHub secrets: `AWS_ROLE_ARN`, `AWS_REGION`, `AWS_ACCOUNT_ID`, `ECR_REPOSITORY`.
For running without Helm (for example on kind or minikube), use the plain manifests in `k8s/app/`.

---

## Observability

- The app exposes Spring Boot Actuator health and Prometheus metrics on an **internal management port (9090)**.
  That port is not exposed by the public load balancer.
- A Prometheus `PodMonitor` scrapes `/actuator/prometheus` every 15 seconds.
- The Grafana dashboard **BankApp Overview** shows request rate, 5xx rate, JVM heap per pod, and ready replicas against the HPA maximum.
- Alert rules: `BankAppDown`, `BankAppHigh5xxRate`, `BankAppPodRestarting`, `BankAppHpaAtMax`.
  Alertmanager has no receiver configured by default; the runbook shows how to add Slack.

## Reliability and Security Hardening

| Area | What is configured |
| :--- | :--- |
| Autoscaling | HPA on CPU (target 70%), 2 to 5 replicas, 5-minute scale-down stabilization |
| Health | Startup, liveness and readiness probes; readiness also checks database health |
| Rollouts | Rolling update with `maxUnavailable: 0` and a 300 s progress deadline, so a bad image never replaces working pods |
| Availability | PodDisruptionBudget (`minAvailable: 1`) and zone topology spread |
| Container security | Non-root user, read-only root filesystem, all Linux capabilities dropped, seccomp `RuntimeDefault` |
| Secrets | No secrets in Git: the pipeline uses OIDC to AWS, and the cluster secret is created at deploy time |
| Drift | Argo CD `selfHeal` reverts manual changes to match Git |
| Registry | ECR with immutable tags, scan on push and a lifecycle policy |

## Load Testing and Rollback Demo

- **Load test:** [`loadtest/`](loadtest/README.md) contains a k6 script that registers users, logs in and makes
  deposits (BCrypt makes it CPU-heavy), so the HPA has real work to react to. Record your own numbers in
  `loadtest/results-template.md`.
- **Rollback demo:** [`docs/ROLLBACK-DEMO.md`](docs/ROLLBACK-DEMO.md) breaks a release on purpose, shows the previous
  pods keep serving traffic, and recovers with `git revert`.

---

## Operational Verification

- **Process Status**: `docker ps`

  ![docker ps](screenshots/19.png)

- **Application Working**:

  ![app](screenshots/20.png)

- **Database Connectivity**: 

  ```bash
  docker exec -it db mysql -u <USER> -p bankappdb -e "SELECT * FROM accounts;"
  ```

  ![mysql-result](screenshots/17.png)

  > **ZAP** is automatically created by **DAST - OWASP ZAP Baseline Scan** job in [cd.yml](.github/workflows/cd.yml). Read more about it(How, Why it does) on google...

- **Network Validation**: 

  ```bash
  nc -zv <OLLAMA-PRIVATE-IP> 11434
  ```

  ![ollama-success](screenshots/18.png)

---

## Credits

This project is based on the open-source **AI-BankApp-DevOps** by **TrainWithShubham** (MIT licensed).
The additions in this fork are the Terraform stack, the Helm chart, the Argo CD GitOps setup, the Prometheus and
Grafana monitoring, the k6 load test, the rollback demo and the `gitops-bump` pipeline job.

<div align="center">

Happy Learning

**TrainWithShubham**  

</div>
