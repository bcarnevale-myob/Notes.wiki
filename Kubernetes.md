## What is Kubernetes

- Container orchestration solution, container workload management to configure automation
  - Docker swarm is an alternative for simple solutions
- Makes scaling simple
- Supports many network and storage vendors
- Uses Docker host to host applications in the form of containers
- _What k8s does_
  - self healing: restarts containers that fail, replace containers, kills containers that don't respond
  - load balancing
  - storage orchestration
  - automated rollouts or rollbacks: have a desired state
  - secret and config management
- **Cluster**: set of machines (nodes)
  - has at least one worker node and one master node
- **Nodes**: machine that runs containerised applications
  - _worker node_: host the application
  - _master node_: manages worker nodes
- **Labels v annotations**
  - Labels: containing identifying information used by selector queries
  - Annotations: non-identifying information, not used internally for k8s

### Master Nodes

- provides clusters control plane
- A cluster can have more than one master node

**kube-controller-manager**

- runs all controllers
  - node controller: noticing and responding when a node goes down
  - replication controller: maintaining the correct number of pods 
  - endpoints controller: populates endpoint object
  - service account & token controller: api access tokens for new namespaces
- operator pattern
- controllers are reactive, watches when a user creates something and creates what is needed for that
- lives on all nodes however only one is active at any one time

**cloud-controller-manager**

- runs controllers that interact with the underlying cloud providers
- runs cloud-provider-specific controller loops only
  - disable the controller loops `--cloud-provider external`
- _cloud provider dependencies_
  - node controller: determine if a node has been deleted after it stops responding
  - route controller: setting up routes
  - service controller: create, update and delete load balances
  - volume controller: create, attach and mount volumes

**etcd**

- key value store
- every master has a copy of etcd
- central database to store state of the cluster
- single source fo truth for all nodes

**kube-apiserver**

- expose the k8s API (i.e. the UI for k8s control plane)
- scales horizontally = scales by deploying more instances
- what you send your yml files to
- how everything connects up
- gatekeeper to the cluster
- `kubectl`

**kube-scheduler**

- watches newly created pods that have no node assigned, then selects a node for them to run on
- watches the api server, decides which node a pod will be assigned to
- lives on all nodes however only one is active at any one time
- selects appropriate nodes according to memory etc

### Worker Nodes

**kubelet**

- agent that runs on each node in a cluster to make sure that containers are running in a pod
- ensures containers described in PodSpecs are running and healthy 
  - if the issue is with pod, it will try to restart the pod on the same node
  - if the issue is with the worker node, this is a node failure
- on every node
- talks to the container runtime and makes the container real
- checks on the containers and reports back

**kube-proxy**

- a network proxy
- maintains network rules on nodes
- uses OS system packet filtering layer, otherwise forwards the traffic itself
- makes services real
- exposes services to the outside world

**container runtime**

- software responsible for running containers (e.g. Docker)

## Basic Objects

- Cluster is a set of nodes grouped together
- Nodes is where containers are launched
- Nodes are duplicated so if one node fails, the app is still accessible from the other nodes
- Master: node with k8s control plane components installed
  - responsible for orchestration of containers on node
- **When you install k8s you get**
  - API server > FE for k8s, user management services, cli tool
  - etcd > key value store
  - kubelet > agent that runs on each node on the cluster, makes sure containers are running on nodes as expected
  - scheduler > distributing work for containers across multiple nodes
  - controllers > noticing and responding when containers or end points go down
  - container runtime > underlying software used to run containers (Docker)
- _kubectl_: k8s cli manage and deploy applications on clusters
  - `kubectl run <name>` = deploy an application on cluster

## Pods

- a wrapper around containers
- can host one or more containers, usually just one

## Services

- selector that points it to a pod
- has a port (can have multiple)
- gets a ClusterIP

### NodePort service

- Map requests through the node
- listen to a port on the node and forward the request to the pods
- Target port: (where the service forwards the request to) Port on the pod where the web server is running
- Port: port on the service object
- Service: virtual server inside the node, inside the cluster it has its own IP (ClusterIP of the service)
- NodePort: port on the node to access the web externally
  - must be in range 30000 - 32767
- Ports are specified under the `spec` in the yml file
  - only mandatory field is `port`
  - if no target port, it is assumed to be port
  - if no node port, a free port between range is allocated
- Use NodePort to reach IP tables on Nodes

### ClusterIP

- Service created a virtual IP inside the cluster to enable communication between different services
- Use ClusterIP because it never changes whereas pod IP will change
  - Uses abstraction

### Load balancers

- Provisions a load balancer for the application in supported cloud providers
- cloud provider makes the load balancer which then points to the NodePort

## Network

- every pod has a unique IP
- nodes have a unique IP and a CIDR range
- all pods can communicate with other pods without NAT
- all nodes and pods can communicate with each other without NAT
- Pods can communicate regardless of what node they sit on

## Ingress Controller

- Ingress is a set of rules
- controllers enforce these rules
- A proxy
- how traffic is routed
- allows for multiple services to be deployed and all be access through the one ingress controller

## Namespace

- 
