Primary interface for users and system components
RESTful API

many forms of interactions with kubernetes API

Users interact with kube api using
- Kubectl
- Helm
- Client Libraries

User use these tools to create deployments, services, configmaps and reesources

Monitoring
- Metrics Server
- Prometheus

Kubescheduler
Kube-Controller-Manager
Etcd

Admission Controller

Kube api use admission controller to enforce policies and modify resources
- Enforce Quotas, set defaults, validate configs and perform other tasks
Useful for namespace management

**API Routing**
1. Request arrival (Https endpoint, listening on port 6443)
2. Route matching (Based on URL and Method, GET POST PUT DELETE)
3. Authentication: Such an as API Key or Token
4. Authorization (API server checks wether authenticated user has permission to perform the requested operation - determined by authorization mode)
	1. --authorization-mode-api-server
	2. if parameter not set, it will default to AlwaysAllow
5. Admission Controller 
	1. Reject based on policies, quotas, configs
6. Validation
7. Request Handling
8. Response Generation (Response is generated, HTTPs status code, include body with data/message)
9. Response Sending (sent back to client)

Custom Resource Definition - CRD (Extend kubernetes API)

Define resource types

**REQUEST TYPE** = ==GET==
**PROTOCOL** = ==HTTPS==
**HOST** = ==127.0.0.1==
**PORT** = ==6443==
**PATH** = ==/api/v1/nodes==
**QUERY** = ==?limit = 500==
**RESPONSE** = ==200 OK==


Kubectl proxy
Automatically handles auth with the API server by using the existing auth config, such as kubeconfig file or service account tokens. Allowing users to access API server without having to manually authenticate each time

Certificate Authority (CA)
- Trusted entity used by kube cluster for creating and verifying certs
- Core components of kubernetes
- Our kubeconfig file  will reference the pub key of the CA

[[KubeAPIScenario]]


