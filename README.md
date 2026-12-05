# Trackance on AKS - Client Project Status Tracker

Trackance, my client project status tracker, rebuilt on Azure Kubernetes
Service. Provisioned with Terraform, deployed through GitOps with ArgoCD,
with automatic DNS and TLS, Prometheus and Grafana monitoring, and CI/CD
pipelines with security scanning.

**Live:** https://aks.labs.trackance.co.uk 

## Overview

This is the AKS version of my [ECS project](https://github.com/sss-3333/ECS-project).
Same app, but this time running on Kubernetes, with the cluster's own tooling
(ingress, certificates, DNS, monitoring) installed and kept in sync from this
repo by ArgoCD.

The app is deliberately minimal: no accounts, no database, one shared list.
The point of the build is the platform around it.

The same cluster also runs my second project, [Golden Thread](https://github.com/sss-3333/golden-thread),
as a separate app managed by the same ArgoCD.

**Stack:** Node.js / Express, HTML/CSS/JS frontend, file-based storage.
Docker (multi-stage, distroless, non-root). Terraform. Azure (AKS, ACR, VNet,
NSG, Azure DNS, Entra ID, Storage Account). Kubernetes, Helm, ArgoCD,
NGINX Ingress, cert-manager, ExternalDNS, Prometheus, Grafana. GitHub Actions
with OIDC, Checkov, Trivy.

**Trackance live on AKS over HTTPS**

![Trackance running on AKS](/screenshots/trackanceWebpage.png)

---
## Architecture

![Architecture diagram](/screenshots/AKS-Architecture-Diagram.png)

**How it all fits together:**
- A request starts with a DNS lookup. `trackance.co.uk` lives in Route 53,
  which hands `labs.trackance.co.uk` over to Azure DNS. ExternalDNS has
  created the record for `aks.labs.trackance.co.uk` there, pointing at the
  cluster's public IP
- That IP belongs to the Azure Load Balancer, which passes ports 80 and 443
  through the NSG to the NGINX ingress controller on the node
- NGINX handles HTTPS using the certificate cert-manager got from Let's
  Encrypt, then sends the request to the Trackance Service and pod
- The pod's image is pulled from ACR using the cluster's own identity
- Separately, GitHub Actions builds and scans the image, pushes it to ACR,
  and writes the new image tag into `gitops/trackance/deployment.yaml`.
  ArgoCD sees the change in Git and rolls it out. The pipeline never deploys
  to the cluster directly
- GitHub Actions logs in to Azure with OIDC, so there are no Azure keys
  stored anywhere
- Prometheus collects metrics from the node and pods, and Grafana shows them


## Azure Components

**AKS** - one-node cluster (Standard_B2s_v2), Azure CNI Overlay networking, Free tier, with ACR attached

![AKS cluster](/screenshots/aksCluster.png)

**Resource group** - holds the VNet, NSG and cluster created by `infra/`

![Resource group](/screenshots/resourceGroup.png)

**Network Security Group** - only allows ports 80 and 443 in from the internet

![NSG rules](/screenshots/nsg.png)

**ACR** - private image registry; admin login disabled, AKS pulls using its own identity with the AcrPull role. Every image is tagged with the commit SHA that built it

![ACR repository](/screenshots/acrRepo.png)

**Also part of the setup:**

- **Virtual Network and subnet** - the AKS node sits in its own subnet with no public IP
- **Azure Load Balancer** - created by AKS for the NGINX ingress controller; holds the only public IP
- **Azure DNS** - hosts `labs.trackance.co.uk`, delegated from my Route 53 domain (screenshot under [DNS and TLS](#dns-and-tls))
- **Entra ID** - cluster access goes through Entra ID and Azure RBAC; local Kubernetes accounts are disabled
- **Managed identities** - one for GitHub Actions, one for ExternalDNS, both using federated credentials (no stored secrets)
- **Storage Account** - Terraform remote state, with locking

## Kubernetes Components

All installed by ArgoCD from `gitops/apps/`:

- **ArgoCD** - watches this repo and keeps the cluster matching it
- **NGINX Ingress Controller** - routes incoming traffic to the right service and handles HTTPS
- **cert-manager** - gets a Let's Encrypt certificate for the app automatically
- **ExternalDNS** - creates the DNS record in Azure DNS from the app's Ingress
- **kube-prometheus-stack** - Prometheus for metrics, Grafana for dashboards
- **Trackance** - the app itself (Deployment, Service, Ingress)
- **Golden Thread** - my second app, synced from its own repo

**Every pod running across the cluster**

![Pods across the cluster](/screenshots/kubectl.png)


### GitOps with ArgoCD

ArgoCD uses an app-of-apps setup: `gitops/root.yaml` points at `gitops/apps/`,
and each file in there is one app (a Helm chart or a folder of manifests).
Every app syncs automatically, with `prune` (delete anything removed from Git)
and `selfHeal` (undo any manual change made in the cluster), so Git is always
the source of truth.

**Every app Synced and Healthy**

![ArgoCD apps](/screenshots/argocd.png)

### DNS and TLS

ExternalDNS reads the hostname from the Trackance Ingress and creates the
record in Azure DNS. It logs in with workload identity, and its identity can
only edit the `labs.trackance.co.uk` zone.

**The A and TXT records ExternalDNS created** (the TXT record marks which records it owns)

![DNS records](/screenshots/dnsZone.png)

cert-manager solves the Let's Encrypt HTTP-01 challenge through NGINX and
stores the certificate as a Kubernetes secret, which the Ingress uses.

**The Ingress with its public address, and the certificate showing READY**

![Ingress and certificate](/screenshots/kubectl-cert.png)

### Monitoring

kube-prometheus-stack, using Grafana's built-in community Kubernetes
dashboards. Grafana isn't exposed publicly; I access it with
`kubectl port-forward`. I turned off Alertmanager and the scrapers for
kube-proxy and the control plane parts AKS manages itself, to keep it light
on one node.

**Cluster view** - CPU and memory across every namespace

![Grafana cluster dashboard](/screenshots/grafana-cluster.png)

**Trackance pods** - the jump around 19:45 is a new image rolling out after a push

![Grafana Trackance pods dashboard](/screenshots/grafana-pods.png)

### Decisions worth explaining

- **One subnet.** The brief asks for private subnets for the cluster and
  public subnets for load balancing, which is the AWS pattern. On Azure, the
  node is private because it has no public IP, and the public Azure Load
  Balancer sits outside the VNet, so it doesn't need a subnet. The load
  balancer is still the only way in, which is the point of the requirement.
- **NGINX instead of Application Gateway.** Application Gateway (AGIC) is
  Azure's managed version, but it bills hourly on top of the cluster. NGINX
  runs on the node I already pay for. The community ingress-nginx project
  was retired in March 2026, so for production I'd move to Gateway API or
  Application Gateway for Containers.
- **One node.** I started with two nodes, then right-sized every pod's
  resource requests and scaled down to one. Both apps still run, at half
  the compute cost.
- **Bootstrap kept separate.** The state storage, ACR, GitHub identity, DNS
  zone and ExternalDNS identity live in `bootstrap/` with their own state.
  Destroying `infra/` can never remove the pipeline's own credentials, the
  image registry, or the DNS delegation.
- **ArgoCD installed by the pipeline.** ArgoCD can't install itself, so
  Terraform Apply installs it with Helm and applies the root app. After
  that, ArgoCD installs everything else.
- **Images tagged with the commit SHA, written into Git.** What's running is
  always traceable to an exact commit, and rolling back is a Git revert.
- **Scans report, they don't block.** Checkov and Trivy run on every
  pipeline, but findings are reported rather than failing the build.
- **The GitHub identity can only grant AcrPull on ACR.** Terraform needs to
  give the cluster permission to pull images, so the pipeline has the RBAC
  Administrator role on ACR, with a condition that limits it to assigning
  AcrPull and nothing else.
- **Key Vault CSI driver enabled** so Golden Thread can mount its secrets
  from Key Vault with workload identity.

---

## Project Structure

```
trackance-aks/
├── app/
│   ├── Dockerfile
│   ├── server.js
│   ├── store.js
│   ├── data.json
│   ├── package.json
│   └── public/
│       └── index.html
├── bootstrap/                  # state storage, ACR, identities, DNS zone
│   ├── main.tf
│   ├── providers.tf
│   └── outputs.tf
├── infra/                      # resource group, network, AKS
│   ├── main.tf
│   ├── variables.tf
│   ├── providers.tf
│   ├── backend.tf
│   └── modules/
│       ├── network/
│       └── aks/
├── gitops/
│   ├── root.yaml               # ArgoCD app of apps
│   ├── apps/                   # one ArgoCD app per component
│   ├── issuers/                # Let's Encrypt ClusterIssuer
│   └── trackance/              # Deployment, Service, Ingress
├── docs/
│   └── architecture.drawio
├── screenshots/
├── .github/workflows/
│   ├── build.yml
│   ├── terraform-plan.yml
│   ├── terraform-apply.yml
│   └── terraform-destroy.yml
├── .gitignore
└── README.md
```

## CI/CD Pipelines

| Pipeline | Trigger | What it does |
|---|---|---|
| **Build** | Push to `app/`, or manual | Builds the image, runs it and checks it responds, scans it with Trivy, pushes to ACR, then commits the new image tag to `gitops/` for ArgoCD |
| **Terraform Plan** | Push to `infra/`, or manual | Checkov scan, `fmt`, `validate`, `plan` |
| **Terraform Apply** | Manual | `plan` + `apply`, then installs ArgoCD with Helm, applies the root app, and creates the ExternalDNS config |
| **Terraform Destroy** | Manual | Tears down `infra/` |

All four log in to Azure with OIDC.

**Build** - including the Trivy scan and the commit that updates the image tag

![Build](/screenshots/build.png)

**Terraform Plan** - with the Checkov scan

![Terraform Plan](/screenshots/tf-plan.png)

**Terraform Apply** - including the ArgoCD install

![Terraform Apply](/screenshots/tf-apply.png)

**Terraform Destroy**

![Terraform Destroy](/screenshots/tf-destroy.png)

---

## Local Setup

**Prerequisites:**
- Azure subscription, Azure CLI, Terraform, kubectl, kubelogin, Helm, Docker, Node.js
- A domain in Route 53 and AWS credentials (bootstrap delegates a subdomain from it to Azure DNS)

**Clone the repo:**
```bash
git clone https://github.com/sss-3333/trackance-aks.git
cd trackance-aks
```

**Run the app directly:**
```bash
cd app
npm install
npm start
# visit http://localhost:3000
```

**Run it containerised:**
```bash
docker build -f app/Dockerfile -t trackance .
docker run -p 3000:3000 trackance
# visit http://localhost:3000
```

**Reproduce the infrastructure:**
```bash
# One-time: state storage, ACR, identities, DNS zone
az login
cd bootstrap
terraform init
terraform apply
terraform output
```

Then:
1. Add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID` from
   the outputs as GitHub repo secrets
2. Put the `external_dns_client_id` output into `gitops/apps/external-dns.yaml`
3. Run **Build** to push the first image
4. Run **Terraform Apply**. It creates the cluster and installs ArgoCD, which
   installs everything else

**Connecting kubectl:**
```bash
az aks get-credentials --resource-group rg-trackance-aks --name aks-trackance-aks
kubelogin convert-kubeconfig -l azurecli
```

**Tearing it down:**

Run **Terraform Destroy**, then:
```bash
cd bootstrap
terraform destroy
```

---

## Challenges & What I Learned

- **Trivy kept flagging the image.** The fixes were moving to Node 22 and a
  distroless Debian 13 base image, building with `--pull --no-cache` so the
  scan always sees the latest patched base, and updating vulnerable npm
  dependencies.
- **cert-manager never showed as Synced in ArgoCD.** cert-manager fills in
  parts of its own webhook config at runtime, so the live version never
  matched Git. I told ArgoCD to ignore those specific fields.
- **The ClusterIssuer depends on cert-manager being installed first.** It
  uses a resource type cert-manager adds, so the issuers app skips the dry
  run when that type doesn't exist yet and retries until cert-manager is ready.
- **Fitting two apps on one node.** ArgoCD, Prometheus and Grafana's default
  resource requests are sized for bigger clusters. I set requests from what
  each pod actually used, which let me scale from two nodes to one.

---

## Features To Add Later

- Set the subnet as private in Azure's own terms (`default_outbound_access_enabled = false`)
- Move from ingress-nginx to Gateway API
- Replace the GitHub identity's subscription-wide Contributor role with a narrower custom role
- Make Checkov and Trivy block the pipeline once findings are cleared
- A persistent volume or database, so data survives pod restarts