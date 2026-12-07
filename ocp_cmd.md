

##### You can retrieve the network configuration from a running cluster using the oc CLI:
```
oc get network.config.openshift.io cluster -o yaml
```

This gives you the spec (what was set in install-config.yaml):
```
apiVersion: config.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  networkType: OVNKubernetes
  serviceNetwork:
  - 172.30.0.0/16
```
Other useful views
```
# Human-readable summary
oc describe network.config/cluster

# Operator-level config (includes more detail)
oc get network.operator cluster -o yaml

# Just the network type
oc get network.config.openshift.io cluster -o jsonpath='{.spec.networkType}'

# Just the service CIDR
oc get network.config.openshift.io cluster -o jsonpath='{.spec.serviceNetwork}'

# Cluster operator health
oc get clusteroperator network
```

#### `install-config.yaml`  for a 3-master + 3-worker bare-metal (UPI) cluster using OVN-Kubernetes:
```
apiVersion: v1
baseDomain: example.com

metadata:
  name: my-cluster          # must match your DNS records

controlPlane:
  name: master
  replicas: 3
  hyperthreading: Enabled

compute:
  - name: worker
    replicas: 3
    hyperthreading: Enabled

networking:
  networkType: OVNKubernetes
  clusterNetwork:
    - cidr: 10.128.0.0/14   # Pod IP pool (~1M addresses)
      hostPrefix: 23        # each node gets a /23 (510 pod IPs)
  serviceNetwork:
    - 172.30.0.0/16         # Service ClusterIP pool (65,534 IPs)
  machineNetwork:
    - cidr: 192.168.0.0/16  # Node physical IP pool

platform:
  none: {}                  # required for bare-metal / UPI

pullSecret: '{"auths":{"quay.io":{"auth":"<base64>"}}}'
sshKey: 'ssh-ed25519 AAAA... user@host'
fips: false
```
```
# 1. Create a directory and put the file in it
mkdir my-cluster && cd my-cluster
# (paste the YAML above as install-config.yaml)

# 2. Generate the remaining manifests
openshift-install create manifests

# 3. (Optional) Edit generated manifests for further tuning

# 4. Create the infrastructure (VMs, LBs, etc.)
openshift-install create infrastructure

# 5. Create the ignition configs
openshift-install create ignition-configs

# 6. Deploy the cluster (via your platform tooling)
openshift-install wait-for bootstrap-complete
```
| Field | Value | Why |
|-------|-------|-----|
| `controlPlane.replicas` | **3** | etcd quorum requires odd number ≥ 3 |
| `compute[].replicas` | **3** | Your 3 worker nodes |
| `clusterNetwork.cidr` | `/14` | Enough for 510 nodes × 510 pods |
| `hostPrefix` | **23** | Each of your 6 nodes gets `10.128.x.0/23` |
| `machineNetwork` | Must cover your **actual** LAN | e.g. if nodes get IPs from `192.168.0.0/16`, use that |
| `platform.none: {}` | — | Required for UPI; replace with `aws`, `vsphere`, etc. for IPI |

