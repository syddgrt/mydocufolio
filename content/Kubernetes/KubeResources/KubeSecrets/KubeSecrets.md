Object for storing sensitive information
Use for passwords,token,keys

Dont need to store confidential information in your application

Secrets VS configMaps

Secrets 

API keys, credentials

ConfigMaps for configuration data (non sensitive data)


cat <<EOF > env-dump-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: ubuntu
  name: ubuntu
spec:
  containers:
  - command:
    - bash
    - -c
    - env; sleep infinity
    image: ubuntu
    name: ubuntu
    resources: {}
    **envFrom:**
    **- configMapRef:**
        **name: colour-configmap**
	**-secret:**
		**name: colour-secret**
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
EOF

