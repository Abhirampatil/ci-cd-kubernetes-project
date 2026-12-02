# CI/CD Pipeline on AWS EC2: Jenkins + Docker + Kubernetes

An end-to-end CI/CD pipeline. A `git push` to `main` triggers Jenkins through a GitHub webhook, which builds a Docker image, pushes it to Docker Hub, deploys it to Kubernetes with a zero-downtime rolling update, and verifies the rollout. The EC2 host is managed with Terraform and helper scripts, and its changing public IP is handled automatically at boot.

## Architecture

```
Developer ──git push──▶ GitHub ──webhook──▶ Jenkins (EC2, :8080)
                                                │
                  ┌─────────────────────────────┼─────────────────────────────┐
                  ▼                             ▼                             ▼
           Docker build                  Push to Docker Hub          kubectl apply (k8s/)
        (tags: vN + latest)           (credentials via Jenkins)              │
                                                                             ▼
                                                      Kubernetes Deployment (2 replicas)
                                                                             │
                                                        NodePort Service ──▶ :30080
```

## Tech Stack

| Area | Tools |
|---|---|
| Application | Node.js 20, Express |
| Containerization | Docker, Docker Hub |
| CI/CD | Jenkins (declarative pipeline), GitHub webhooks |
| Orchestration | Kubernetes (Deployment + NodePort Service) |
| Infrastructure | AWS EC2, Terraform (AWS provider ~> 5.0) |
| Automation | Bash, PowerShell |

## Repository Structure

```
.
├── app/                      # Node.js / Express demo app
│   ├── server.js             # "/" page and "/health" endpoint
│   └── package.json
├── k8s/
│   ├── deployment.yaml       # 2 replicas, rolling update, probes, resource limits
│   └── service.yaml          # NodePort service (30080 -> 3000)
├── infra/terraform/
│   └── main.tf               # Start/stop the existing EC2 instance, outputs URLs
├── scripts/
│   ├── start.ps1             # Start EC2 via Terraform, wait for Jenkins
│   ├── stop.ps1              # Stop EC2 via Terraform (pauses compute billing)
│   └── update-ip-webhook.sh  # Boot-time: update Jenkins URL + GitHub webhook
├── Dockerfile
├── .dockerignore
└── Jenkinsfile               # The pipeline definition
```

## How the Pipeline Works

Defined in the [`Jenkinsfile`](./Jenkinsfile):

| # | Stage | What it does |
|---|---|---|
| 1 | **Checkout** | Pulls the latest code from the repository (`checkout scm`). |
| 2 | **Build Docker Image** | Builds `"DOCKERHUB USERNAME"/ci-cd-k8s-app` tagged `v<BUILD_NUMBER>` and `latest`. |
| 3 | **Push Docker Image** | Logs in with the `dockerhub-creds` Jenkins credential (`--password-stdin`), pushes both tags, then logs out. |
| 4 | **Deploy to Kubernetes** | Replaces `IMAGE_PLACEHOLDER` in `deployment.yaml` with the new tag, then applies the Deployment and Service. |
| 5 | **Verify Deployment** | Waits for `kubectl rollout status` (120 s timeout), lists pods, and prints the deployed image. |

Other pipeline settings: build timestamps, `disableConcurrentBuilds()`, and a `post` step that prunes unused Docker images.

## Docker Image

- Base image: `node:20-alpine`
- Production-only dependencies via `npm ci --omit=dev`
- Runs as the non-root `node` user and listens on port `3000`
- `.dockerignore` keeps `k8s`, `infra`, `scripts`, the `Jenkinsfile` and docs out of the build context

## Kubernetes Configuration

**Deployment (`ci-cd-app`)**
- `replicas: 2`, `revisionHistoryLimit: 5`
- `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`, so old pods stay up until new ones are ready
- Readiness and liveness probes on `GET /health`
- Resources: requests `50m` CPU / `64Mi` memory, limits `250m` CPU / `128Mi` memory

**Service (`ci-cd-app-service`)**
- `NodePort`: port `80` to container port `3000`, exposed on node port `30080`

## Infrastructure and Automation

**Terraform (`infra/terraform/main.tf`)**
- Uses `aws_ec2_instance_state` to start or stop an **existing** EC2 instance. It never creates or destroys it.
- Variables: `region`, `instance_id`, `desired_state` (validated to `running` or `stopped`)
- Outputs: `state`, `public_ip`, `jenkins_url`, `app_url`

**Scripts**
- `scripts/start.ps1`: runs Terraform with `desired_state=running`, prints the public IP, and polls Jenkins until it responds.
- `scripts/stop.ps1`: runs Terraform with `desired_state=stopped` to pause compute billing (only disk cost remains).
- `scripts/update-ip-webhook.sh`: runs at every boot on the server. It reads the new public IP from the EC2 metadata service (IMDSv2), updates the Jenkins URL, creates or updates the GitHub webhook through the GitHub API, and can optionally schedule an auto-shutdown to save credits.

## Prerequisites

- An AWS account with an existing EC2 instance (Ubuntu) running Jenkins, Docker and a Kubernetes cluster, with `kubectl` configured for the `jenkins` user (`/var/lib/jenkins/.kube/config`)
- Security group rules allowing ports `8080` (Jenkins) and `30080` (app)
- A Docker Hub account, saved in Jenkins as a *Username with password* credential with ID `dockerhub-creds`
- Terraform >= 1.5 and AWS credentials configured locally
- `/etc/cicd/webhook.env` on the server containing `GITHUB_REPO`, `GITHUB_TOKEN` and, optionally, `AUTO_SHUTDOWN_MINUTES`

## How to Run

**1. Start the server** (from your local machine)

```powershell
cd infra/terraform
terraform init
terraform apply -var="region=<aws-region>" -var="instance_id=<i-xxxxxxxx>" -var="desired_state=running"
```

Or use the helper script, which also waits until Jenkins is ready:

```powershell
./scripts/start.ps1
```

**2. Open the services**

| Service | URL |
|---|---|
| Jenkins | `http://<PUBLIC_IP>:8080` |
| Application | `http://<PUBLIC_IP>:30080` |

**3. Verify the cluster** (SSH into the instance)

```bash
ssh -i <your-key>.pem ubuntu@<PUBLIC_IP>
kubectl get nodes
kubectl get pods
kubectl get deployments
sudo systemctl status jenkins
```

**4. Trigger a deployment**

Change `MESSAGE` in `app/server.js`, then push:

```bash
git add .
git commit -m "update message"
git push origin main
```

The webhook starts the Jenkins pipeline. When it finishes, refresh `http://<PUBLIC_IP>:30080` to see the new version. The page also shows the pod hostname, so you can watch traffic move between replicas.

**5. Stop the server when done**

```powershell
./scripts/stop.ps1
```

## Handling the Changing Public IP

The EC2 public IP changes after every stop/start. `update-ip-webhook.sh` handles this at boot by updating the Jenkins URL and the GitHub webhook automatically. If it fails, do it manually:

1. Copy the new public IPv4 address from the EC2 console (or `terraform output public_ip`).
2. Update the GitHub webhook Payload URL to `http://<NEW_IP>:8080/github-webhook/`.
3. Update the Jenkins URL under *Manage Jenkins → System → Jenkins Location*.
4. Use the new IP for Jenkins (`:8080`) and the app (`:30080`).

An Elastic IP avoids this problem, but it is billed while allocated.

## Possible Improvements

- Add a Jenkins stage for automated tests and image vulnerability scanning
- Move from NodePort to an Ingress controller with TLS
- Replace the `latest` tag in deployments with immutable tags only
- Provision the full EC2 + networking stack with Terraform and add a remote state backend
- Add monitoring with Prometheus and Grafana

## License

Built for learning and demonstration purposes.
