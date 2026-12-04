# Kubernetes

Container orchestration platform. It runs containers across a group of machines, restarts failed ones, scales them, and rolls out updates.

## Core terms

- **Cluster:** a group of nodes managed together.
- **Control plane** (master): brain of the cluster. Decides what runs where.
- **Node:** a worker machine (VM or physical) that runs containers.
- **Pod:** smallest unit Kubernetes runs. Wraps one or more containers.
- **Deployment:** declares an app: image, replica count, update strategy.

## Control plane components

- **API server:** front door. CLI (`kubectl`), UI and tools all talk to it.
- **etcd:** distributed key-value store. Holds all cluster data.
- **Scheduler:** picks the node for each new pod.
- **Controller manager:** watches the cluster and fixes drift. Brings pods back to the desired count.

## Node components

- **kubelet:** agent on every node. Makes sure containers run as expected.
- **Container runtime:** runs the containers. Examples: `containerd`, `CRI-O`.

- **You declare the desired state, not steps.** Controllers keep reality matching it.

## Basic commands

```bash
kubectl cluster-info                     # cluster endpoints
kubectl get nodes                        # list nodes
kubectl get pods                         # list pods
```

## Deploy and scale

```bash
kubectl create deployment my-webserver --image=my-webserver --replicas=100
kubectl scale deployment my-webserver --replicas=5
```

## Rolling update and rollback

```bash
kubectl set image deployment/my-webserver my-webserver=my-webserver:2.0   # rolling update
kubectl rollout status deployment/my-webserver                             # watch progress
kubectl rollout undo deployment/my-webserver                               # roll back
```

- Pods are replaced a few at a time, so the app stays up during the update.

_updated: 2026-12-04_
