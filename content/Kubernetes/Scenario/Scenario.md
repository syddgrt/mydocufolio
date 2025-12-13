#### A Theoretical Scenario

Imagine you have a Pod running on a node. The node suddenly becomes **NotReady**, but it continues servicing workloads that were already running. In other words, the containers are still active even though the node has stopped reporting it’s health (via the kubelet).  

#### Step 1 - All nodes are healthy  

root@control-plane:~# kubectl get nodes
NAME            STATUS   ROLES                  AGE   VERSION
control-plane   Ready    control-plane,master   33s   v1.31.0+k3s1
worker-1        Ready    <none>                 27s   v1.31.0+k3s1
worker-2        Ready    <none>                 26s   v1.31.0+k3s1

####   
Step 2 - We run a simple Deployment  

root@control-plane:~# kubectl create deployment --image=nginx nginx -o yaml --dry-run=client | kubectl apply -f -
deployment.apps/nginx created

####   
Step 3 - The Pod is scheduled onto a node (worker-2)  

root@control-plane:~# kubectl get pods -o wide
NAME                     READY   STATUS    RESTARTS   AGE   IP          NODE       NOMINATED NODE   READINESS GATES
nginx-676b6c5bbc-f88sf   1/1     Running   0          17s   10.42.2.2   worker-2   <none>           <none>

####   
Step 4 - We Simulate a kubelet failure

The node becomes NotReady, in this case, I’m simulating this behaviour by stopping the kubelet on the node in question (where k3s is involved, this means stopping k3s-agent) -  

root@worker-2:~# systemctl stop k3s-agent.service

  
After a short period, the node status updates and changes from `Ready`, to `NotReady` -  

root@control-plane:~# kubectl get nodes
NAME            STATUS   ROLES                  AGE     VERSION
control-plane   Ready    control-plane,master   2m36s   v1.31.0+k3s1
worker-1        Ready    <none>                 2m30s   v1.31.0+k3s1
worker-2        Ready    <none>                 2m29s   v1.31.0+k3s1

root@control-plane:~# kubectl get nodes
NAME            STATUS     ROLES                  AGE     VERSION
control-plane   Ready      control-plane,master   3m5s    v1.31.0+k3s1
worker-1        Ready      <none>                 2m59s   v1.31.0+k3s1
worker-2        NotReady   <none>                 2m58s   v1.31.0+k3s1

  
Our Pod continues to run, after all, the kubelet originally passed this to the containerd runtime on worker-2 and containerd is still functioning as expected on the node. At the moment, kubectl will report that the pod is still running on the NotReady node -  

root@control-plane:~# kubectl get pods -o wide
NAME                     READY   STATUS    RESTARTS   AGE     IP          NODE       NOMINATED NODE   READINESS GATES
nginx-676b6c5bbc-f88sf   1/1     Running   0          2m29s   10.42.2.2   worker-2   <none>           <none>

  
In the Kubernetes Documentation, the area of interest here is Node controller - [https://kubernetes.io/docs/concepts/architecture/nodes/#node-controller](https://kubernetes.io/docs/concepts/architecture/nodes/#node-controller). At the time, there is a reference that is particularly important that I would like you to remember:

”_If a node remains unreachable: triggering_ [_API-initiated eviction_](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/) _for all of the Pods on the unreachable node. By default,_ **_the node controller waits 5 minutes_** _between marking the node as_ `_Unknown_` _and submitting the first eviction request.”_

#### Step 5 - What happens next

If we then watched this pod, after approximately 5 minutes, the first eviction request will take place and the pod will move to an available node, in this example we see it move from worker-2 to worker-1, the old pod however will remain in a Terminating state (we’ll come back to this) -  

root@control-plane:~# while true
> do
> kubectl get pods -o wide | grep -v NAME
> sleep 5
> done
nginx-676b6c5bbc-f88sf   1/1     Running   0          2m58s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m3s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m8s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m13s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m18s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m23s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m28s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m33s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m38s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m44s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m49s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m54s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          3m59s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m4s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m9s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m14s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m19s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m24s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m29s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m34s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m40s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m45s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m50s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          4m55s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m    10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m5s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m10s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m15s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m20s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m25s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m30s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m35s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m41s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m46s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m51s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          5m56s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m1s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m6s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m11s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m16s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m21s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m26s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m31s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m37s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m42s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m47s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m52s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          6m57s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          7m2s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          7m7s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          7m12s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Running   0          7m17s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating         0          7m22s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-wq75l   0/1     ContainerCreating   0          2s      <none>      worker-1   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating         0          7m27s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-wq75l   0/1     ContainerCreating   0          7s      <none>      worker-1   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating   0          7m33s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-wq75l   1/1     Running       0          13s     10.42.1.2   worker-1   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating   0          7m38s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-wq75l   1/1     Running       0          18s     10.42.1.2   worker-1   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating   0          7m43s   10.42.2.2   worker-2   <none>           <none>
nginx-676b6c5bbc-wq75l   1/1     Running       0          23s     10.42.1.2   worker-1   <none>           <none>
nginx-676b6c5bbc-f88sf   1/1     Terminating   0          7m48s   10.42.2.2   worker-2   <none>           <none>

  
An area that is confusing in the documentation, it states - “_between marking the node as_ `_Unknown_` _and submitting the first eviction request”_

If we check with `kubectl get nodes` - the node, remains NotReady, it doesn’t change to `Unknown` as it indicates.

If you were to issue a `kubectl describe` against the node, this is where you’ll see the status as `Unknown`. Behind the scenes, the command `kubectl get nodes` rolls this up into `NotReady`.

Therefore, it is actually `Unknown` but you have to describe the node to actually see this 🙂  

root@control-plane:~# kubectl get nodes
NAME            STATUS     ROLES                  AGE   VERSION
control-plane   Ready      control-plane,master   11m   v1.31.0+k3s1
worker-1        Ready      <none>                 11m   v1.31.0+k3s1
worker-2        NotReady   <none>                 11m   v1.31.0+k3s1

^^^^ It is shown here as NotReady

root@control-plane:~# kubectl describe node/worker-2
Name:               worker-2
Roles:              <none>
Labels:             beta.kubernetes.io/arch=arm64
                    beta.kubernetes.io/instance-type=k3s
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=arm64
                    kubernetes.io/hostname=worker-2
                    kubernetes.io/os=linux
                    node.kubernetes.io/instance-type=k3s
Annotations:        alpha.kubernetes.io/provided-node-ip: 172.19.0.3
                    flannel.alpha.coreos.com/backend-data: {"VNI":1,"VtepMAC":"02:7f:7f:d2:c4:29"}
                    flannel.alpha.coreos.com/backend-type: vxlan
                    flannel.alpha.coreos.com/kube-subnet-manager: true
                    flannel.alpha.coreos.com/public-ip: 172.19.0.3
                    k3s.io/hostname: worker-2
                    k3s.io/internal-ip: 172.19.0.3
                    k3s.io/node-args: ["agent","--kubelet-arg","eviction-hard=imagefs.available\\u003c1%,nodefs.available\\u003c1%"]
                    k3s.io/node-config-hash: Y2YJXFJB3HS5ITQ7HI4YLWI2AZTXKBI3XMRYHIOJJLD6BJZRB6PQ====
                    k3s.io/node-env: {"K3S_TOKEN":"********","K3S_URL":"<https://control-plane:6443>"}
                    node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Thu, 28 Aug 2025 11:41:29 +0000
Taints:             node.kubernetes.io/unreachable:NoExecute
                    node.kubernetes.io/unreachable:NoSchedule
Unschedulable:      false
Lease:
  HolderIdentity:  worker-2
  AcquireTime:     <unset>
  RenewTime:       Thu, 28 Aug 2025 11:43:40 +0000
Conditions:
  Type             Status    LastHeartbeatTime                 LastTransitionTime                Reason              Message
  ----             ------    -----------------                 ------------------                ------              -------
  MemoryPressure   Unknown   Thu, 28 Aug 2025 11:43:00 +0000   Thu, 28 Aug 2025 11:44:21 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
  DiskPressure     Unknown   Thu, 28 Aug 2025 11:43:00 +0000   Thu, 28 Aug 2025 11:44:21 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
  PIDPressure      Unknown   Thu, 28 Aug 2025 11:43:00 +0000   Thu, 28 Aug 2025 11:44:21 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
  Ready            Unknown   Thu, 28 Aug 2025 11:43:00 +0000   Thu, 28 Aug 2025 11:44:21 +0000   NodeStatusUnknown   Kubelet stopped posting node status.

^^^^ See this line above Ready = Unknown

  
And going back to why the Pod is stuck in Terminating. At this point, the Node is still unavailable and therefore, it cannot be Terminated. Remember that Kubernetes uses the API Server for communication and at present, there is no route to Kubelet and Containerd for worker-2.

If we re-enable the kubelet on worker-2, the Pod will terminate -  

root@worker-2:~# systemctl start k3s-agent.service

root@control-plane:~# kubectl get pods -o wide
NAME                     READY   STATUS    RESTARTS   AGE     IP          NODE       NOMINATED NODE   READINESS GATES
nginx-676b6c5bbc-wq75l   1/1     Running   0          6m31s   10.42.1.2   worker-1   <none>           <none>

####   
Key Takeaway

Be aware that when a node stops reporting:

- It first becomes **NotReady**
    
- Existing workloads may keep running on the Node if the circumstances permit
    
- After ~**5 minutes**, the Node Controller evicts Pods and reschedules them onto healthy nodes
    
- A `kubectl describe` on the Node, will show this Node Ready Status as `Unknown`