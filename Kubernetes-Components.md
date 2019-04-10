At a very high level, Kubernetes has the following main components:
* One or more master nodes
* One or more worker nodes
* Distributed key-value store, like etcd.  

## Master Nodes
* If multiple master nodes, they would be in a HA (High Availability) mode. Only one of them will be the leader, others followers.

Master Mode components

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
* In case of distributed key-value store, Raft Consensus Algorithm is followed. One of the nodes is master and others followers. Any of them can be Master.
* etcd is written in Go. 
* also stores configuration details such as subnets, ConfigMaps, Secrets, etc.
```
## Worker Nodes
* machines (VM, physical server, etc.) which runs the applications (using Pods) 
* controlled by the master node
* access the applications from the external world, we connect to worker nodes (not to the master node)

From [Kubernetes.io](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/)
![](https://d33wubrfki0l68.cloudfront.net/5cb72d407cbe2755e581b6de757e0d81760d5b86/a9df9/docs/tutorials/kubernetes-basics/public/images/module_03_nodes.svg)

Worker node Components 

**1. _Container runtime_**
```
* container runtime on the worker node runs and manage a container's lifecycle
* Eg:- containerd, rkt, lxd
* Docker is a platform that uses containerd as a container runtime
```
**containerd**  is the runtime used by Docker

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
* dockershim / CRI-Containerd (See pics below)
* CRI-O - enables using any Open Container Initiative (OCI) compatible runtimes with Kubernetes (Eg:= runC, Clear Containers)

```
Evolution of CRI shims...
![](https://d33wubrfki0l68.cloudfront.net/6b4290afef76cad8a084292cd1b5e468e31c9bb3/c26ce/images/blog/2018-05-24-kubernetes-containerd-integration-goes-ga/cri-containerd.png)

![](https://d33wubrfki0l68.cloudfront.net/f8dfc688157620f656f96bfd8872deccfbd409e7/51b10/images/blog/2018-05-24-kubernetes-containerd-integration-goes-ga/containerd.png)


**3. _kube-proxy_**
```
* network proxy which listens to the API server for each Service endpoint creation/deletion
* A Service groups related Pods and, when accessed, load balances to them.
```

## Communications
* In Kubernetes, each Pod gets a unique IP address
* Kubernetes uses Container Network Interface (CNI), to assign the IP address to each Pod.
* The container runtime offloads the IP assignment to CNI, which connects to the underlying configured plugin, like Bridge or MACvlan, to get the IP address.

### Container-to-Container Communication Inside a Pod
* Inside a Pod, containers share the network namespaces, so that they can reach to each other via localhost
* network namespace - isolated network entity that the container runtimes create for each container that it starts. 

### Pod-to-Pod Communication Across Nodes
* Pods can communicate across the nodes, and all the nodes should be able to reach any Pod 
* Kubernetes also puts a condition that there shouldn't be any Network Address Translation (NAT) while doing the Pod-to-Pod communication

### Communication Between the External World and Pods
* As discussed above, services are exposed to the he external world via kube-proxy.

# Installing Kubernetes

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
* **kubeadm** - secure and recommended way to bootstrap the Kubernetes cluster. Does not provision machines
* KubeSpray - KubeSpray is based on Ansible.. Supports AWS, GCE, Azure, OpenStack, or bare metal.
* Kops - AWS is currently supported

### Access Kubernetes cluster via
* Command Line Interface (CLI) -- kubectl
* Graphical User Interface (GUI) -- Dashboard. [Documentation](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
* APIs - http call to the API server (running on the master node) directly. Types of endpoints  
	1. Core Group (/api/v1)
	2. Named Group
	3. System-wide system-wide API endpoints, like /healthz, /logs, /metrics, /ui, etc  

[Documentation from kubernetes.io](https://kubernetes.io/docs/tasks/access-application-cluster/access-cluster/)

## Kubenetes installation
[Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)


### Minikube steup
* Install kubectl
* Install minikube
  
 Commands
1. minikube status
2. minikube start
    By default, minikube used VM. Use option --vm-driver=none to run on the host machine and not VM. [Bridge network](https://docs.docker.com/network/bridge/#configure-the-default-bridge-network) for Docker is required in this case
	minikube start --container-runtime=cri-o : Start Minikube with CRI-O
3. minikube stop

https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl  
kubectl proxy -> exposes up a proxy endpoint to access the cluster from outside


## kubectl
[Documentation](https://kubernetes.io/docs/reference/kubectl/overview/)
### ```kubectl config view ```
* ~/.kube/config (file location in Linux)
* Displays the contents of this file

### ```kubectl cluster-info```
* provides information about the cluster

### kubectl proxy
* kubectl authenticates with the API server on the master node and makes the dashboard available
