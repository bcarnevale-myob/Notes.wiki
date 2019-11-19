## What is Kubernetes

- Container orchestration solution
  - Docker swarm is an alternative for simple solutions
- Makes scaling simple
- Supports many network and storage vendors
- Uses Docker host to host applications in the form of containers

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

## Services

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

### ClusterIP

- Service created a virtual IP inside the cluster to enable communication between different services

### Load balancers

- Provisions a load balancer for the application in supported cloud providers

## Basic Concepts