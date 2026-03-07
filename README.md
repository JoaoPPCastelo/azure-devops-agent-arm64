# azure-devops-agent-arm64

Self-hosted Azure DevOps pipeline agent built for arm64 (e.g. Apple Silicon, ARM nodes).

## Running on K3s (no Docker on the host)

On K3s there is no Docker daemon on the node. To run pipeline jobs that use `docker build` (or any `docker` commands), the agent runs in a pod with a **Docker-in-Docker (DinD)** sidecar. The sidecar provides a Docker daemon inside the cluster; the agent talks to it via `DOCKER_HOST`.

### 1. Build and push the agent image

```bash
docker build -t your-registry/azure-devops-agent-arm64:latest .
docker push your-registry/azure-devops-agent-arm64:latest
```

### 2. Create the agent token secret

Use the **raw PAT** (the token you copy from Azure DevOps). Do not base64-encode it.

```bash
kubectl create secret generic azp-agent-token -n azure-devops-agent --from-literal=token='YOUR_AZURE_DEVOPS_PAT'
```

### 3. Deploy with the DinD sidecar

- Edit `k8s/deployment.yaml`:
  - Set `AGENT_IMAGE` to your image (e.g. `your-registry/azure-devops-agent-arm64:latest`).
  - Set `AZP_URL` to your org URL (e.g. `https://dev.azure.com/your-org`).
  - Adjust `AZP_POOL` if needed.
- Apply:

```bash
kubectl apply -f k8s/deployment.yaml
```

The agent container uses `DOCKER_HOST=unix:///var/run/docker/docker.sock`, which points at the socket created by the DinD sidecar in the shared `emptyDir` volume. Pipeline steps that run `docker` will use this in-cluster daemon.

### Optional: host Docker socket (when Docker is on the node)

If the node has Docker and you prefer to use the host daemon, run the agent without the DinD sidecar and mount the host socket:

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock \
  -e AZP_URL=... -e AZP_TOKEN=... your-image
```

In that case you do not need `DOCKER_HOST` or the DinD manifest.
