# Homelab Infrastructure

An Ansible + GitOps automation project for managing a mixed-architecture Kubernetes cluster (3 Raspberry Pi + 1 x86_64), using k0s, ArgoCD, and Cilium.

## 🏗️ Architecture

3 Raspberry Pi controller+worker nodes (pi-gamma cordoned) plus the htpc worker. The API is reached through the kube-vip VIP `192.168.8.100` (Cilium, kubeconfig), so losing one controller doesn't break networking.

| Node | IP | Role |
|---|---|---|
| `pi-gamma.lan` | 192.168.8.13 | controller+worker, kept cordoned (control plane only) |
| `pi-delta.lan` | 192.168.8.14 | controller+worker |
| `pi-epsilon.lan` | 192.168.8.15 | controller+worker |
| `pi-beta.lan` | 192.168.8.12 | powered off (its HDD moved to pi-epsilon) |
| `htpc.lan` | 192.168.8.18 | worker (x86_64, CachyOS), often powered off |

**Kubernetes**: [k0s](https://k0sproject.io/) v1.35.1  
**GitOps**: ArgoCD — all apps managed declaratively from this repo  
**Networking**: Cilium CNI with L2 load balancing (IP pool: `192.168.8.20–29`)  
**Storage**: NFS-CSI driver backed by a drive mounted on `pi-epsilon` at `/mnt/hdd0`, served on the alias IP `192.168.8.101`  
**Ingress domain**: `*.lab.di3go-sona.dev`  
**DNS**: ExternalDNS writes Ingress hosts (and annotated LoadBalancer Services) as static entries on the MikroTik router `192.168.8.1`

## 🚀 Applications

All apps are deployed via ArgoCD and live in `src/argo/apps/`.

| App | Ingress | Notes |
|---|---|---|
| **ArgoCD** | `argo.lab.di3go-sona.dev` | GitOps controller, anonymous admin access |
| **Transmission** | `transmission.lab.di3go-sona.dev` | BitTorrent client |
| **Jellyfin** | `jellyfin.lab.di3go-sona.dev` | Media server |
| **Sonarr** | `sonarr.lab.di3go-sona.dev` | TV show management |
| **Radarr** | `radarr.lab.di3go-sona.dev` | Movie management |
| **Prowlarr** | `prowlarr.lab.di3go-sona.dev` | Indexer manager |
| **FlareSolverr** | — | Cloudflare bypass proxy |
| **Home Assistant** | `homeassistant.lab.di3go-sona.dev` | Home automation, multus macvlan @ 192.168.8.80 for mDNS. Custom integrations (e.g. [tuya-local](https://github.com/make-all/tuya-local)) managed manually via HACS — see below |
| **ESPHome** | `esphome.lab.di3go-sona.dev` | ESP8266/ESP32 firmware builder |
| **OpenClaw** | `openclaw.lab.di3go-sona.dev` | Personal AI assistant, WebChat UI |
| **Headlamp** | `headlamp.lab.di3go-sona.dev` | Kubernetes UI. Log in with `kubectl create token headlamp-admin -n headlamp --duration=24h` |

All media apps share a 10Ti NFS-backed PVC mounted at `/data`.

### Money tracker

`money.lab.di3go-sona.dev` runs the Helm chart from the private repo `di3go-sona/open-money-tracker`. It needs three secrets created by hand, none of them in git:

- **ArgoCD repo access**: Secret `argocd/repo-open-money-tracker`, labelled `argocd.argoproj.io/secret-type=repository`. Set `url` to the repo's https URL and use a read-only PAT as the password.
- **Image pulls**: `open-money-tracker/ghcr-pull`, created with `kubectl create secret docker-registry` for `ghcr.io`, using a PAT with `read:packages`.
- **Daily bunq import** (`open-money-tracker/open-money-tracker-import`): `kubectl create secret generic open-money-tracker-import --from-file=open-money-tracker.yaml=<cli config>`.

The Postgres and import volumes are pre-bound PVs in `resources/pv.yaml`, so they keep the existing data.

### ExternalDNS (MikroTik)

`src/argo/apps/external-dns` runs ExternalDNS with the [MikroTik webhook provider](https://github.com/mirceanton/external-dns-provider-mikrotik). It manages `/ip/dns/static` entries on the router through the RouterOS REST API (`http://192.168.8.1`). Only names under `lab.di3go-sona.dev` are managed, and each managed name gets a `k8s.`-prefixed TXT ownership record. Entries you add by hand are never touched.

- **Ingresses**: every rule host gets an A record pointing at the ingress LoadBalancer IP.
- **LoadBalancer Services**: add the annotation `external-dns.alpha.kubernetes.io/hostname: foo.lab.di3go-sona.dev`.

One-time setup on the router (RouterOS terminal):

```
/user group add name=external-dns policy=read,write,api,rest-api
/user add name=external-dns group=external-dns password=<password>
```

Then put that password in `src/argo/apps/external-dns/secret.yaml` (gitignored) and run `kubectl apply -f src/argo/apps/external-dns/secret.yaml`.

### Home Assistant custom integrations

Custom integrations (HACS, tuya-local, etc.) live on the HA config PVC at `/config/custom_components/` and are **not tracked in git** — they are installed and managed manually via [HACS](https://hacs.xyz).

**One-time HACS bootstrap** (into the running pod):

```bash
kubectl exec -n homeassistant deployment/homeassistant -- sh -c \
  "apk add --no-cache unzip && mkdir -p /config/custom_components/hacs && \
   wget -qO /tmp/hacs.zip https://github.com/hacs/integration/releases/download/2.0.5/hacs.zip && \
   unzip -o /tmp/hacs.zip -d /config/custom_components/hacs && rm /tmp/hacs.zip"
kubectl delete pod -n homeassistant -l app=homeassistant   # restart HA
```

Then in HA UI: **Settings → Devices & Services → Add Integration → HACS**, authenticate with a GitHub Personal Access Token.

**Installing tuya-local**: HACS → Integrations → Add custom repository → `https://github.com/make-all/tuya-local` (category: Integration) → Install → restart HA. Configure devices via Add Integration → "Tuya Local".

## 📋 Prerequisites

- Python 3.x and `ansible` (`pip install -r src/ansible/requirements.txt`)
- [`k0sctl`](https://github.com/k0sproject/k0sctl) installed locally
- SSH key access to all nodes (as `root`)
- `kubectl` configured (kubeconfig written to `~/.kube/config.homelab`)

## 🔧 Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/di3go-sona/homelab.git
   cd homelab
   ```

2. **Install dependencies**:
   ```bash
   pip install -r src/ansible/requirements.txt
   ```

3. **Configure your environment**:
   - Update `src/ansible/inventory/hosts.yml` with your node IPs
   - Edit `src/ansible/group_vars/all.yml` for storage mounts and kubeconfig path

## 🚀 Deployment

All commands run from `src/ansible/`.

### Full cluster bootstrap
```bash
cd src/ansible
ansible-playbook homelab.yml
```

This runs in order: base OS setup → storage mounts → k0s cluster → Cilium + ArgoCD bootstrap.

### Targeted deployments

```bash
# Base OS config (packages, cgroups, NTP)
ansible-playbook homelab.yml --tags base

# Storage mounts and NFS exports
ansible-playbook homelab.yml --tags mounts

# Provision / update k0s Kubernetes cluster
ansible-playbook homelab.yml --tags k0s

# Install Cilium + ArgoCD and apply root app
ansible-playbook homelab.yml --tags helm
```

## ⬆️ Upgrading

Versions are pinned in `src/argo/apps`. Bump them, push to `main`, then sync the app in ArgoCD.

Cilium and cert-manager only support moving one minor version at a time. Sync and wait for every pod to be ready between hops:

- **cert-manager**: v1.19.6 → v1.20.5 → v1.21.4 → v1.22.0
- **Cilium**: 1.15.19 → 1.16.19 → 1.17.18 → 1.18.18 → 1.19.12 → 1.20.6
  - Leave `upgradeCompatibility` at `1.15`.
  - Once on 1.18, change `CiliumLoadBalancerIPPool` in `cilium/resources/l2-lb.yaml` to `cilium.io/v2`, before moving to 1.19.
  - Ingress traffic drops briefly on each hop.
  - Keep `--version` in `src/ansible/roles/helm/tasks/main.yml` in step.

## 📁 Project Structure

```
homelab/
├── src/
│   ├── ansible/                     # Ansible automation
│   │   ├── ansible.cfg
│   │   ├── homelab.yml              # Main playbook
│   │   ├── inventory/
│   │   │   └── hosts.yml            # Node inventory
│   │   ├── group_vars/
│   │   │   └── all.yml              # Global variables (mounts, kubeconfig)
│   │   └── roles/
│   │       ├── base/                # OS setup: packages, cgroups, NTP
│   │       ├── mounts/              # Disk mounts + NFS exports
│   │       ├── k0s/                 # k0s cluster provisioning via k0sctl
│   │       └── helm/                # Cilium + ArgoCD Helm installs
│   └── argo/                        # ArgoCD GitOps definitions
│       ├── root.yaml                # Root Application (bootstraps all apps)
│       └── apps/
│           ├── argocd/              # ArgoCD self-management
│           ├── cilium/              # CNI + L2 load balancer
│           ├── nfs-csi/             # NFS storage class
│           ├── homeassistant/        # Home Assistant (multus macvlan for mDNS)
│           ├── esphome/              # ESPHome firmware builder
│           └── media/               # Media stack (Jellyfin, *arr, etc.)
└── stl/                             # 3D printing files
    ├── knobs/                       # Metric knobs M5–M12
    └── raspberry_pi_case/           # 14-unit Pi cluster case
```

## 🗄️ Storage

`pi-epsilon.lan` exports `/mnt/hdd0` over NFS on its alias IP `192.168.8.101` (storage role, `nfs_alias_ips`); all PVs point at that IP and use `Retain`. The `nfs-csi` storage class provisions PVCs from `/mnt/hdd0/homelab`. The media stack uses a single 10Ti PVC shared across all apps.

## 🏠 3D Printing Files

The `stl/` directory has printable files for the physical build:
- **Knobs**: M5–M12 metric screw knobs ([MakerWorld](https://makerworld.com/en/models/748617-knob-for-metric-screw-m5-to-m12))
- **Pi case**: 14-slot cluster rack case ([Thingiverse](https://www.thingiverse.com/thing:4756812))

## 🔍 Troubleshooting

### SSH / Ansible

- Verify SSH key access: `ssh root@pi-delta.lan`
- Check inventory IPs in `src/ansible/inventory/hosts.yml`
- Run with verbose output: `ansible-playbook homelab.yml -vvv`

### Kubernetes

- Set kubeconfig: `export KUBECONFIG=~/.kube/config.homelab`
- Check node status: `kubectl get nodes`
- Check ArgoCD apps: `kubectl get applications -n argocd`

### k0sctl

- A controller is offline (k0sctl needs SSH to every host): `ansible-playbook homelab.yml --tags k0s -e '{"k0s_exclude":["pi-gamma.lan"]}'`
- Ghostty terminfo on the nodes: `ansible-playbook homelab.yml --tags terminfo`

- Recreate the cluster (destructive): `ansible-playbook homelab.yml --tags k0s -e k0s_recreate=true`

## 📄 License

This project is provided as-is for educational and personal use.

## 🔗 References

- [k0s Documentation](https://docs.k0sproject.io/)
- [k0sctl](https://github.com/k0sproject/k0sctl)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Cilium Documentation](https://docs.cilium.io/)
- [NFS CSI Driver](https://github.com/kubernetes-csi/csi-driver-nfs)
