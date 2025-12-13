
Kubernetes securityContext

Privilege and access control for a pod or container

by adding securityContext
runasuser
runasgroup

inside yaml file under spec:

secuirtycontext
allowPrivilegeEscalation: false

cannot go into /rootshell when you can kubectl exec -it into a instance

AdmissionControllers
- Gatekeepers controlling what pods can and cannot do
- Enforce Critical Security Policies
- Reduces atack vectors
- Modular approach 
Kyverno or OpenPolicyAgent

Falco is an open source kubernetes security for detecting abnormal behaviour and ptential security threats
OpenID Connect is authentication OAuth2.0 framework
Kubescape is a tool that can scan kubernetes cluster, mainly for scanning any potential misconfiguration that could expose your cluster to threats

Kyverno and Open policy

