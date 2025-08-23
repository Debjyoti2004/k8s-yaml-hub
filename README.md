# 📦 k8s-yaml-hub
A community-driven collection of Kubernetes YAML manifests 🚀.
This repo contains ready-to-use Pods, Deployments, Services, HPAs, and advanced configurations to help you quickly deploy workloads on Kubernetes.

---

## 📂 Suggested Structure

```yaml
.
├── namespace/
│   └── namespace.yaml
├── Cluster_setup/
│   └── Cluster_setup_by_kind.yaml
├── pods/
│   └── pod.yaml
├── replicaset/
│   └── replicaset.yaml
├── deployments/
│   └── deployment.yaml
├── services/
│   ├── clusterip-service.yaml
│   ├── nodeport-service.yaml
│   └── loadbalancer-service.yaml
├── hpa/
│   └── hpa.yaml
├── statefulsets/
│   └── statefulset.yaml
├── daemonsets/
│   └── daemonset.yaml
├── ingress/
│   └── ingress.yaml
├── configmap/
│   └── configmap.yaml
├── secrets/
│   └── secret.yaml
├── pvc/
│   └── pvc.yaml
└── cronjobs/
    └── cronjob.yaml

```

---

## 🚀 Getting Started
1. Clone the repo:
```sh
git clone https://github.com/<your-username>/k8s-yaml-hub.git
cd k8s-yaml-hub
```
2. Apply a YAML file:
```sh
kubectl apply -f <path-to-your-yaml-file>
```
3. Verify:
```sh
kubectl get all
```
---
## 🤝 Contributing
We welcome contributions! 🎉

## 📌 Steps to Contribute
1. Fork this repo
2. Create a new branch
3. Add your YAML manifest in the correct folder (**pods/**, **deployments/**, **services/**, **hpa/**, **advanced/**)
4. Create a PR with a clear description

### Example PR Title:
**Add nginx deployment with HPA config**

## 📜 Guidelines
- Keep YAML files minimal, clean, and tested.
- Follow Kubernetes best practices.
- Add a short comment at the top of your YAML to explain its purpose.

## ⭐ Why This Repo?
* Central place for Kubernetes YAMLs
* Helps beginners learn with real-world examples
* Encourages open-source collaboration
