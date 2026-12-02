# Cloud Lab: Experiments 8A and 8B

This folder contains two GitHub Actions workflows:

- **8A** (`.github/workflows/8a-secure-docker.yml`): build and push an image to Docker Hub using GitHub repository secrets.
- **8B** (`.github/workflows/8b-secure-kubernetes.yml`): build and push an image, configure Kubernetes access from a GitHub secret, create a registry pull secret, and deploy with Helm.

## Before starting

1. Create a Docker Hub repository named `myapp` (or ensure your account can create it).
2. Push this project to a GitHub repository on the `main` branch.
3. In GitHub: **Settings → Secrets and variables → Actions → New repository secret**, add:
   - `DOCKER_USERNAME`: your Docker Hub username
   - `DOCKER_PASSWORD`: a Docker Hub access token with read/write permissions
4. For 8B, also add:
   - `KUBECONFIG_B64`: base64-encoded kubeconfig for a cluster reachable by the GitHub Actions runner.

Never put real credentials in the YAML files or commit kubeconfig/token files.

## Run 8A

The workflow runs on pushes to `main`. You can also open **Actions** and run it if you enable `workflow_dispatch` in the workflow trigger.

It publishes:
- `DOCKER_USERNAME/myapp:latest`
- `DOCKER_USERNAME/myapp:<full-git-commit-sha>`

## Run 8B

The workflow runs on relevant pushes to `main`, or from **Actions → 8B - Secure Kubernetes Deployment → Run workflow**.

The chart is in `student-grade/`. It deploys a Deployment and ClusterIP Service named `student-grade`.

### Create KUBECONFIG_B64

On a machine that has a valid kubeconfig for the target cluster:

**Linux/macOS**
```bash
base64 -w 0 ~/.kube/config
```

**Windows PowerShell**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$HOME\.kube\config"))
```

Copy the output into the GitHub secret `KUBECONFIG_B64`.

### Important Minikube note

A GitHub-hosted runner on the internet normally cannot access a Minikube API server running on your personal computer. For a Minikube lab, either:

- run the workflow on a self-hosted GitHub Actions runner on the same computer as Minikube, and change `runs-on: ubuntu-latest` to `runs-on: self-hosted`; or
- use a remotely accessible Kubernetes cluster and a restricted kubeconfig for that cluster.

The kubeconfig must contain a reachable API endpoint and valid credentials. Do not expose your cluster API publicly just to make the workflow work.

## Local validation commands

From the project root:
```bash
helm lint ./student-grade
helm template student-grade ./student-grade
```

After deployment, on a machine connected to the same cluster:
```bash
kubectl get deployments
kubectl get pods
kubectl get services
helm list
helm status student-grade
```

## Security notes

- Use a Docker Hub access token, not your account password.
- Store credentials only in GitHub Secrets.
- Do not `echo` secret values or enable shell tracing (`set -x`).
- Use a least-privilege Kubernetes identity and restrict secret access to trusted workflows.
- The Kubernetes `regcred` secret is created in the namespace where the Helm release is deployed; the chart references it with `imagePullSecrets`.
