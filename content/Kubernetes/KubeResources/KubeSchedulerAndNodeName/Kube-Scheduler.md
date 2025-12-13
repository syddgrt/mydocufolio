1. Pod is created - kube scheduler will take this on as a task to complete
2. Checks available resources and identifies the best node to run on
3. Pod Place - assigns the pod to a anode
4. Kubelet running on a chosen node starts the pod

3 Main sets of operation
1. **Filtering** If a pod requires more memory than a certain node has available, that node would be filtered out
2. **Scoring,** the scheduler scores the individual nodes to find the most appropriate node
3. **Binding,** a pod is bound to a node using the binding object
	1. By creating a bounding object, bound a pod to a node
	2. Name of node, is stored in the nodename field in the pod itself
	3. Pod will then official be assigned to the node
	4. Kubelet for the node, will then recognize the new pod, and will be able to run it

Create and run your own Schedulers.

[[KustomScheduler]]
