Storage options in kubernetes

- Ephemeral
	- Does not survive restarts
	- Used as requried
	- Discarded after use
		- EmptyDir
			- Temporary space and fast cache
`kubectl run --image=ubuntu ubuntu -o yaml --dry-run=client --command sleep infinity | tee ubuntu_emptydir.yaml`

YAML
`cat <<EOF > ubuntu_emptydir.yaml`
`apiVersion: v1`
`kind: Pod`
`metadata:`
  `creationTimestamp: null`
  `labels:`
    `run: ubuntu`
  `name: ubuntu`
`spec:`
  `containers:`
  `- command:`
    `- sleep`
    `- infinity`
    `image: ubuntu`
    `name: ubuntu`
    `resources: {}`
    `volumeMounts:`
    `- mountPath: /cache`
      `name: cache-volume`
  `dnsPolicy: ClusterFirst`
  `restartPolicy: Always`
  `volumes:`
  `- name: cache-volume`
    `emptyDir: {`
      `medium: Memory,`
    `}`
`status: {}`
`EOF`


`kubectl apply -f ubuntu_emptydir.yaml`

`cd cache; df -h .` (cd into cache and view the tmpfs of the os)

`dd if=/dev/zero of=output oflag=sync bs=1024k count=1000`
- Persistent
	- Survives restarts
	- Survives removal of the container
	- Enterprise offerings available
	- Limited open source offerings
1. StorageClass
	1. Defines the type and chraracteristic of storage provided by cluster
2. Persistent volume (created from storage class)
3. PVC (a quest for storage by a user,)
	1. specifies the amount and characteristics of storage needed by a pod
		1. Can be done manually to create PVC or PV
		2. Dynamically, we create PVC, against the named storageClass, this then creates the PV for us
4. Backend storage does not traverse nodes
pod <-> nodes <-> shared storage (which can be accessed by other nodes)