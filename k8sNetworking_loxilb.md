Kubernetes assigns the default network to a pod by creating an isolated Linux network namespace via the Container Runtime (e.g., containerd) and invoking the cluster’s primary Container Network Interface (CNI) plugin to attach a virtual Ethernet (veth) pair and assign a cluster-routable IP address (eth0).

<img width="677" height="492" alt="image" src="https://github.com/user-attachments/assets/782c8b5b-aa1f-48d9-8ee4-d8e901621952" />

### Part 1: Kubernetes Default Pod Networking (Single-NIC Model)

By design, native Kubernetes enforces a one-NIC-per-pod model (eth0). Every pod gets its own IP address, and all pods can communicate with each other directly without Network Address Translation (NAT).

##### 1. The Step-by-Step Lifecycle of Pod Network Creation

When a pod is scheduled onto a worker node, the following sequence executes before any application container starts:
- 1. Pod Sandbox Creation (CRI): The Kubelet instructs the Container Runtime Interface (CRI, such as containerd or CRI-O) to call RunPodSandbox.
- 2. Network Namespace (netns) Isolation: The runtime launches a lightweight infrastructure container (commonly called the pause container). The Linux kernel creates an isolated Network Namespace (netns) for this pause container, containing only a loopback (lo) interface. All application containers within that pod join this exact same netns (which is why containers in the same pod share localhost and port space).
- 3. CNI Invocation: The Container Runtime reads the CNI configuration file on the host (located in /etc/cni/net.d/, e.g., 10-calico.conflist or 05-cilium.conflist) and executes the primary CNI binary located in /opt/cni/bin/ with the ADD command, passing the pod's netns path and container ID.
- 4. Virtual Ethernet (veth) Wiring: The primary CNI plugin (Calico, Cilium, Flannel, etc.) creates a veth pair—a virtual cable with two ends:
   *Pod End: Moved inside the pod's netns and renamed to eth0*
   *Host End: Left in the worker node's root netns (e.g., cali1234abcd or vethXYZ), attached either to a Linux bridge (cni0) or directly into the host's routing table / eBPF datapath.*

 - 5. IPAM & Routing Configuratio
      - The CNI invokes an IPAM (IP Address Management) plugin to allocate a unique IP from the node's Pod CIDR (e.g., 10.244.1.15/24) and assigns it to eth0 inside the pod.
      - The CNI configures the default gateway (0.0.0.0/0) inside the pod to route all outbound traffic out of eth0 toward the host-side veth interface
To inspect how Kubernetes wires the default network (eth0) on a worker node, you trace the link from the Pod's pause container down to its Linux Network Namespace (netns) and match the veth pair interface indexes (ifindex) between the pod and the host.
### veth pair
```
+-------------------------------------------------------------------+

| KUBERNETES WORKER NODE (Root Network Namespace)                   |
|                                                                   |
|   [ Physical NIC: ens3 (192.168.1.10) ]                           |
|          ^                                                        |
|          | (Host Routing Table / eBPF / Linux Bridge)             |
|          v                                                        |
|   [ Host veth: cali8a9b1c2d ]  <-- ifindex: 15 (linked to @if3)   |
+----------|--------------------------------------------------------+
           |  Virtual Ethernet Cable (veth pair)
+----------|--------------------------------------------------------+

|          v                                                        |
|   [ Pod eth0: 10.244.1.15/24 ] <-- ifindex: 3  (linked to @if15)  |
|          |                                                        |
|   [ lo: 127.0.0.1 ]                                               |
|                                                                   |
| POD NETWORK NAMESPACE (/var/run/netns/cni-xxxx-xxxx)              |
| (Owned by the Pod's 'pause' container)                            |
+-------------------------------------------------------------------+

```


`eth0@if15: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP mode DEFAULT
    link/ether 5e:8c:1a:4b:90:12 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    veth`  
    - • 3: — The interface index (ifindex) of eth0 inside the pod.
    - • @if15 — The peer interface index on the host side of the veth cable.
    - • veth — Confirms the driver type is a virtual Ethernet pair.
```
ip addr show eth0

ip route show
   default via 169.254.1.1 dev eth0
   169.254.1.1 dev eth0 scope link
```




---
5G Telecom CNFs (AMF, SMF, UPF) cannot rely solely on this single default interface because:

#### For Traffic Isolation
OAM (management), SBI (HTTP/2 control plane), N2/N4 (SCTP/PFCP signaling), and N3/N6 (high-throughput GTP-U user plane) must reside on isolated VLANs/VRFs

Standard CNI overlays (like VXLAN) introduce encapsulation overhead, struggle with SCTP multi-homing, and cannot bypass the Linux kernel for line-rate packet processing (SR-IOV / DPDK

### Multus
Kubernetes adds additional NICs to a pod using `Multus CNI`,   
a "meta-plugin" that acts as a CNI delegator—invoking your cluster's primary CNI to create eth0 and then invoking secondary CNI plugins `(such as macvlan, ipvlan, or sriov) `to attach extra interfaces `(net1, net2, etc.) `into the same pod network namespace.

**Adding Additional NICs to a Pod (Multus CNI**

<img width="675" height="407" alt="image" src="https://github.com/user-attachments/assets/ccef556a-2b7a-4915-aa3a-5fff91dc577d" />

- `eth0 (Default Network):` Carries Kubernetes control traffic, DNS, CoreDNS, metrics, and health probes.
- `net1, net2, ... (Secondary Networks):` Defined via Kubernetes Custom Resources called NetworkAttachmentDefinition (NAD).

  ### Step-by-Step Configuration of Secondary NICs

  ##### Step 1: Define a NetworkAttachmentDefinition (NAD)
  A NAD specifies which CNI plugin to run, which physical/VLAN parent interface on the worker node to bind to, and how to assign IPs (IPAM).

  example creating a MACVLAN interface over VLAN 100 (ens3.100) using Whereabouts (cluster-wide dynamic IPAM for secondary networks)
```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: n2-sctp-net
  namespace: 5g-core
spec:
  config: '{
      "cniVersion": "0.3.1",
      "type": "macvlan",
      "master": "ens3.100",
      "mode": "bridge",
      "ipam": {
        "type": "whereabouts",
        "range": "172.16.10.0/24",
        "exclude": [
          "172.16.10.1/32"
        ]
      }
    }'
```
#### Step 2: Attach the Secondary NIC to a CNF Pod
Add the k8s.v1.cni.cncf.io/networks annotation to your Pod or Deployment spec. You can specify custom interface names (@n2) and even static IPs if required 

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: amf-pod-0
  namespace: 5g-core
  annotations:
    # Syntax: <nad-name>@<interface-name-inside-pod>
    k8s.v1.cni.cncf.io/networks: '[
      {
        "name": "n2-sctp-net",
        "interface": "n2",
        "ips": ["172.16.10.15/24"]
      }
    ]'
spec:
  containers:
    - name: amf
      image: open5gs-amf:latest

```
*If you omit "interface": "n2", Multus automatically names the interfaces net1, net2, etc., in the order listed*

##### 3. Choosing the Right Secondary CNI Plugin for Telecom CNFs

| CNI Plugin | Underlying Mechanism | Best Telecom Use Case | Trade-offs |
|---|---|---|---|
| **MACVLAN** | Assigns a unique MAC address to the pod sub-interface directly on the host NIC. | Control Plane (N2/NGAP, N4/PFCP) | High performance, full L2 visibility, supports SCTP; requires NIC promiscuous mode or switch MAC learning. |
| **IPVLAN (L2/L3)** | Shares the host NIC's MAC address across pods; routes by IP. | Control Plane / Cloud environments | Works where cloud hypervisors block multiple MACs (AWS/GCP); no broadcast/multicast (ARP/DHCP). |
| **SR-IOV CNI** | Passes a hardware PCIe Virtual Function (VF) directly into the pod netns (or DPDK). | User Plane UPF (N3/N6 GTP-U) | Line-rate packet throughput, ultra-low latency, kernel bypass (DPDK); requires SR-IOV capable NICs & Device Plugin. |

##### 4. Critical Routing Gotcha in Multi-NIC Pods
When a pod gets a second interface (n2), the default gateway (0.0.0.0/0) remains on eth0.

```
Pod Routing Table:
0.0.0.0/0       via 169.254.1.1 dev eth0   <-- Default route stays on eth0!
172.16.10.0/24  dev n2 proto kernel        <-- Only local subnet routes via n2

```
---

### Module 3: Integrating LoxiLB with Multi-NIC Telecom CNFs
##### 1. Visual Architecture: In-Cluster Multus Deployment
 LoxiLB runs as a privileged Pod/DaemonSet inside the same namespace (e.g., 5g-core) and attaches to the exact same Multus NetworkAttachmentDefinitions (n2-sctp-net, n3-gtpu-net) as your CNF pods.

```
                       [ External gNB / RAN ]
                         (10.50.0.100)
                               |
                 SCTP / NGAP to VIP: 172.16.10.200
                               |
                   [ Physical NIC: ens3.100 ] (VLAN 100)
                               |
             +-----------------+-----------------+

             | (MACVLAN)                         | (MACVLAN)
             v                                   v
+-------------------------+         +-------------------------+

| LOXILB POD              |         | AMF POD 1               |
|                         |         |                         |
| [ eth0: 10.244.1.20 ]   |         | [ eth0: 10.244.1.21 ]   |
| (API / kube-loxilb RPC) |         | (K8s Control / Metrics) |
|                         |         |                         |
| [ n2: 172.16.10.10 ]    |         | [ n2: 172.16.10.15 ]    |
| [ VIP: 172.16.10.200 ]  |         | (NGAP Listener :38412)  |
|   ^                     |         |   ^                     |
|   | (eBPF TC/XDP Hook)  |         +---|---------------------+
|   +--- FullNAT / DSR ---+-------------+
+-------------------------+             |
             |                          v
             |             +-------------------------+
             +------------>| AMF POD 2               |

                           | [ n2: 172.16.10.16 ]    |
                           +-------------------------+
```
LoxiLB splits its architecture into two distinct components:
1. Control Plane (kube-loxilb):
	• Runs as a Kubernetes Deployment watching Service, Endpoints / EndpointSlice, and Pod objects.
	• When you create a LoadBalancer Service with loadBalancerClass: loxilb.io/loxilb, kube-loxilb inspects the target pods' Multus annotations (k8s.v1.cni.cncf.io/network-status) to discover their secondary interface IPs (172.16.10.15, 172.16.10.16) instead of their default eth0 IPs.
	• It pushes the VIP-to-Endpoint mapping via REST API over eth0 to the LoxiLB data-plane pod(s).
2. Data Plane (loxilb eBPF Engine):
	• Upon startup, LoxiLB attaches compiled eBPF programs (llb_ebpf_main.o on Linux TC ingress/egress hooks, or llb_xdp_main.o on XDP driver hooks) directly onto its attached interfaces (n2, n3).
	• VIP Binding: LoxiLB dynamically assigns the External VIP (172.16.10.200) to its n2 interface (or advertises it via BGP / GARP).
	• Kernel-Bypass Packet Forwarding: When an SCTP or GTP-U packet hits n2, LoxiLB's eBPF program intercepts it in the NIC driver/TC layer before the Linux TCP/IP stack processes it, performs connection-tracking lookup, rewrites headers (SNAT/DNAT), and hairpins/forwards it straight back out n2 to the target AMF/UPF pod.



3. Solving the Multi-NIC Asymmetric Routing Problem

Remember the routing gotcha from Module 2? Because AMF Pod 1 still has its default gateway (0.0.0.0/0) on eth0, sending traffic directly from an external subnet (10.50.0.100) would fail on return.
LoxiLB solves this cleanly using fullnat mode (loxilb.io/lbmode: fullnat):

```
1. Ingress (gNB -> LoxiLB):
   Src IP: 10.50.0.100 (gNB)  -->  Dst IP: 172.16.10.200 (LoxiLB VIP)

2. LoxiLB eBPF FullNAT Translation:
   Src IP: 172.16.10.10 (LoxiLB n2 IP) --> Dst IP: 172.16.10.15 (AMF n2 IP)

3. Egress Reply (AMF -> LoxiLB):
   AMF sees Src IP 172.16.10.10 is on its local /24 subnet!
   It replies directly via 'n2' (never touching 'eth0' default gateway).
```

---

### Module 4: Production YAML Manifests & CLI Verification

1. Deploy the loxilb Data-Plane Pod (Multus-Attached)

In an in-cluster Multus setup, loxilb must run inside the same namespace as your 5G CNFs (5g-core) and attach to the exact same NetworkAttachmentDefinitions (n2-sctp-net, n3-gtpu-net).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: loxilb-lb
  namespace: 5g-core
  labels:
    app: loxilb-app
spec:
  selector:
    matchLabels:
      app: loxilb-app
  template:
    metadata:
      labels:
        app: loxilb-app
      annotations:
        # Attach LoxiLB to the same secondary Multus networks as the 5G CNFs
        k8s.v1.cni.cncf.io/networks: '[
          {
            "name": "n2-sctp-net",
            "interface": "n2",
            "ips": ["172.16.10.10/24"]
          }
        ]'
    spec:
      containers:
        - name: loxilb
          image: ghcr.io/loxilb-io/loxilb:latest
          imagePullPolicy: Always
          command: ["/root/loxilb-io/loxilb/loxilb"]
          # --blacklist=eth0 prevents LoxiLB from attaching eBPF hooks to default K8s management NIC
          args:
            - "--blacklist=eth0"
            - "--prometheus"
          ports:
            - containerPort: 11111 # REST API port used by kube-loxilb
            - containerPort: 2222  # BGP / Cluster sync port
          securityContext:
            privileged: true
            capabilities:
              add:
                - NET_ADMIN
                - NET_RAW
                - SYS_ADMIN
          volumeMounts:
            - name: lib-modules
              mountPath: /lib/modules
              readOnly: true
      volumes:
        - name: lib-modules
          hostPath:
            path: /lib/modules

```

2. Deploy kube-loxilb (Control-Plane Operator)

kube-loxilb watches Kubernetes Service resources and programs the loxilb-lb pod via its REST API (port 11111).

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: kube-loxilb
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kube-loxilb
rules:
  - apiGroups: [""]
    resources: ["nodes", "pods", "services", "endpoints", "secrets"]
    verbs: ["get", "list", "watch", "update", "patch"]
  - apiGroups: ["discovery.k8s.io"]
    resources: ["endpointslices"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingressclasses", "ingresses"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kube-loxilb
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kube-loxilb
subjects:
  - kind: ServiceAccount
    name: kube-loxilb
    namespace: kube-system
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kube-loxilb
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kube-loxilb
  template:
    metadata:
      labels:
        app: kube-loxilb
    spec:
      serviceAccountName: kube-loxilb
      containers:
        - name: kube-loxilb
          image: ghcr.io/loxilb-io/kube-loxilb:latest
          args:
            # Discover loxilb pods matching app=loxilb-app in namespace 5g-core
            - "--loxiURL=http://loxilb-lb.5g-core:11111"
            - "--setRoles=0.0.0.0"
            - "--cidrPools=defaultPool=172.16.10.200/32"

```

3. Expose the 5G AMF N2 Service via LoxiLB Annotations

Now, create a Kubernetes LoadBalancer service targeting your AMF pods. The annotations instruct kube-loxilb to bind the VIP to the n2-sctp-net Multus network using fullnat mode and SCTP health probes.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: amf-n2-vip
  namespace: 5g-core
  annotations:
    # 1. Tell kube-loxilb which Multus NAD IP to extract from AMF pods
    loxilb.io/multus-nets: "n2-sctp-net"
    # 2. Use FullNAT so AMF replies back to LoxiLB on n2 (avoiding eth0 default gateway)
    loxilb.io/lbmode: "fullnat"
    # 3. Assign the static N2 VIP that gNBs are configured to dial
    loxilb.io/staticIP: "172.16.10.200"
    # 4. Active SCTP INIT health probe against AMF pods
    loxilb.io/probetype: "sctp"
    loxilb.io/probeport: "38412"
spec:
  # Crucial: Tells standard cloud-controller/MetalLB to ignore this Service
  loadBalancerClass: loxilb.io/loxilb
  type: LoadBalancer
  selector:
    app: open5gs-amf
  ports:
    - name: ngap-sctp
      port: 38412
      targetPort: 38412
      protocol: SCTP
```

4. End-to-End Packet Flow & CLI Verification (loxicmd)

Once applied, inspect the LoxiLB data plane directly using loxicmd inside the loxilb pod.
A. Check Programmed Load-Balancer Rules
```
kubectl exec -n 5g-core ds/loxilb-lb -- loxicmd get lb -o wide
```
**Notice how ENDPOINT IP shows the Multus n2 IPs (172.16.10.15, 172.16.10.16) rather than the pods' eth0 IPs!**


B. Verify eBPF Hooks Attached to n2  

```
kubectl exec -n 5g-core ds/loxilb-lb -- tc filter show dev n2 ingress
```

C. Inspect Live SCTP Connection Tracking (conntrack)   
When a gNB establishes an N2 NGAP association to 172.16.10.200:38412, verify the live eBPF state:
```
kubectl exec -n 5g-core ds/loxilb-lb -- loxicmd get ct

```




|   EXT IP      | PORT  | PROTO |    NAME    | MARK | SEL |  MODE   |   ENDPOINT IP   | TARGET PORT | WEIGHT | STATE  |
|---------------|-------|-------|------------|------|-----|---------|-----------------|-------------|--------|--------|
| 172.16.10.200 | 38412 | sctp  | amf-n2-vip | 0    | rr  | fullnat | 172.16.10.15    | 38412       | 1      | active |
|               |       |       |            |      |     |         | 172.16.10.16    | 38412       | 1      | active |



---
### Module 5: High Availability (HA) & Hitless SCTP Failover
Two (or more) LoxiLB instances run on separate worker nodes, attached to the same Multus secondary network (n2-sctp-net), sharing a floating VIP and synchronizing eBPF conntrack tables in real time.

<img width="627" height="617" alt="image" src="https://github.com/user-attachments/assets/39790a03-5c85-43af-a4be-cbdcf988dcda" />

2. Key Mechanisms Behind Hitless Failover

1. Cluster Election & VIP Ownership (or BGP ECMP):
	• L2 Mode (GARP): One LoxiLB instance holds the MASTER role for the VIP (172.16.10.200) and responds to ARP requests. If Node 1 fails, Node 2 detects missed heartbeats, promotes itself to MASTER, binds 172.16.10.200 to n2, and broadcasts a Gratuitous ARP (GARP) to update switch MAC tables immediately.
	• L3 Mode (BGP ECMP): Both LoxiLB instances advertise 172.16.10.200/32 via BGP to the Top-of-Rack (ToR) router using Maglev consistent hashing so both nodes deterministically pick the same backend AMF pod without needing state sync for stateless flows, while still syncing stateful NAT entries.
2. Real-Time eBPF conntrack Synchronization:
	• Whenever a new SCTP INIT / COOKIE-ECHO establishes an N2 session on LoxiLB Node 1, its user-space daemon reads the newly created eBPF conntrack map entry (including the allocated FullNAT source port and target AMF IP) and replicates it over UDP (port 2222) to LoxiLB Node 2.
	• When Node 2 takes over the VIP, the packet hits an already-populated conntrack entry, preserving exact IP/port translations so the gNB and AMF never experience an SCTP ABORT or socket reset.



3. Production HA Configuration (loxilb & kube-loxilb)

To run two clustered LoxiLB pods on separate worker nodes, deploy two dedicated single-replica Deployments (or a StatefulSet with per-pod cluster flags) pinned via nodeSelector or podAntiAffinity.

Step 1: LoxiLB Instance 1 (loxilb-node1)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loxilb-node1
  namespace: 5g-core
  labels:
    app: loxilb-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: loxilb-app
      instance: node1
  template:
    metadata:
      labels:
        app: loxilb-app
        instance: node1
      annotations:
        k8s.v1.cni.cncf.io/networks: '[
          {
            "name": "n2-sctp-net",
            "interface": "n2",
            "ips": ["172.16.10.11/24"]
          }
        ]'
    spec:
      nodeSelector:
        kubernetes.io/hostname: worker-node-1
      containers:
        - name: loxilb
          image: ghcr.io/loxilb-io/loxilb:latest
          command: ["/root/loxilb-io/loxilb/loxilb"]
          args:
            - "--blacklist=eth0"
            # Enable HA clustering: --cluster=<peer-ip> --self=<index>
            - "--cluster=172.16.10.12"
            - "--self=0"
            - "--ka=172.16.10.12:172.16.10.11"
          securityContext:
            privileged: true
            capabilities:
              add: ["NET_ADMIN", "NET_RAW", "SYS_ADMIN"]
```
Step 2: LoxiLB Instance 2 (loxilb-node2)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loxilb-node2
  namespace: 5g-core
  labels:
    app: loxilb-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: loxilb-app
      instance: node2
  template:
    metadata:
      labels:
        app: loxilb-app
        instance: node2
      annotations:
        k8s.v1.cni.cncf.io/networks: '[
          {
            "name": "n2-sctp-net",
            "interface": "n2",
            "ips": ["172.16.10.12/24"]
          }
        ]'
    spec:
      nodeSelector:
        kubernetes.io/hostname: worker-node-2
      containers:
        - name: loxilb
          image: ghcr.io/loxilb-io/loxilb:latest
          command: ["/root/loxilb-io/loxilb/loxilb"]
          args:
            - "--blacklist=eth0"
            - "--cluster=172.16.10.11"
            - "--self=1"
            - "--ka=172.16.10.11:172.16.10.12"
          securityContext:
            privileged: true
            capabilities:
              add: ["NET_ADMIN", "NET_RAW", "SYS_ADMIN"]

```

Step 3: Update kube-loxilb to Program Both Instances

Update kube-loxilb arguments so it discovers and programs all pods matching app=loxilb-app simultaneously and enables L2 VIP failover (--fallBack):

```yaml
          args:
            - "--setLB=app=loxilb-app"
            - "--setRoles=0.0.0.0"
            - "--cidrPools=defaultPool=172.16.10.200/32"
            - "--fallBack"

```

Step 4: Enable Maglev Consistent Hashing on the N2 Service

Add the loxilb.io/selection: maglev annotation to your amf-n2-vip Service so backend selection remains deterministic across cluster nodes:

```yaml
metadata:
  name: amf-n2-vip
  namespace: 5g-core
  annotations:
    loxilb.io/multus-nets: "n2-sctp-net"
    loxilb.io/lbmode: "fullnat"
    loxilb.io/selection: "maglev"
    loxilb.io/staticIP: "172.16.10.200"
    loxilb.io/probetype: "sctp"
    loxilb.io/probeport: "38412"

```


4. Verifying HA State & Failover via loxicmd


A. Check Cluster Role Status on Both Nodes

```
kubectl exec -n 5g-core deploy/loxilb-node1 -- loxicmd get ha
kubectl exec -n 5g-core deploy/loxilb-node2 -- loxicmd get ha
```
output ex
# On loxilb-node1:

| INSTANCE |   HA STATE   |
|----------|--------------|
| default  | MASTER       |

# On loxilb-node2:

| INSTANCE |   HA STATE   |
|----------|--------------|
| default  | BACKUP       |




