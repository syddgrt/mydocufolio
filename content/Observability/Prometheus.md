
kube-prom operator : simpies the config of a prom based monitoring stack with prom running on port 9090 (solution for setting up promtheus and grafana together in a kube cluster)

alert manager - a statefulset which handles alerts

Node exporter - provides useful information for hardware and os metrics that will exposed by the kernel

Kube-state-metrics - gathers metrics about state of objects via kube api

prom adapter - adapts information from kube to prom metrics

grafana - observability stacks



![[Pasted image 20251109143503.png]]

Example of using prometheus, it generates these data, with these data, can pipe to a grafana stack to then visualize them