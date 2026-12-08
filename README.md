# gchub-infra-test

Basic Node.js HTTP server packaged with Docker.

## Run locally

```bash
npm start            # http://localhost:3000
```

## Run with Docker

```bash
docker compose up --build
# or
docker build -t gchub-infra-test .
docker run -p 3000:3000 gchub-infra-test
```

## Endpoints

- `GET /` – hello message
- `GET /health` – health check

## Deploy to AKS (Azure DevOps)

`azure-pipelines.yml` runs on every push to `main` on GitHub:
**Build** (docker build + `/health` smoke test + push to ACR) → **Deploy** (`k8s/` manifests to AKS).

One-time setup:

1. Create ACR and AKS, then let AKS pull from ACR:
   `az aks update -g <rg> -n <aks> --attach-acr <acrName>`
2. In Azure DevOps > Project settings > Service connections create:
   - **Docker Registry** → Azure Container Registry, named `acr-connection`
   - **Azure Resource Manager** → your subscription, named `azure-connection`
3. Pipelines > New pipeline > **GitHub** > pick this repo > *Existing YAML file* > `/azure-pipelines.yml`.
4. Edit the `variables:` block in `azure-pipelines.yml` (ACR login server, resource group, cluster name).

Current Azure resources (subscription *GC-Hub ENC-BHP*, region `brazilsouth`):

| Resource | Name |
|----------|------|
| Resource group | `gchubResourceGroup` |
| ACR | `gchub` (`gchub.azurecr.io`) |
| AKS | `gchub-aks` (1 × Standard_D2s_v4, ACR attached) |
| Namespace | `gchub-infra` |

After a run: `kubectl -n gchub-infra get svc gchub-infra-service` shows the public IP (port 80).

## Backlog

-   Documentacion
    - codigo proyecto
    - git acctions
    - docker / docker compose
    - kubernetes
    - yaml

- create pipeline github - azure devops
- create pipeline aks
