# Kubernetes on AWS: kubeadm & EKS

Hands-on Kubernetes work on AWS: building clusters from scratch, deploying multi-tier applications, and securing, scheduling and scaling workloads. Built while preparing for the **CKA** and **CKAD** certifications (both earned).

Every folder contains working manifests. Many also include the `kubectl` commands and output from testing them on a live cluster.

---

## Highlights

- **Built a 3-node cluster from scratch** on AWS EC2 (Ubuntu 22.04) with `kubeadm`, the `containerd` runtime and the Weave Net CNI plugin
- **Provisioned an Amazon EKS cluster** with `eksctl` (two node groups), with NGINX Ingress exposed through an AWS load balancer
- **Deployed multi-tier apps:** WordPress + MySQL and MongoDB + Mongo Express, using ConfigMaps, Secrets, persistent storage and Ingress routing
- **Secured workloads:** NetworkPolicies that limit database access, RBAC users authenticated with X.509 client certificates, and service-account access to the Kubernetes Dashboard
- **Controlled scheduling:** node and pod affinity and anti-affinity, taints and tolerations, node selectors and DaemonSets

---

## Clusters

| Setup | Location | What it covers |
|---|---|---|
| **kubeadm (self-managed)** | [`installation.txt`](installation.txt) | 3 EC2 nodes (1 control plane + 2 workers): kernel modules, sysctl settings, containerd, `kubeadm init`, Weave Net CNI, joining worker nodes |
| **Amazon EKS (managed)** | [`eks-cluster/`](eks-cluster) | `eksctl` ClusterConfig with two node groups (t2.medium, gp3 volumes), AWS CLI and kubectl setup, cluster creation and cleanup |

---

## Applications

| App | Location | Kubernetes objects used |
|---|---|---|
| WordPress + MySQL (in its own namespace) | [`examples/wp-ns/`](examples/wp-ns) | Deployments, Services, ConfigMap, Secret, Ingress with path-based routing (`/` and `/httpd`) |
| WordPress + MySQL (config and secrets as env and volumes) | [`configmap/`](configmap), [`secrets/`](secrets) | ConfigMaps and Secrets passed as environment variables and mounted as volumes |
| MongoDB + Mongo Express | [`examples/mongodb/`](examples/mongodb) | Deployments, Services, ConfigMap, Secret |
| NGINX + Apache behind Ingress | [`ingress/`](ingress), [`deployments/nginx-dep/`](deployments/nginx-dep) | NGINX Ingress Controller, path- and host-based routing |

---

## Topics covered

| Area | Folders | Details |
|---|---|---|
| **Workloads** | `pods/`, `deployments/`, `rcrs/`, `daemonset/`, `statefulsets/`, `static-pods/` | Multi-container pods, Deployments, ReplicaSets with set-based selectors, DaemonSets, a StatefulSet with a headless Service, static pods managed by the kubelet |
| **Networking** | `services/`, `ingress/`, `networkpolicy/`, `examples/nginx-host-port/` | ClusterIP, NodePort, external IPs, host ports, Ingress, NetworkPolicies that allow only WordPress pods to reach MySQL on port 3306 |
| **Security & access** | `users-rbac.txt`, `dashboard/`, `securitycontext/`, `secrets/` | X.509 client certificates, CertificateSigningRequests, per-user kubeconfig, Roles and RoleBindings, ServiceAccount tokens, SecurityContexts, Secrets |
| **Scheduling** | `scheduling/` | Node selectors, `nodeName`, node affinity and anti-affinity (required and preferred), pod affinity and anti-affinity, taints and tolerations |
| **Storage** | `volumes/` | emptyDir, hostPath, PersistentVolumes and PersistentVolumeClaims |
| **Health & reliability** | `health-checks/`, `init-containers/` | Liveness and readiness probes (exec and HTTP), init containers |
| **Resource management** | `limitranges-resourcequotas/` | Namespaces with ResourceQuotas and LimitRanges |
| **Config & metadata** | `configmap/`, `dwnrdapi/`, `env1`, `env2` | ConfigMaps, Downward API volumes, container commands and arguments |

---

## How to use

Most manifests can be applied directly to a cluster:

```bash
git clone https://github.com/kdanjana/k8s.git
cd k8s
kubectl apply -f examples/wp-ns/
kubectl get all -n wp-ns
```

To build your own cluster first, follow [`installation.txt`](installation.txt) for kubeadm on EC2, or [`eks-cluster/readme`](eks-cluster/readme) for EKS.

> **Note:** passwords and Secrets in this repo are sample values for learning only. In production, keep secrets in a dedicated store such as AWS Secrets Manager, and never commit them to Git.

---

## Tools

Kubernetes · kubeadm · containerd · Weave Net · Amazon EKS · eksctl · AWS EC2 · NGINX Ingress Controller · kubectl
