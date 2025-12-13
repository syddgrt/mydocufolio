is a workload API objects used to manage stateful applications

when we create a deployment with multiple pods
- each replicaset in it has its own ID
- Pod names are randomised
- Deployments are stateless
- Attaching a PV to a deployment can make it stateful
	- BUT, all pods in the deployment will share the same volume
	- thus, data will be the same for all the pods

Stateful sets maintain a "sticky" identity for each pod that is part of the stateful set

- Three instances
- Instance 1
	- nginx-0
	- pod
	- pvc
	- pv
- Instance 2
	- nginx-1
	- pod
	- pvc
	- pv
- Instance 3
	- nginx-2
	- pod
	- pvc
	- pv
Stateful sets are valuable for those that requires
1. Stable Unique network identifiers
	1. We use a headless service (ClusterIP with no IP address)
2. Stable persistent storage
3. Ordered Graceful Deployment and Scaling
4. Ordered Automated Rolling Updates