## Overview
* Containers - A container image bundles the application along with its runtime and dependencies. We use that image to create an isolated executable environment, known as container. 
* Container Runtimes - run the images as containers. Some examples of container runtimes: runC, containerd, or rkt
* Container orchestrator - creating a single controller/management unit connecting multiple nodes together. **Kubernetes** is a tool for _Container orchestrator_. Few examples of Container Orchestrator tools :-
1. Kubernets
2. Docker Swarm
3. Amazon ECS
4. Apache Mesos  
Container orchestration platforms using Kubernetes (build on top of Kubernetes)
1. Amazon Elastic Container Service for Kubernetes (Amazon EKS)
2. Google Cloud Kubernetes Engine
3. Azure Kubernetes Service (AKS

Kubernetes (or other _Container orchestrators_) ensure applications 
* Can scale, and do this on-demand
* Are fault-tolerant
* Use resources optimally
* Can update/rollback without any downtime.
* Are accessible from the external world 
* Can discover other applications automatically, and communicate with each other
* Bind containers and storage
* Bind containers of similar type to a higher-level construct, like services, so we don't have to deal with individual containers


### Where to Deploy Container Orchestrators?
* bare metal, VMs, on-premise, or on a cloud of our choice.
*  installers available to set up Kubernetes on the cloud, like Google Kubernetes Engine on Google Cloud, or Azure Container Service on Microsoft Azure. 

### Key Kubernetes features
* Automatic binpacking - automatically schedules the containers based on resource usage and constraints,
* Self-healing - automatically replaces and reschedules the containers from failed nodes. health checks..
* Horizontal scaling - automatically scale applications based on resource usage like CPU / memory (or customer metrics)
* Service discovery and Load balancing - groups sets of containers and refers to them via a (DNS), also called a * Kubernetes service. load-balances requests between containers of a given service.
* Automated rollouts and rollbacks - roll out and roll back new versions of an application, NO downtime.
* Secrets and configuration management - manage secrets and configuration details for an application
* Storage orchestration - mount local, external, and storage solutions to the containers in a seamless manner, based on software-defined storage (SDS).
* Batch execution - Besides long running jobs, Kubernetes also supports batch execution.

At a very high level, Kubernetes has the following main components:
* One or more master nodes
* One or more worker nodes
* Distributed key-value store, like etcd.  

## Master nodes
Master Mode components
1. API server
``
* Performs all the administrative tasks 
* user/operator sends REST commands to the API server
* After executing the requests, the resulting state of the cluster is stored in the distributed key-value store
``
2. Scheduler
``
* schedules the work to different worker nodes ( in terms of Pods and Services.)
``
3. Controller manager
``
* manages different non-terminating control loops, which regulate the state of the Kubernetes cluster
``
4. etcd
``
* etcd is a distributed key-value store which is used to store the cluster state
* can be part of the Kubernetes Master or can be configured externally
``
## Worker nodes
``
1. Container runtime
* To run and manage a container's lifecycle, we need a container runtime on the worker node
* Eg:- containerd, rkt, lxd
* Docker is a platform that uses containerd as a container runtime
``
2. kubelet

3. kube-proxy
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


