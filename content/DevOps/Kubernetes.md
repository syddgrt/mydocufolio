The peak of everything

Kubernetes is a container orchestration, refer [[When to use kubernetes]]

Kubernetes is “run container on cluster"

It does:

- if container die, k8s say and restart it ([[RestartPolicy]])
    
- if traffic high, k8s say can add more pods ([[Autoscaling]])
    
- if want to deploy a new version, we can do rolling update, to update the apps, without downtime ([[Rolling Strategy]])
- control where containers run

Basically container babysitter + manager + security guard.

More information -

[[KubeAPI]]

[[KubeConfigMaps]]

[[KubeJobs]]

[[KubeLabel]]

[[KubeNetworkPolicies]]

[[KubePodDisruption]]

[[KubeRBAC]]

[[Kube-Scheduler]]

[[KubeSecrets]]

[[KubeSecurity]]

[[KubeServices]]

[[StatefulSets]]

[[KubeStorage]]


