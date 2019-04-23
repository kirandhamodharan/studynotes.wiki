# Kubernetes Object Model

## Concepts
### Pods
[Documentation](https://kubernetes.io/docs/concepts/workloads/pods/pod/)

* group of one or more containers (such as Docker containers), with shared storage/network, and a specification for how to run the containers.
* A pod’s contents are always co-located and co-scheduled, and run in a shared context
* Generally, Pod are not deployed independently, as it would not be able to re-start itself. Controllers create and manage Pods

### Controllers
* handle a Pod's replication, fault tolerance, self-heal, etc. 
* Examples of controllers
  * ***Deployments***, 
  * ***ReplicaSets***, 
  * ***ReplicationControllers***, etc. 
* Attach the Pod's specification to other objects using Pods Templates

### Controllers
* __ReplicationControllers__ -  controller that is part of the master node's controller manager
  * Note: A Deployment that configures a ReplicaSet is now the recommended way to set up replication.
* __ReplicaSets__ - ReplicaSets support both equality- and set-based selectors, whereas ReplicationControllers only support equality-based Selectors.
  * mostly used by Deployments to orchestrate the Pod creation, deletion, and updates. A Deployment automatically creates the ReplicaSets, and we do not have to worry about managing them
* __Deployment__ - A Deployment controller provides declarative updates for Pods and ReplicaSets. [Documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

  Deployment  
![](https://github.com/kirandhamodharan/studynotes/blob/master/kubernetes/deployment_replicaSet.png?raw=true=20x20)

Deployment rollout
![](https://github.com/kirandhamodharan/studynotes/blob/master/kubernetes/deployment_rollout.png?raw=true)

* Deployment rollout is only triggered when we update the Pods Template for a deployment
* Deployment rollout is only triggered when we update the Pods Template for a deployment
* Operations like scaling the deployment do not trigger the deployment rollout.



### Labels
* key-value pairs that can be attached to any Kubernetes objects (e.g. Pods)
* Label Selectors - With Label Selectors, we can select a subset of objects
  * Equality-Based Selectors [=, ==, or != operators]
  * Set-Based Selectors [in, notin, and exist operators]


### Namespace
* [Documentation](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
* we can partition the Kubernetes cluster into sub-clusters using Namespaces. 
* ``kubectl get namespaces`` gives list of namespaces
* Using [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/), we can divide the cluster resources within Namespaces


Sample object model below :-
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myApp
	  sha: 123
  template:
    metadata:
      labels:
        app: myApp
    spec:
      containers:
      - name: myApp
        image: myInage
        ports:
        - containerPort: 80
```

* Spec --> Desired state  
* apiVersion --> the API endpoint on the API server
* Once the object is created, the Kubernetes system attaches the status field to the object

