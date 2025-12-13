Allows pods to be active, in any way, during "voluntary" disruption

during maintenance, updates, node autoscaling

PDB != Replica

Replica is involuntary disruption
PDB is voluntary disruption\

kubectl create pdb nginx -selector

[[KubePodDisruptionBudget]]


