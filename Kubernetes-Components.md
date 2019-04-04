At a very high level, Kubernetes has the following main components:
* One or more master nodes
* One or more worker nodes
* Distributed key-value store, like etcd.  

## Master nodes
Master Mode components
* If multiple master nodes, they would be in a HA (High Availability) mode. Only one of them will be the leader, others followers.

**1. _API server_**
```
* Performs all the administrative tasks 
* User/operator sends REST commands to the API server
* The resulting state of the cluster is stored in the distributed key-value store
```
**2. _Scheduler_**
```
* has the resource usage information for each worker node
* schedules the work to different worker nodes ( in terms of Pods and Services.)
* also knows about the constraints
```
**3. _Controller manager_**
```
* manages different non-terminating control loops
* control loops knows about the desired state of the objects it manages, and 
* watches their current state through the API server
```
**4. _etcd_**
```
* etcd is a distributed key-value store which is used to store the cluster state
* can be part of the Kubernetes Master or can be configured externally
```
## Worker nodes
* machines (VM, physical server, etc.) which runs the applications (using Pods) 
* controlled by the master node
* access the applications from the external world, we connect to worker nodes (not to the master node)

**1. _Container runtime_**
```
* container runtime on the worker node runs and manage a container's lifecycle
* Eg:- containerd, rkt, lxd
* Docker is a platform that uses containerd as a container runtime
```
**2. _kubelet_**
```
* agent which runs on each worker node and communicates with the master node
* receives the Pod definition and runs the containers 
* kubelet connects to the container runtime using Container Runtime Interface (CRI).
```
From [Kubernetes.io blog](https://kubernetes.io/blog/2016/12/container-runtime-interface-cri-in-kubernetes/)
![](https://d3vv6lp55qjaqc.cloudfront.net/items/0I3X2U0S0W3r1D1z2O0Q/Image%202016-12-19%20at%2017.13.16.png)
```
* kubelet (grpc client) connects to the CRI shim (grpc server) to perform container and image operations.
* CRI implements two services: ImageService and RuntimeService.

Some examples of CRI shims
* dockershim

```

**3. _kube-proxy_**
``

Kubernetes can be installed using different configurations. The four major installation types are briefly presented below:

* All-in-One Single-Node Installation
* Single-Node etcd, Single-Master, and Multi-Worker Installation
* Single-Node etcd, Multi-Master, and Multi-Worker Installation
* Multi-Node etcd, Multi-Master, and Multi-Worker Installation

On-Premise Installation
* On-Premise VMs .. minikube
* On-Premise Bare Metal

Cloud Installation
* Hosted Solutions - Amazon EKS (Elastic Container Service for Kubernetes), Google Kubernetes Engine (GKE)
* Turnkey Cloud Solutions  
Installation Tools
* kubeadm - secure and recommended way to bootstrap the Kubernetes cluster. Does not provision machines
* KubeSpray - KubeSpray is based on Ansible.. Supports AWS, GCE, Azure, OpenStack, or bare metal.
* Kops - AWS is currently supported

### Access Kubernetes cluster via
* Command Line Interface (CLI) -- kubectl
* Graphical User Interface (GUI) -- Dashboard
* APIs - http call to the API server (running on the master node) directly. Types of endpoints  
    1. Core Group (/api/v1)
    2. Named Group
    3. System-wide system-wide API endpoints, like /healthz, /logs, /metrics, /ui, etc  
## Install kubectl
https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl  
kubectl proxy -> exposes up a proxy endpoint to access the cluster from outside


