# Kubernetes Log Monitoring with K3d, Loki, Grafana Alloy and Grafana

## 1. Project Overview

This project demonstrates how to implement a centralized Kubernetes logging solution using **K3d, Grafana Loki, Grafana Alloy, and Grafana** in GitHub Codespaces.

A lightweight Kubernetes cluster is created using K3d. Loki is deployed using Helm to store and query application logs, while Grafana Alloy discovers Kubernetes pods and collects their logs. Grafana provides a user interface to visualize and explore the collected logs.

The complete setup is implemented in GitHub Codespaces using a 4 GB machine.

## 2. Project Objectives

- Create a Kubernetes cluster using K3d in GitHub Codespaces.
- Deploy Grafana Loki using Helm.
- Configure Loki with filesystem storage without creating a Persistent Volume.
- Disable Loki's test schema.
- Deploy Grafana Alloy to discover Kubernetes pods and collect container logs.
- Deploy Grafana and configure Loki as a data source.
- Access Grafana through the GitHub Codespaces browser interface.
- Query and verify Kubernetes logs using LogQL.

## 3. Architecture

The logging pipeline follows this architecture:

       ** Kubernetes Cluster
                |
                |
        Kubernetes Pods
         (Container Logs)
                |
                v
         Grafana Alloy
      (Log Discovery and
        Collection)
                |
                v
             Loki
       (Log Storage and
          Querying)
                |
                v
            Grafana
       (Log Visualization
         and Exploration)*

### Component Responsibilities

| Component | Responsibility |
|---|---|
| K3d | Creates a lightweight Kubernetes cluster using Docker. |
| Helm | Installs and manages Kubernetes applications. |
| Loki | Stores and queries Kubernetes logs. |
| Grafana Alloy | Discovers Kubernetes pods and collects their logs. |
| Grafana | Provides a user interface to explore and visualize logs. |

## 4. Technologies Used

- GitHub Codespaces
- Docker
- K3d
- Kubernetes
- kubectl
- Helm 3
- Grafana Loki
- Grafana Alloy
- Grafana
- YAML
- LogQL

## 5. Repository Structure

```text
k3d-loki-alloy-grafana-lab/
│
├── README.md
├── loki-values.yaml
├── alloy-values.yaml
└── grafana-values.yaml
```

### Configuration Files

- **loki-values.yaml:** Contains Loki deployment settings, filesystem storage, schema configuration, and optional component settings.
- **alloy-values.yaml:** Contains Alloy RBAC permissions and the configuration for discovering Kubernetes pods, collecting logs, and forwarding them to Loki.
- **grafana-values.yaml:** Contains Grafana deployment settings, administrator credentials, and Loki data source configuration.

## 6. Environment Setup

### Step 1: Create GitHub Codespace

1. Create a GitHub repository for the project.
2. Open the repository in GitHub Codespaces.
3. Select a machine with 4 GB RAM.
4. Open the terminal.

Clone the repository if you are not already working inside its Codespace:

```bash
git clone https://github.com/<your-username>/k3d-loki-alloy-grafana-lab.git

cd k3d-loki-alloy-grafana-lab
```

### Step 2: Verify Docker

Docker is required because K3d runs Kubernetes nodes inside Docker containers.

```bash
docker --version
```

### Step 3: Install kubectl

Verify that kubectl is available:

```bash
kubectl version --client
```

### Step 4: Install K3d

Install K3d using the official installation script:

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Verify the installation:

```bash
k3d version
```

### Step 5: Create the Kubernetes Cluster

Create a single-server K3d cluster:

```bash
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
```

**Command explanation:**

- `--servers 1`: Creates one Kubernetes server node.
- `--agents 0`: Does not create additional worker nodes.
- `--disable=traefik@server:0`: Disables the default Traefik ingress controller on the server node.

Verify the cluster:

```bash
kubectl get nodes
```

Check the system pods:

```bash
kubectl get pods -n kube-system
```
<img width="1865" height="802" alt="Screenshot 2026-12-02 163927" src="https://github.com/user-attachments/assets/c6608e8f-d429-44c0-9a8a-9679b5fb9284" />


The Kubernetes node and required system pods should be in the Running or Ready state.

## 7. Helm Installation

Helm is used to deploy Loki, Alloy, and Grafana into Kubernetes.

Install Helm 3:

```bash
curl -fsSL -o get_helm.sh \
  https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

chmod 700 get_helm.sh

./get_helm.sh
```

Verify the installation:

```bash
helm version
```

### Add Helm Repositories

Add the Grafana Helm repositories:

```bash
helm repo add grafana https://grafana.github.io/helm-charts

helm repo add grafana-community https://grafana-community.github.io/helm-charts
```


<img width="1510" height="927" alt="Screenshot 2026-12-02 164704" src="https://github.com/user-attachments/assets/8f215f71-8f76-450a-a953-5fa26078847e" />


Update the repositories:

```bash
helm repo update
```

Verify the available charts:

```bash
helm search repo grafana
helm search repo grafana-community
```
<img width="1254" height="902" alt="Screenshot 2026-12-02 181204" src="https://github.com/user-attachments/assets/da5f4763-b63c-4890-ade9-e56c97c4d87a" />





## 8. Create the Monitoring Namespace

Create a dedicated namespace for the monitoring components:

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

All three components will be deployed into the `monitoring` namespace.

## 9. Loki Configuration

Loki is deployed in Monolithic mode using filesystem storage.

The configuration is maintained in `loki-values.yaml`.

Important configuration choices:

| Configuration | Value | Purpose |
|---|---|---|
| deploymentMode | Monolithic | Runs Loki as a single deployment component. |
| auth_enabled | false | Disables Loki authentication for this lab. |
| useTestSchema | false | Disables the test schema. |
| replication_factor | 1 | Configures a single replication factor. |
| storage.type | filesystem | Uses filesystem-based storage. |
| volume_enabled | true | Enables Loki's volume-related query feature. |
| singleBinary.replicas | 1 | Runs one Loki instance. |
| persistence.enabled | false | Does not create a persistent volume. |
| gateway.enabled | false | Disables the additional gateway component. |
| lokiCanary.enabled | false | Disables Loki Canary. |
| test.enabled | false | Disables the Helm test component. |

The storage is temporary because persistent storage is not required for this learning environment.

## 10. Grafana Alloy Configuration

Grafana Alloy is responsible for discovering Kubernetes pods, collecting their logs, and forwarding them to Loki.

The configuration is maintained in `alloy-values.yaml`.

### Main Configuration Responsibilities

**1. RBAC Permissions**

RBAC is enabled so Alloy can access the Kubernetes API and retrieve pod information and container logs.

**2. Kubernetes Discovery**

```alloy
discovery.kubernetes "pods" {
  role = "pod"
}
```

This discovers Kubernetes pods.

**3. Relabeling**

The discovered targets are assigned useful labels:

- namespace
- pod
- container
- job

These labels make it easier to filter and search logs in Grafana.

**4. Log Collection**

```alloy
loki.source.kubernetes "pods" {
  targets    = discovery.relabel.pod_logs.output
  forward_to = [loki.write.default.receiver]
}
```

This collects logs from the discovered Kubernetes pods.

**5. Forward Logs to Loki**

```alloy
loki.write "default" {
  endpoint {
    url = "http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push"
  }
}
```

Alloy forwards the collected logs to Loki through its Kubernetes internal service.

## 11. Grafana Configuration

Grafana is deployed to provide a graphical interface for exploring Kubernetes logs.

The configuration is maintained in `grafana-values.yaml`.

Important settings:

- One Grafana replica.
- Persistence disabled for the temporary lab.
- ClusterIP service.
- Loki configured as the default data source.
- Grafana administrator credentials configured through Helm values.

The Loki data source uses the following internal service URL:

```text
http://loki.monitoring.svc.cluster.local:3100
```

## 12. Deploy Loki Using Helm

Install Loki using the Grafana Community Helm chart:

```bash
helm upgrade --install loki grafana-community/loki \
  --namespace monitoring \
  --values loki-values.yaml \
  --version 21.6.5
```

Check the deployment:

```bash
kubectl get pods -n monitoring
```

Check the Helm release:

```bash
helm status loki -n monitoring
```

## 13. Deploy Grafana Alloy Using Helm

Install Alloy:

```bash
helm upgrade --install alloy grafana/alloy \
  --namespace monitoring \
  --values alloy-values.yaml
```

Verify the Alloy pod:

```bash
kubectl get pods -n monitoring
```

Alloy discovers the available Kubernetes pods and forwards their container logs to Loki.

## 14. Deploy Grafana Using Helm

Install Grafana:

```bash
helm upgrade --install grafana grafana-community/grafana \
  --namespace monitoring \
  --values grafana-values.yaml
```

Verify the Grafana pod:

```bash
kubectl get pods -n monitoring
```

## 15. Verify All Deployments

Check all monitoring pods:

```bash
kubectl get pods -n monitoring
```

Check deployments, StatefulSets, and DaemonSets:

```bash
kubectl get deployments,statefulsets,daemonsets -n monitoring
```

Check services:

```bash
kubectl get services -n monitoring
```
<img width="1254" height="902" alt="Screenshot 2026-12-02 181204" src="https://github.com/user-attachments/assets/398fef78-c3bb-4666-ba6b-87cf87230e50" />
<img width="1196" height="448" alt="Screenshot 2026-12-02 181326" src="https://github.com/user-attachments/assets/b524a6ff-e6f5-4fd4-8d17-227857ce5e9f" />

Check Helm releases:

```bash
helm list -n monitoring
```

Check persistent volume claims:

```bash
kubectl get pvc -n monitoring
```

No PVC is expected from the supplied lab configuration.

### Pod Scaling

For this single-node learning environment, the initial configuration uses:

- Loki: 1 replica.
- Grafana: 1 replica.
- Alloy: one agent on the single Kubernetes node.

Alloy runs as a DaemonSet, so it automatically schedules an agent on each eligible node. One Alloy pod is sufficient for this cluster.

The above configuration is intentionally lightweight and is not intended for production high availability.

## 16. Access Grafana Through GitHub Codespaces

Once Grafana is running, expose its service using port forwarding:

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```
<img width="897" height="159" alt="Screenshot 2026-12-07 185208" src="https://github.com/user-attachments/assets/890ee146-eeb5-44cd-9191-b7589c9c5ebf" />




Open the **Ports** tab in GitHub Codespaces.

Find port `3000` and select **Open in Browser**.

### Grafana Login

Use the administrator credentials configured in `grafana-values.yaml`:

```text
Username: admin
Password: admin123
```

<img width="975" height="427" alt="image" src="https://github.com/user-attachments/assets/f3d36a22-df76-4fd3-83a0-a2ae0291abd0" />

<img width="975" height="411" alt="image" src="https://github.com/user-attachments/assets/ad6337ba-5bfe-4be1-a9fc-2ad1b7662e6a" />


These are lab-only credentials. Use secure credentials for any real environment.

## 17. Verify Loki Data Source in Grafana

After logging in:

1. Navigate to **Connections → Data sources**.
2. Verify that Loki is configured.
3. Confirm the Loki URL:

```text
http://loki.monitoring.svc.cluster.local:3100
```

<img width="975" height="282" alt="image" src="https://github.com/user-attachments/assets/0da4ffbb-d3e8-444d-b2e0-13aa96a02928" />



4. Open **Explore**.
5. Select Loki as the data source.

## 18. Verify Kubernetes Logs Using LogQL

LogQL is the query language used by Loki to retrieve and filter logs.

### Query 1: Monitoring Namespace Logs

```logql
{namespace="monitoring"}
```

This displays logs from pods running in the monitoring namespace.


<img width="975" height="350" alt="image" src="https://github.com/user-attachments/assets/2183a357-fb05-4d5d-a4ce-967608567304" />


<img width="975" height="456" alt="image" src="https://github.com/user-attachments/assets/cf4e9bb1-a61b-4aa0-810b-2797b4fe8dbf" />



### Query 2: Kubernetes System Logs

```logql
{namespace="kube-system"}
```

This displays logs from Kubernetes system components.

### Query 3: CoreDNS Logs

```logql
{namespace="kube-system", container="coredns"}
```

This filters logs specifically from CoreDNS containers.

<img width="975" height="358" alt="image" src="https://github.com/user-attachments/assets/6caefdbe-bd6b-4d3c-9744-627344081d3d" />

<img width="975" height="362" alt="image" src="https://github.com/user-attachments/assets/6b32bde6-2cf2-4b37-a02c-673cc2f8b0a2" />


## 19. Troubleshooting

### Check Pod Status

```bash
kubectl get pods -n monitoring
```

### Describe a Pod

```bash
kubectl describe pod <pod-name> -n monitoring
```

### Check Pod Logs

```bash
kubectl logs <pod-name> -n monitoring --all-containers
```

### Check Loki Service

```bash
kubectl get svc loki -n monitoring
```

### Check Alloy Logs

```bash
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy --all-containers
```

### Check Grafana Logs

```bash
kubectl logs -n monitoring -l app.kubernetes.io/name=grafana
```

### Common Issues

| Issue | Troubleshooting |
|---|---|
| Pod stuck in Pending | Check node resources and pod events. |
| Pod in CrashLoopBackOff | Check container logs and configuration. |
| Grafana not accessible | Verify the Grafana service and port forwarding. |
| No logs in Grafana | Verify Alloy status, Loki service connectivity, and LogQL labels. |
| Loki not ready | Inspect Loki pod events and container logs. |

## 20. Project Outcome

The logging environment was successfully implemented using K3d in GitHub Codespaces.

The following outcomes were achieved:

- Created a Kubernetes cluster using K3d.
- Installed Helm and configured Grafana chart repositories.
- Deployed Loki using Helm in Monolithic mode.
- Configured filesystem-based storage without creating a Persistent Volume.
- Disabled Loki's test schema.
- Deployed Grafana Alloy for Kubernetes pod discovery and log collection.
- Deployed Grafana and configured Loki as its data source.
- Accessed Grafana through GitHub Codespaces.
- Successfully queried and displayed Kubernetes system logs using LogQL.

The final setup demonstrates an end-to-end Kubernetes logging pipeline using open-source observability tools.

## 21. Important Notes

- This project is intended for learning and demonstration purposes.
- Loki and Grafana persistence are disabled.
- Filesystem data is temporary and may be lost if the relevant pod is recreated.
- The cluster uses a single Kubernetes node and is not highly available.
- The administrator password is for lab use only.
- Production environments should use persistent storage, secure credentials, appropriate resource limits, and a highly available architecture.

## 22. References

- [K3d Documentation](https://k3d.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy Documentation](https://grafana.com/docs/alloy/latest/)
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)

---

**Project:** Kubernetes Log Monitoring with K3d, Loki, Grafana Alloy and Grafana

**Environment:** GitHub Codespaces

**Deployment Method:** Helm

 
