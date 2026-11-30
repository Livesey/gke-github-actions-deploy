# gke-github-actions-deploy

FastAPI service → Docker → Artifact Registry → GKE, deployed by GitHub Actions.

- No JSON keys: GitHub authenticates to GCP through Workload Identity Federation (OIDC).
- Image is scanned with Trivy; HIGH/CRITICAL fixable CVEs fail the build.
- PRs only build and scan. `main` builds, pushes and deploys with `helm upgrade --atomic`, so a failed rollout is rolled back automatically.
- Chart: non-root, read-only root FS, dropped capabilities, probes, HPA, PDB.

## Setup

GCP side (WIF pool, deploy SA, Artifact Registry, GKE) is in [terraform-gcp-gke-starter](../terraform-gcp-gke-starter).

Repository variables:

| Variable | Example |
|---|---|
| `WIF_PROVIDER` | `projects/123/locations/global/workloadIdentityPools/github/providers/github` |
| `DEPLOY_SA` | `gh-deploy@PROJECT.iam.gserviceaccount.com` |
| `GAR_REPO` | `europe-west1-docker.pkg.dev/PROJECT/apps` |
| `GKE_CLUSTER` | `main` |

## Local

```bash
docker build -t demo-api .
docker run -p 8080:8080 demo-api
curl localhost:8080/healthz
```
