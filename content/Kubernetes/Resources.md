| **Resource**       | **Category**   | **Purpose**                                                                                                                                           |
| ------------------ | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pod**            | Compute Unit   | The **smallest deployable unit** in Kubernetes. A wrapper for one or more containers that share network, storage, and a lifecycle.                    |
| **Node**           | Infrastructure | A **worker machine** (VM or physical) where Pods are scheduled to run. It includes the **Kubelet** and **Kube-Proxy**.                                |
| **Namespace**      | Organization   | Provides a **logical grouping** and scope for resources within a cluster, aiding multi-tenancy and resource segregation.                              |
| **[[Deployment]]** | Workload       | Provides **declarative updates** for Pods and ReplicaSets. It defines the desired state for an application and manages rolling updates and rollbacks. |
| **Service**        | Networking     | An **abstraction** that provides a stable IP address and DNS name to access a logical set of Pods (e.g., load balancing internal traffic).            |
| **ReplicaSet**     | Workload       | Ensures a specified number of identical **Pod replicas** are running at all times. Deployments manage ReplicaSets.                                    |
| **DaemonSet**      | Workload       | Ensures a **copy of a Pod runs on _all_ or selected Nodes**. Used for cluster-wide services like logging agents or monitoring daemons.                |
| **ConfigMap**      | Configuration  | Stores **non-sensitive** configuration data in key-value pairs for applications to consume.                                                           |
| **Secret**         | Configuration  | Stores **sensitive data** (passwords, tokens) securely (though data is only base64 encoded and needs encryption at rest).                             |
| **Job / CronJob**  | Workload       | **Job** runs a Pod to completion for **one-off tasks**. **CronJob** creates Jobs on a **repeating schedule**.                                         |
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml | tee nginx-deployment.yaml | kubectl apply -f -

kubectl rollout status
- allows vieweing live on the rollout status of the rollout process
- for example
- kubectl set image deployment/nginx nginx=nginx:alpine && kubectl rollout status deployment/nginx (change the image to nginx:alpine and seeing live rollout status)
	- Depends on the maxsurge, value, the rollout will apply simultaneous updates to a few pods(replicas) at a time

 strategy:
    rollingUpdate:
      maxSurge: 25% (Increase Up to 25% of the pods desired amount during update process)
      maxUnavailable: 25% (Up to 25% of the pods can be unavailable during the update process)
Deployment
- Deployment is the current configuration of an existing file, this is the **source of truth**
Deployment file
- Deployment file is a yaml file where you can write declarative yaml code in it, to specify your desired configurations. Not using yaml file is possible, but it will automatically generate a deployment for you based on defaults, you can change them by specifying your own deployment.yaml, this is the **source of intent**

ReplicaSet
- Changing image of a deployment, triggers rollout, that will restart the pods with the new image, this will create a new replicaset to manage the rollout of the updated service. The old replicaSet will be slowly scaled down to zero replicas. This process allows slow turn based basis updating, to ensure application uptime

DaemonSet
- Ensures a copy of a specific pod is running on all nodes in a kube cluster (useful for cluster wide services like log collection, monitoring agents, networking tools, where each nodes need to have a running instance of this pod that runs these services.)

Kubectl expose deployment/nginx 
- This will expose the endpoints

Services will be automatically create by creating deployment, but exposing the ports require expose

Can then do kubectl get endpoints to verify


**ClusterIP, available within Cluster Only**

NodePort

To get external traffic into your cluster

![[Pasted image 20251102154158.png]]

This nginx service Port 80 is


### 1. ClusterIP (You are correct)

- **What it is:** The default type. It gives your service an internal IP address (`CLUSTER-IP`).
    
- **Purpose:** **Internal communication only.** Pods inside the cluster can talk to this service, but nothing outside the cluster can reach it.
    
- **Analogy:** It's like an office extension number. Anyone inside the building can dial it, but no one outside the building can.
    

### 2. NodePort (You are correct)

- **What it is:** Opens a specific high-numbered port (the `NodePort`) on **every single node** in your cluster.
    
- **Purpose:** **Basic external access.** It forwards traffic from `http://<Node_IP>:<NodePort>` to the service's internal `ClusterIP`.
    
- **Analogy:** It's like the building's side door. It gets you inside, but it's not the main entrance, and you need to know which door (port) to use.
    

### 3. LoadBalancer (You are partially correct)

- **What it is:** The **production-ready** way to get traffic into your cluster.
    
- **How it works:** This service type automatically tells your cloud provider (like AWS, Azure, or GCP) to create an **external Load Balancer** (a _real_ one, outside of Kubernetes).
    
- **This new Load Balancer gets its own public, stable IP address.** It then automatically directs traffic to the `NodePort` on your nodes.
    
- **Analogy:** This is the building's **main public entrance**. It has a permanent, well-known address, and it distributes visitors (traffic) efficiently to the right place inside.
    
- **Note:** This only works if you're running Kubernetes on a cloud provider that supports it.
    

### 4. ExternalName

- **What it is:** The simple one. It doesn't use IPs or ports.
    
- **Purpose:** It just maps the service name to an external DNS name (like `google.com`).
    
- **Analogy:** It's a simple sign in the lobby that says "The 'cafeteria' service is actually located at `my-other-building.com`."