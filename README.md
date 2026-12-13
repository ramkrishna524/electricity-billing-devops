# Utility Billing End-to-End DevOps Project

A Spring Boot and MySQL utility billing application, currently supporting electricity consumption tracking and bill generation, with an automated AWS deployment pipeline and a local Kubernetes monitoring environment.

## Project objectives

- Automate application builds, tests, container image publishing and deployment.
- Manage AWS infrastructure using Terraform.
- Demonstrate Kubernetes scaling, self-healing and persistent database storage.
- Monitor Kubernetes workloads using Prometheus and Grafana.

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub repository]
    B --> C[GitHub Actions: Maven build and tests]
    C --> D[Docker build]
    D --> E[Amazon ECR]
    C --> F[AWS Systems Manager Run Command]
    F --> G[Amazon EC2: Docker Compose]
    E --> G
    G --> H[Spring Boot application]
    H --> I[MySQL persistent volume]
    B --> J[Terraform workflow]
    J --> K[AWS infrastructure]
    J --> L[S3 remote state]
    E --> M[Local Docker Desktop Kubernetes]
    M --> N[3 application replicas]
    N --> O[MySQL with PVC]
    M --> P[Metrics exporters]
    P --> Q[Prometheus]
    Q --> R[Grafana]
```

The AWS and local Kubernetes deployments are separate environments. GitHub Actions deploys to EC2; the Kubernetes deployment is managed manually using manifests and ECR images.

## Technology stack

| Area | Technology |
| --- | --- |
| Application | Java 17, Spring Boot, Maven |
| Database | MySQL 8.0 |
| Version control | Git, GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker, Docker Compose |
| Cloud | AWS EC2, ECR, IAM, SSM, S3, VPC |
| Infrastructure as code | Terraform |
| Orchestration | Kubernetes, kubectl, Docker Desktop |
| Monitoring | Helm, Prometheus, Grafana, Node Exporter, Kube State Metrics |

## CI/CD workflow

The application workflow runs Maven verification with a MySQL service. On pushes to `main` that trigger the workflow, it authenticates to AWS using GitHub OIDC, builds a Docker image, publishes it to ECR with the Git commit SHA as its tag, and deploys it to EC2 using SSM Run Command.

The EC2 deployment pulls the new image, updates the application container through Docker Compose and checks the application endpoint with retries. SSH-based deployment was replaced with SSM, and SSH ingress was removed. Changes limited to `k8s/**` or `docs/**` are excluded from the application workflow.

## AWS infrastructure

Terraform manages the EC2 instance and its security group, using existing VPC, subnet and IAM instance profile resources. Terraform state is stored remotely in S3. A separate GitHub Actions workflow performs Terraform formatting checks, validation, planning and application on eligible main-branch changes.

The EC2 instance uses an IAM role for SSM access and ECR image pulls. GitHub Actions uses OIDC rather than stored AWS access keys. The application listens on port 8081. The EC2 instance must be running for application deployment to succeed.

## Kubernetes deployment

The application was deployed to a local Docker Desktop Kubernetes cluster in the `electricity-billing` namespace.

| Resource | Configuration |
| --- | --- |
| Application Deployment | 3 replicas, readiness and liveness probes |
| Application Service | NodePort 30081, application port 8081 |
| MySQL Deployment | 1 replica, Recreate strategy |
| MySQL Service | ClusterIP, port 3306 |
| Database storage | 2 GiB PersistentVolumeClaim |
| Configuration | ConfigMap and Kubernetes Secrets |
| Container registry | Amazon ECR with image pull secret |

Scaling, application pod replacement and database persistence across MySQL pod recreation were tested. The PVC provides local persistence, not protection against loss of the entire cluster or host disk.

## Monitoring and observability

The `kube-prometheus-stack` Helm chart (version 96.2.1) is installed in the `monitoring` namespace. Prometheus collects Kubernetes metrics, and Grafana visualizes them in the **Electricity Billing Monitoring** dashboard.

The dashboard includes pod CPU usage, pod memory working set, available deployment replicas and pod restart counts. Custom PromQL queries accommodate pod-level metrics exposed by Docker Desktop. Node Exporter mount propagation was adjusted to resolve a container startup failure.

Prometheus uses a 30-second scrape interval, one-day retention and a 1 GB retention size setting. Grafana dashboard JSON and Helm values are version-controlled. Alertmanager is disabled. Kube Proxy metrics were inaccessible in the local environment; other tested scrape targets were healthy.

## Repository structure

```text
.
├── .github/workflows/
│   ├── ci.yml
│   └── terraform.yml
├── src/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── main.tf
├── variables.tf
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── mysql-pvc.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── app-deployment.yaml
│   ├── app-service.yaml
│   └── monitoring/
│       ├── values.yaml
│       └── electricity-billing-dashboard.json
└── docs/
```

## Getting started

Prerequisites: Java 17, Docker with Compose, AWS CLI with authorized credentials, Terraform, kubectl, a running Kubernetes cluster and Helm. AWS resources and permissions must be configured for your own account. Existing manifests and workflows contain environment-specific AWS identifiers that must be adapted for a different account.

Clone the repository:

```bash
git clone https://github.com/ramkrishna524/electricity-billing-devops.git
cd electricity-billing-devops
```

### Local Docker Compose deployment

Configure `DB_PASSWORD` and `IMAGE_TAG` in an untracked `.env` file. Authenticate Docker to the ECR registry configured in `docker-compose.yml`, and ensure the chosen image tag exists.

```bash
docker compose up -d
docker compose ps
curl http://localhost:8081/
```

### Terraform

Configure the S3 backend, AWS provider credentials and account-specific infrastructure references before running Terraform. Review the plan before applying any changes; provisioning may incur AWS charges.

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

### Local Kubernetes

Create the namespace and secrets before deploying workloads. Use Bash and an AWS identity authorized to pull the configured ECR image.

```bash
kubectl apply -f k8s/namespace.yaml
read -rs -p 'MySQL password: ' DB_PASSWORD; echo
kubectl create secret generic mysql-secret \
  --from-literal=DB_PASSWORD="$DB_PASSWORD" -n electricity-billing
unset DB_PASSWORD

ECR_REGISTRY=441356678868.dkr.ecr.ap-south-1.amazonaws.com
kubectl create secret docker-registry ecr-secret \
  --docker-server="$ECR_REGISTRY" --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-1)" \
  -n electricity-billing

kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/mysql-pvc.yaml
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/mysql-service.yaml
kubectl rollout status deployment/mysql -n electricity-billing
kubectl apply -f k8s/app-deployment.yaml
kubectl apply -f k8s/app-service.yaml
kubectl rollout status deployment/electricity-billing-app -n electricity-billing
kubectl get pods -n electricity-billing
```

Access the application at `http://localhost:30081/` on Docker Desktop, or use port forwarding if needed. ECR authentication tokens expire after 12 hours; refresh the pull secret when necessary. For an existing MySQL PVC, use the password originally configured for that database.

### Install monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --version 96.2.1 --namespace monitoring --create-namespace \
  -f k8s/monitoring/values.yaml --wait --timeout 10m
kubectl get pods -n monitoring
```

Run these port-forward commands in separate terminals:

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

Retrieve the Grafana admin password locally using the Kubernetes Secret; never commit or share it.

```bash
kubectl get secret monitoring-grafana -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Import `k8s/monitoring/electricity-billing-dashboard.json` using Grafana's compatible dashboard import interface and select the Prometheus data source if prompted. Import into a fresh instance has not yet been tested.

## Implementation documentation

See the [docs directory](docs/) for implementation references, troubleshooting notes and interview preparation material.

## Scope and limitations

This is a learning and demonstration project, not a production-ready billing platform. Kubernetes runs locally rather than on EKS. Application-level Actuator/Micrometer instrumentation, alert notifications and persistent monitoring storage are not implemented. The EC2 application port is publicly accessible in the demonstration configuration; production deployment would require tighter access controls, TLS, dedicated database credentials and additional resilience measures. Terraform uses existing supporting resources and the deployment workflow references a specific EC2 instance. AWS resources can incur charges even when EC2 is stopped.

## AWS Resource and Cost Review

To minimize unnecessary cloud expenses, the EC2 instance was stopped after successful deployment and CI/CD verification.

| AWS Resource | Status / Cost Consideration |
|---|---|
| EC2 Instance | Stopped; no compute charges while stopped |
| EBS Volume | Retained; storage charges may apply |
| Amazon ECR | Docker images retained; storage charges may apply |
| Amazon S3 | Terraform remote state retained; minimal usage expected |
| IAM | Roles and policies retained; no additional charges |
| Security Groups | Retained; no direct charges |
| Default VPC | Retained; no direct VPC charges |

### Cost Optimization Measures

- Stop EC2 when the application is not required.
- Use local Kubernetes through Docker Desktop instead of a paid AWS EKS cluster.
- Run Prometheus and Grafana locally.
- Exclude documentation and Kubernetes configuration changes from application CI/CD triggers.
- Retain existing infrastructure for future demonstrations and interviews.

Actual AWS charges depend on resource usage, pricing and applicable account credits. No AWS resources were deleted during project closure.

## Author

Ramakrishna Reddy — [GitHub](https://github.com/ramkrishna524)
