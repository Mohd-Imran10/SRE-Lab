# K3d SRE Lab: Prometheus + Grafana Monitoring on Kubernetes

A hands-on SRE lab that runs a lightweight **k3d (K3s-in-Docker)** Kubernetes cluster inside a **GitHub Codespace**, installs **Prometheus** and **Grafana** with Helm, and verifies cluster metrics from the Grafana UI.

> Forked from [`KishanGollamudi/K3d_SRE_Lab`](https://github.com/KishanGollamudi/K3d_SRE_Lab). Everything runs in the browser. Nothing is installed on your laptop.

---

## What you will build

| Component | Purpose | Namespace |
|---|---|---|
| k3d / K3s `v1.35.5+k3s1` | Single-node Kubernetes cluster running in Docker | n/a |
| Prometheus | Scrapes and stores cluster metrics | `monitoring` |
| kube-state-metrics, node-exporter | Expose Kubernetes object and node metrics | `monitoring` |
| Grafana | Dashboards and metric exploration | `monitoring` |

```
GitHub Codespace
└── k3d cluster  (k3d-ai-devops-lab-server-0)
    └── namespace: monitoring
        ├── prometheus-server              :80   (data source for Grafana)
        ├── prometheus-kube-state-metrics
        ├── prometheus-prometheus-node-exporter
        └── grafana                        :3000 (port-forwarded to Codespaces)
```

## Prerequisites

- A GitHub account
- A fork of the lab repository
- A Codespace machine with at least **2 cores / 8 GB RAM** (the lab used **4-core / 16 GB**)

## Quick start

Run these commands in the Codespace terminal. Each step has a screenshot reference so you can compare your output.

```bash
# 1. Install k3d (creates the local Kubernetes tooling)
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# 2. Verify the node is Ready
kubectl get nodes -o wide

# 3. Add Helm repositories and refresh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# 4. Create the namespace
kubectl create namespace monitoring
kubectl get ns

# 5. Install Prometheus
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  -f /workspaces/SRE-Lab/prometheus-values.yaml

# 6. Install Grafana
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f /workspaces/SRE-Lab/grafana-values.yaml

# 7. Check the pods
kubectl get pods -n monitoring

# 8. Open Grafana (then open port 3000 from the Codespaces "Ports" tab)
kubectl port-forward -n monitoring deployment/grafana 3000:3000
```

> **Note:** the cluster creation command is not captured in the screenshots. The node name `k3d-ai-devops-lab-server-0` suggests a cluster named `ai-devops-lab`. If your Codespace does not already have a running cluster, create one with `k3d cluster create ai-devops-lab` before step 2.
>
> **Note:** the first screenshots show the repo folder as `/workspaces/K3d_SRE_Lab`, and later ones show `/workspaces/SRE-Lab`. Use whichever folder contains `prometheus-values.yaml` and `grafana-values.yaml` in your Codespace.

---

## Walkthrough with screenshots

### 1. Fork the repo and open the Codespaces menu

Fork the repository, click **Code → Codespaces**, then use the **⋯** menu to choose *New with options…*.

![Fork repo and Codespaces menu](screenshots/01-fork-repo-codespaces-menu.png)

### 2. Create the codespace on `main`

![Create codespace on main](screenshots/02-create-codespace-on-main.png)

### 3. Choose region and machine type

Pick the closest region and a **4-core (16 GB RAM)** machine for a smoother experience. 2-core / 8 GB also works.

![Codespace machine type](screenshots/03-codespace-machine-type.png)

### 4. Install k3d and confirm the node is Ready

The node `k3d-ai-devops-lab-server-0` should report `Ready` with role `control-plane`.

![k3d installed, node Ready](screenshots/04-k3d-install-node-ready.png)

### 5. Add the Prometheus Helm repository

![helm repo add prometheus-community](screenshots/05-helm-repo-add-prometheus.png)

### 6. Update Helm repositories

Both the `grafana` and `prometheus-community` repositories should update successfully.

![helm repo update](screenshots/06-helm-repo-update.png)

### 7. Create the `monitoring` namespace

![Namespace monitoring created](screenshots/07-create-monitoring-namespace.png)

### 8. Install Prometheus

The in-cluster URL for the Prometheus server is `http://prometheus-server.monitoring.svc.cluster.local`. You will use it as the Grafana data source.

![helm install prometheus](screenshots/08-install-prometheus.png)

### 9. Install Grafana and check the pods

All four pods should reach `Running`. Grafana may show `0/1` for a few seconds while it starts.

![helm install grafana and pods](screenshots/09-install-grafana-pods.png)

### 10. Port-forward Grafana

![kubectl port-forward grafana](screenshots/10-grafana-port-forward.png)

### 11. Open Grafana in the browser

Open port **3000** from the Codespaces **Ports** tab. Log in with username `admin` and the password from the Grafana Helm notes.

![Grafana home page](screenshots/11-grafana-home.png)

### 12. Confirm the Prometheus data source

Go to **Connections → Data sources**. Prometheus should be listed as the **default** data source, pointing at `http://prometheus-server.monitoring.svc.cluster.local`.

![Prometheus data source in Grafana](screenshots/12-grafana-prometheus-datasource.png)

### 13. Query running pods per namespace

In **Explore**, select Prometheus and run:

```promql
sum by (namespace) (kube_pod_status_phase{phase="Running"})
```

Expected: `monitoring = 4` and `kube-system = 3`.

![Explore: running pods by namespace](screenshots/13-explore-running-pods-query.png)

### 14. Check scrape targets with `up`

Run the `up` query. All 8 result series should have the value `1`, which means every target is being scraped successfully.

![Explore: up query](screenshots/14-explore-up-targets.png)

---

## Verification checklist

- [ ] `kubectl get nodes` shows the node as `Ready`
- [ ] `kubectl get pods -n monitoring` shows Grafana, Prometheus server, kube-state-metrics and node-exporter all `Running`
- [ ] Grafana loads and login works
- [ ] Prometheus appears as the default data source
- [ ] `up` returns 8 series, all with value `1`

## Known limitations

- **Persistence is disabled** for both Prometheus and Grafana (the Helm output warns about this). Metrics and dashboards are lost when the pods are deleted or restarted.
- Codespaces stop after inactivity. After restarting, check that the cluster and pods are running again, and re-run the port-forward.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Grafana pod shows `0/1` | Wait 30-60 seconds and run `kubectl get pods -n monitoring` again |
| `kubectl get pods` says "No resources found" | You are in the `default` namespace. Add `-n monitoring` |
| Grafana URL does not load | Make sure the port-forward command is still running and port 3000 is listed in the Ports tab |
| Data source fails to connect | Confirm the URL is `http://prometheus-server.monitoring.svc.cluster.local` |

## Cleanup

```bash
helm uninstall grafana -n monitoring
helm uninstall prometheus -n monitoring
kubectl delete namespace monitoring
```

To remove everything, delete the Codespace from <https://github.com/codespaces>.
