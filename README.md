# Full CI/CD Pipeline: Terraform, Docker, Amazon ECR, EC2 and GitHub Actions

[![CI/CD](https://github.com/rulesmaaz-spec/full-cicd-pipeline/actions/workflows/deploy.yml/badge.svg)](https://github.com/rulesmaaz-spec/full-cicd-pipeline/actions/workflows/deploy.yml)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

An end-to-end, hands-off delivery pipeline. A single `git push` to `main` tests a Python app, builds a Docker image, pushes it to Amazon ECR and deploys it to an EC2 instance. The cloud infrastructure is provisioned entirely with Terraform, so the whole environment can be created or destroyed with one command.

**Live result:** `git push` → trigges workflow → tests pass → image built → pushed to ECR → container replaced on EC2 → serving traffic on port 80, in about **1 minute**.

---

## Table of Contents

1. [Architecture](#architecture)
2. [How the pipeline works](#how-the-pipeline-works)
3. [Tech stack](#tech-stack)
4. [Repository structure](#repository-structure)
5. [Infrastructure as Code](#infrastructure-as-code)
6. [Security decisions](#security-decisions)
7. [Proof it works](#proof-it-works)
8. [Run it yourself](#run-it-yourself)
9. [Key design decisions](#key-design-decisions)
10. [Roadmap](#roadmap)

---

## Architecture

![Architecture](docs/Architecture.png)


| Component | Role |
|---|---|
| **GitHub repo + Actions** | Source of truth and the CI/CD engine |
| **GitHub Secrets** | Holds AWS credentials and the SSH key, never stored in code |
| **Amazon ECR** | Private registry for Docker images |
| **EC2 (Ubuntu 22.04, t3.micro)** | Runs the Docker container |
| **IAM role + instance profile** | Lets EC2 pull from ECR with no stored credentials |
| **Security group** | SSH limited to one IP, HTTP open on port 80 |
| **Terraform** | Provisions every AWS resource above |

---

## How the pipeline works

```mermaid
flowchart LR
    A[git push to main] --> B[Install dependencies]
    B --> C[Run pytest]
    C --> D[Configure AWS credentials]
    D --> E[Login to ECR]
    E --> F[Build image, tag = commit SHA]
    F --> G[Push to ECR]
    G --> H[SSH into EC2]
    H --> I[Pull image from ECR]
    I --> J[Replace running container]
    J --> K[Live on port 80]
```

The workflow (`.github/workflows/deploy.yml`) has two dependent jobs. If the first fails, the second never runs, so a broken build can never reach the server.

**Job 1: `test-and-build`** (about 45 s)
1. Check out the code and set up Python
2. Install dependencies and run the `pytest` suite
3. Authenticate to AWS and log in to Amazon ECR
4. Build the Docker image, **tag it with the Git commit SHA**, and push it to ECR

**Job 2: `deploy`** (about 12 s)
1. SSH into the EC2 instance
2. Pull the exact image for this commit from ECR (authenticated through the instance's IAM role)
3. Stop the old container and start the new one

Because every image is tagged with its commit SHA, the version shown on the web page maps straight back to a Git commit. Rolling back means redeploying an older tag.

Sequence view of one full run:

![Sequence diagram](docs/pipeline-sequence.png)

---

## Tech stack

| Layer | Tools |
|---|---|
| Application | Python 3.11, Flask 3.0, Gunicorn 21.2 |
| Testing | pytest |
| Containerization | Docker (`python:3.11-slim-bookworm`) |
| Registry | Amazon ECR |
| Compute | Amazon EC2 (Ubuntu 22.04, t3.micro) |
| IaC | Terraform (AWS provider ~> 5.0) |
| CI/CD | GitHub Actions |
| Access control | AWS IAM, Security Groups, GitHub Secrets |
| Region | `ap-south-1` (Mumbai) |

---

## Repository structure

```
.
├── app/
│   ├── app.py              # Flask app with / and /health endpoints
│   ├── test_app.py         # pytest tests for both endpoints
│   ├── requirements.txt    # Pinned dependencies
│   └── Dockerfile          # Non-root image with HEALTHCHECK
├── terraform/
│   ├── main.tf             # ECR, security group, IAM, EC2
│   ├── variables.tf        # key_name, my_ip_cidr
│   └── terraform.tfvars    # Local values (not committed)
├── bootstrap/
│   └── main.tf             # S3 bucket + DynamoDB table for remote state
├── .github/workflows/
│   └── deploy.yml          # The CI/CD pipeline
└── docs/                   # Diagrams and screenshots
```

---

## Infrastructure as Code

Running `terraform apply` creates **6 resources**:

| Resource | Purpose |
|---|---|
| `aws_ecr_repository.app` | Private Docker registry (`full-cicd-capstone`) |
| `aws_security_group.web` | SSH (22) from my IP only, HTTP (80) from anywhere |
| `aws_iam_role.ec2_ecr` | Role the EC2 instance can assume |
| `aws_iam_role_policy_attachment.ec2_ecr_readonly` | Attaches `AmazonEC2ContainerRegistryReadOnly` |
| `aws_iam_instance_profile.ec2_ecr` | Connects the role to the instance |
| `aws_instance.app` | Ubuntu 22.04 server, with Docker installed via `user_data` |

The Ubuntu AMI is looked up with a `data "aws_ami"` source, so the code always picks the latest official Canonical image and never hardcodes an AMI ID.

**Remote state bootstrap.** The `bootstrap/` stack creates the backend that Terraform state lives in:
- S3 bucket with a random suffix for global uniqueness
- Versioning enabled, AES-256 encryption, all public access blocked
- DynamoDB table for state locking, so two applies can never run at once

Outputs after apply: `ec2_public_ip` and `ecr_repository_url`.

---

## Security decisions

- **Least privilege for registry access.** EC2 pulls images through an IAM role limited to ECR **read-only**. No AWS keys are stored on the server.
- **Restricted SSH.** Port 22 is open to a single `/32` address passed as a variable, not to the world.
- **Non-root container.** The image creates a dedicated system user with no login shell and runs the app as that user.
- **Production server.** Gunicorn runs the app, not Flask's development server.
- **Container health check.** The Dockerfile has a `HEALTHCHECK` that calls `/health`, so Docker marks an unhealthy container.
- **No secrets in code.** AWS credentials and the SSH key live in GitHub Secrets.
- **Pinned dependencies and slim base image.** Reproducible builds with a smaller attack surface.
- **Immutable, traceable releases.** Images are tagged with the commit SHA.
- **Protected Terraform state.** Versioned, encrypted S3 bucket with locking.

---

## Proof of works

**1. Infrastructure provisioned with Terraform** (6 added, 0 changed, 0 destroyed)

![Terraform apply](docs/terraform-output.png)

![Terraform state list](docs/terraform-resources.png)

**2. Pipeline run: both jobs green, total 1m 3s**

![Pipeline summary](docs/pipelinecapstone.png)

**3. `test-and-build` job: tests, ECR login, build and push**

![Test and build job](docs/testjob.png)

**4. `deploy` job: SSH deploy to EC2**

![Deploy job](docs/deployjon.png)

**5. Running EC2 instance and security group**

![EC2 instance](docs/ec2.png)

![Security group](docs/sgs.png)

**6. Live application, with the Git commit SHA as the version**

![Live app](docs/output.png)

![curl output](docs/terminal_output.png)

---

## Run it yourself

### Prerequisites
- AWS account and AWS CLI configured
- Terraform >= 1.6
- An existing EC2 key pair in `ap-south-1`
- A GitHub repository with Actions enabled

### 1. (Optional) Create the remote state backend

```bash
cd bootstrap
terraform init
terraform apply
# note the state_bucket and lock_table outputs
```

Then set the `bucket` value in the `backend "s3"` block of `terraform/main.tf`.

### 2. Provision the infrastructure

```bash
cd terraform
cat > terraform.tfvars <<EOF
key_name   = "your-key-pair-name"
my_ip_cidr = "YOUR.PUBLIC.IP/32"
EOF

terraform init
terraform apply
```

Note the `ec2_public_ip` and `ecr_repository_url` outputs.

### 3. Add GitHub repository secrets

Under **Settings → Secrets and variables → Actions**, add:

| Secret | Value |
|---|---|
| AWS access key ID | IAM user key with ECR push permission |
| AWS secret access key | Matching secret |
| EC2 host | The `ec2_public_ip` output |
| EC2 SSH private key | Private key of the key pair |

### 4. Deploy

```bash
git push origin main
```

Watch the run in the **Actions** tab, then verify:

```bash
curl http://<EC2_PUBLIC_IP>/health
# {"status":"healthy"}
```

### Run the app locally

```bash
cd app
pip install -r requirements.txt
pytest
docker build -t full-cicd-app .
docker run -p 5000:5000 full-cicd-app
```

### Tear down (avoid AWS charges)

```bash
cd terraform && terraform destroy
```

---

## Key design decisions

**Why tag images with the commit SHA instead of `latest`?** `latest` is mutable and hides which code is running. A SHA tag gives full traceability and an easy rollback path.

**Why an IAM instance profile instead of storing AWS keys on EC2?** Credentials on a server can leak or expire. A role provides short-lived credentials automatically and can be tightly scoped to read-only.

**Why remote state with locking?** Local state is a single point of failure and cannot be shared safely. S3 gives durability and versioning, DynamoDB prevents concurrent writes.

**Why make deploy depend on test-and-build?** The pipeline is a gate: nothing reaches the server unless tests pass and the image is safely in the registry.

**Why a data source for the AMI?** The code stays portable and always gets a current, official image.

---

## Flaws

Planned improvements, in priority order:

- [ ] Automated post-deploy smoke test against `/health` with automatic failure
- [ ] Static analysis (`flake8`), secret scanning (Gitleaks) and image vulnerability scanning (Trivy) as pipeline gates
- [ ] Replace long-lived AWS keys with GitHub OIDC and a short-lived assumed role
- [ ] HTTPS with an Application Load Balancer and ACM certificate
- [ ] Zero-downtime blue/green deployment
- [ ] Replace SSH deploys with AWS Systems Manager
- [ ] Migrate runtime to ECS or Kubernetes

---

## Author

**Mohammad Maaz**
Maaz GitHub: @rulesmaaz-spec · LinkedIn: www.linkedin.com/in/mohammad-maaz-805880402 · Email: mohammadmaaz90779@gmail.com Built as part of my DevOps journey.