# 5G Macro Core on Red Hat OpenShift
## OpenShift Networking Architecture & SMF 26A Deployment
**Internal Technical Architecture Review**

---

# PART 1 — OPENSHIFT NETWORKING ARCHITECTURE

## Slide 1 — 5G Macro Core on OpenShift
**OpenShift Networking Architecture**

- 5G Macro Core deployment on Red Hat OpenShift.
- Kubernetes-based Cloud Native Network Functions (CNFs).
- OVN-Kubernetes cluster networking.
- Multus-based secondary network connectivity.
- VLAN-based connectivity for OAM, internal and signaling networks.

## Slide 2 — Architecture Scope

This presentation covers:

1. OpenShift cluster networking.
2. OVN-Kubernetes overlay network.
3. Worker-node Pod CIDR allocation.
4. Kubernetes Service networking.
5. CNF multi-interface connectivity.
6. Multus and NetworkAttachmentDefinitions.
7. CLB architecture and configuration.
8. SMF 26A Helm installation and troubleshooting.

## Slide 3 — OpenShift Networking Architecture

**Network type:** OVN-Kubernetes

The cluster uses OVN-Kubernetes as its default networking provider.

Main components:

- Worker and control-plane nodes.
- OVN-Kubernetes logical networking.
- Geneve overlay encapsulation.
- Pod-to-Pod communication.
- Kubernetes Service networking.
- Multus for secondary network attachments.

**Traffic paths:**

- Default Pod traffic uses the OVN-Kubernetes network.
- Secondary CNF interfaces use additional network attachments.
- External network connectivity uses the configured VLAN interfaces.

## Slide 4 — OpenShift Cluster Network Configuration

| Parameter | Configured value |
|---|---|
| Network type | OVNKubernetes |
| Cluster network | `10.128.0.0/14` |
| Host prefix | `/23` |
| Service network | `172.30.0.0/16` |
| Cluster network MTU | `1400` |
| Generation | `8` |

**Key points:**

- Cluster network provides Pod IP allocation.
- Host prefix defines the subnet allocation per node.
- Service network provides ClusterIP addresses.
- Cluster network MTU applies to the default cluster network.

## Slide 5 — Worker Node Pod CIDR Allocation

Each worker node receives a `/23` Pod subnet.

| Worker node | Pod CIDR | Address range |
|---|---|---|
| worker01 | `10.131.0.0/23` | `10.131.0.0 – 10.131.1.255` |
| worker02 | `10.128.2.0/23` | `10.128.2.0 – 10.128.3.255` |
| worker03 | `10.130.2.0/23` | `10.130.2.0 – 10.130.3.255` |
| worker04 | `10.128.4.0/23` | `10.128.4.0 – 10.128.5.255` |
| worker05 | `10.131.2.0/23` | `10.131.2.0 – 10.131.3.255` |
| worker06 | `10.129.2.0/23` | `10.129.2.0 – 10.129.3.255` |
| worker07 | `10.131.4.0/23` | `10.131.4.0 – 10.131.5.255` |
| worker08 | `10.130.4.0/23` | `10.130.4.0 – 10.130.5.255` |

**Important:** Pod CIDRs are allocated to nodes from the cluster network range.

## Slide 6 — Pod Network vs Service Network

### Pod Network

- CIDR: `10.128.0.0/14`
- Provides IP addresses to Pods.
- Node-specific subnet allocation.
- Used for Pod-to-Pod communication.

### Service Network

- CIDR: `172.30.0.0/16`
- Provides Kubernetes ClusterIP addresses.
- Flat cluster-wide allocation pool.
- Not divided into per-node subnets.

**Key distinction:** Pod IPs identify individual Pods; Service IPs provide stable virtual access to application backends.

## Slide 7 — CNF Multi-Interface Architecture

A 5G Core CNF Pod can have multiple network interfaces.

| Interface | Example IP | Network | Purpose |
|---|---|---|---|
| `eth0` | `10.130.5.1/23` | OVN-Kubernetes | Cluster communication |
| `int0` | `10.0.133.103/22` | Secondary network | Internal 5G Core connectivity |
| `ext0` | `10.0.130.x` / `10.0.150.x` | Secondary network | External/OAM or signaling connectivity |

### eth0 — Default interface

- Attached through OVN-Kubernetes.
- Uses cluster Pod IP addressing.
- Supports cluster-internal communication, DNS and Service discovery.

### int0 — Internal interface

- Attached through Multus.
- Associated with internal VLAN connectivity.
- Used for internal 5G Core communication.

### ext0 — External interface

- Attached through Multus.
- Used for external-facing or OAM/signaling connectivity, depending on the NAD configuration.

**Note:** Confirm the actual CNI plugin and IP assignment from the deployed NetworkAttachmentDefinitions.

## Slide 8 — Worker Node Bonding & VLAN Architecture

Each worker node has the following VLAN interfaces configured on `bond2`.

### Physical network layout

```text
             Physical NICs / Network Uplinks
                         |
                         |
                       bond2
                  Bonded Interface
                         |
          +--------------+--------------+
          |              |              |
          |              |              |
      bond2.130      bond2.132      bond2.150
       VLAN 130       VLAN 132       VLAN 150
          |              |              |
      OAM / Mgmt      Internal       Signaling
          |              |              |
     10.0.130.x     10.0.132.0/22    10.0.150.x
```

| VLAN interface | VLAN | Network purpose | IP addressing |
|---|---:|---|---|
| `bond2.130` | 130 | OAM / Management | `10.0.130.x` |
| `bond2.132` | 132 | Internal Network | `10.0.132.0/22` |
| `bond2.150` | 150 | Signaling Network | `10.0.150.x` |

**Key point:** The bonded interface provides the common physical uplink, while VLAN subinterfaces separate the network traffic logically.

## Slide 9 — Multus and NetworkAttachmentDefinitions

Multus enables Pods to attach to additional networks beyond the default Kubernetes network.

### Network attachment flow

```text
              CNF Pod
                 |
       +---------+---------+
       |         |         |
      eth0      int0      ext0
       |         |         |
      OVN      Multus    Multus
                 |         |
                NAD       NAD
                 |         |
             bond2.132  bond2.130 /
                       bond2.150
```

**Key concepts:**

- `eth0`: default OVN-Kubernetes network.
- `int0`: internal secondary network.
- `ext0`: external secondary network.
- NAD defines the secondary network attachment.
- Multus invokes the configured CNI plugin.

## Slide 10 — CLBC OAM Network Configuration

The OAM configuration uses three logical configuration components:

1. NetworkAttachmentDefinition.
2. NetConfig ConfigMap.
3. ServiceConfig ConfigMap.

### Configuration sequence

```text
NAD
 |
 | Creates int0 and ext0 interfaces
 |
NetConfigMap
 |
 | Defines Pod external IPs,
 | VIPs and default gateway
 |
ServiceConfigMap
 |
 | Defines VIPs and service
 | forwarding rules
 |
CLBC Load Balancing
```

### OAM NAD configuration

**Internal interface**

- NAD: `nf-clbc-oam-int@int0`
- Master: `bond2.132`
- Subnet: `10.0.132.0/22`
- Range start: `10.0.133.103`
- Range end: `10.0.133.106`
- MTU: `1500`

**External interface**

- NAD: `nf-clbc-oam-ext@ext0`
- Master: `bond2.130`
- MTU: `1500`

## Slide 11 — OAM NetConfigMap

### Pod external IP allocation

| Pod | Interface | IP address |
|---|---|---|
| pod_0 | ext0 | `10.0.130.158/24` |
| pod_1 | ext0 | `10.0.130.159/24` |

### Virtual IP addresses

- VIP 1: `10.0.130.206`
- VIP 2: `10.0.130.207`

### Default gateway

`10.0.130.1`

**Purpose:** NetConfigMap defines the external IP addressing, VIP allocation and gateway configuration used by the CLBC OAM network.

## Slide 12 — OAM ServiceConfigMap

The ServiceConfigMap defines how service traffic is associated with the configured VIPs.

| Network function | Protocol | Port configuration | VIP |
|---|---|---|---|
| nf-netconf | TCP server | 22, 830, 831 | `10.0.130.206` |
| nf-metric | TCP client | 1–65000 | `10.0.130.206` |
| nf-userinterface | TCP client | 1–65000 | `10.0.130.206` |
| nf-resource | UDP server/client | 17799 / 1–65000 | `.206`, `.207` |
| nf-resource | TCP client | 1–65000 | `.207` |
| nf-dbmanager | TCP server | 1–65000 | `.206` |

### Important configuration fields

- Internal interface: `int0`
- Internal address: `10.0.133.107/22`
- External interface: `ext0`
- External VIPs: `10.0.130.206/24`, `10.0.130.207/24`
- Gateway: `10.0.130.1`

## Slide 13 — CLBC OAM Traffic Flow

```text
        OAM / External Network
                 |
          Default Gateway
           10.0.130.1
                 |
          OAM Virtual IPs
     10.0.130.206 / 10.0.130.207
                 |
             CLBC OAM
                 |
          ServiceConfigMap
                 |
       +---------+---------+
       |         |         |
    Netconf   Metric   Userinterface
       |         |         |
       +---------+---------+
                 |
             int0 / ext0
                 |
          OAM Management Pods
```

The CLBC OAM configuration provides the service VIP and forwarding definitions for management traffic.

## Slide 14 — Networking Validation Points

| Item | Validation required |
|---|---|
| ext0 master interface | Reconcile `bond2.130` versus references to `bond2.150` |
| Internal IP range | NAD ends at `.106`; ServiceConfig shows `.107/22` |
| eth0 example IP | Confirm `10.130.5.1/23` is an actual Pod IP |
| MTU | Cluster MTU 1400 versus secondary NAD MTU 1500 |
| CNI plugin | Confirm actual NAD plugin type |
| CLBC behaviour | Validate health checks, backend selection and failover |

---

# PART 2 — SMF 26A CLB ARCHITECTURE

## Slide 15 — 26A CLB Architecture Overview

The supplied CLB architecture image should be placed on this slide as the master reference diagram.

The architecture contains six protocol-grouped CLBs:

1. SBI
2. GTP-C
3. SCTP
4. UDP
5. TCP
6. OAM

Each CLB configuration follows the three-part pattern:

```text
NetworkAttachmentDefinition
             |
             v
       NetConfigMap
             |
             v
      ServiceConfigMap
             |
             v
        CLB Services
```

**Image placement:** Insert the supplied CLB architecture diagram.

## Slide 16 — SBI CLB: HTTP/2 Service Ingress

**YAML block:** `cpNfClbcSbi`

- Handles SBI-facing HTTP/2 ingress.
- Groups relevant SBI service connectivity.
- Replaces the legacy per-NF CNLB exposure model for the applicable paths.

**26A deployment note:**

- Istio ingressgateway is disabled.
- `cpNfClbcSbi` handles HTTP/2 SBI ingress directly.

**Image placement:** Reuse the SBI section of the supplied architecture image.

## Slide 17 — OAM CLB: Management Services

**YAML block:** `cpNfClbcOam`

Management services grouped under OAM include:

- Netconf
- Userinterface
- Metric
- Dbmanager
- Resource

### Network attachment

- Internal interface: `int0`
- Internal VLAN: 132
- External interface: `ext0`
- External OAM VLAN: 130

**Image placement:** Reuse the OAM section of the supplied architecture image.

## Slide 18 — UDP CLB Group

**YAML block:** `cpNfClbcUdp`

The UDP CLB groups selected UDP-based core network interfaces.

Examples from the supplied mapping:

- PFCP control interface.
- DNS-related connectivity.
- Other UDP service paths.

**Important:** Verify each NF-to-CLB mapping and port definition against the actual ServiceConfigMap.

**Image placement:** Reuse the UDP section of the supplied architecture image.

## Slide 19 — TCP CLB Group

**YAML block:** `cpNfClbcTcp`

The TCP CLB consolidates selected TCP-based service connectivity.

Example mapping:

- LI interface.
- UDSF interface.
- Other configured TCP services.

**Review points:**

- Service VIPs.
- Port ranges.
- Backend selection.
- Health-check behaviour.

**Image placement:** Reuse the TCP section of the supplied architecture image.

## Slide 20 — SCTP CLB Group

**YAML block:** `cpNfClbcSctp`

Dedicated SCTP protocol group in the 26A architecture.

Example mapping:

- Diameter interface.

**Review points:**

- SCTP local and remote addresses.
- Multihoming configuration.
- Routing.
- Failover behaviour.

**Image placement:** Reuse the SCTP section of the supplied architecture image.

## Slide 21 — GTP-C CLB Group

**YAML block:** `cpNfClbcGtpc`

Dedicated GTP-C protocol group.

**Review points:**

- GTP-C VIP.
- External address range.
- Backend endpoint list.
- Port mapping.
- Routing and failover.

**Image placement:** Reuse the GTP-C section of the supplied architecture image.

## Slide 22 — SMF Values YAML Anatomy: Four-Layer Architecture

The SMF `values.yaml` follows a top-to-bottom structure.

```text
+--------------------------------------------------+
| 1. GLOBAL & PLATFORM DEFAULTS                    |
|                                                  |
| global, tolerations, PVCs, ConfigMaps            |
| Registry, Valkey, Splunk, node affinity, storage |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
| 2. CLB LAYER                                     |
|                                                  |
| SBI | GTP-C | SCTP | UDP | TCP | OAM             |
| NAD + NetConfigMap + ServiceConfigMap            |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
| 3. SMF CORE INTERFACES                           |
|                                                  |
| PFCP, GTP-C, Diameter, DNS, LI, UDSF, Events     |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
| 4. OAM & MANAGEMENT PODS                         |
|                                                  |
| Netconf, UI, Metric, Dbmanager, Resource, Alert  |
+--------------------------------------------------+
```

### Layer 1 — Global and Platform Defaults

Key blocks:

- `global`
- `tolerations`
- `oamPvc`
- `cpPvc`
- `captPvc`

Defines:

- Cluster identity (`neId`).
- Harbor registry.
- Valkey / Redis.
- Fluentd / Splunk.
- Node affinity and tolerations.
- Storage class and PVC sizes.
- Platform integrations.

### Layer 2 — CLB Blocks

```text
cpNfClbcSbi
cpNfClbcGtpc
cpNfClbcSctp
cpNfClbcUdp
cpNfClbcTcp
cpNfClbcOam
```

Each CLB follows:

- NAD.
- NetConfigMap.
- ServiceConfigMap.

### Layer 3 — SMF Core Interfaces

Examples:

```text
cpSmfPdusess
cpSmfIpalloc
cpSmfPfcpc
cpSmfPfcpu
cpSmfRadintf

cpNfGtpcintf
cpNfDiamintf
cpNfDnsintf
cpNfLiintf
cpNfUdsfintf
cpNfEvts
cpNfNfmclient
```

Defines core NF replicas, resources and network connectivity.

### Layer 4 — OAM and Management Pods

Examples:

```text
oamNfNetconf
oamNfUserinterface
oamNfMetric
oamNfDbmanager
oamNfResource
oamNfAlert
oamSmfOfflinecharging
```

Defines management services and their connectivity.

## Slide 23 — CNLB to CLB: Architectural Shift

### Legacy CNLB model

- Per-NF Kubernetes Service of type `LoadBalancer`.
- `samsung.com/lb: cnlb` annotation.
- Individual NF exposure and VIP configuration.
- Distributed per-NF load-balancer configuration.

### 26A CLB model

- Six protocol-grouped CLBs.
- Dedicated GTP-C and SCTP groups.
- Shared NAD, NetConfigMap and ServiceConfigMap pattern.
- Core NF interfaces map to the relevant CLB `int0` VIP.

### Example NF mapping

| Core interface / NF | CLB |
|---|---|
| PFCP / selected UDP interfaces | `cpNfClbcUdp` |
| Diameter | `cpNfClbcSctp` |
| LI / UDSF | `cpNfClbcTcp` |
| SBI-facing functions | `cpNfClbcSbi` |
| Management services | `cpNfClbcOam` |

**Key takeaway:** The 26A design moves from individual NF load-balancer exposure to protocol-grouped CLB architecture.

## Slide 24 — Deployment Notes vs. smf_design.md

### Istio / ingressgateway

The design document still shows ingressgateway in the post-upgrade CLB architecture.

However, the supplied 26A deployment notes state:

- Istio is disabled.
- Istio ingressgateway is disabled.
- `cpNfClbcSbi` handles HTTP/2 SBI ingress directly.

### Six CLB blocks

The design diagram shows five CLB blocks, while its mapping table also references `cpNfClbcOam`.

This presentation includes all six:

1. SBI
2. GTP-C
3. SCTP
4. UDP
5. TCP
6. OAM

**Review action:** Use deployed Helm values and rendered manifests as the deployment source of truth.

---

# PART 3 — SMF 26A HELM INSTALLATION

## Slide 25 — SMF 26A Helm Installation Command

**Release:** `sasktel-smf-1`

**Namespace:** `sasktel-smf-1`

**Environment:** GSC Lab (RHOCP)

### Installation command

```bash
helm install sasktel-smf-1 . \
  -n sasktel-smf-1 \
  -f partial1_custom_values.yaml \
  -f partial2_resources.yaml \
  -f GSC_resource.yaml \
  -f smf_custom_final_edit_5_removedresourced.yaml \
  > rendered-manifests.yaml
```

### Values-file precedence

Helm merges values files in the order supplied.

When the same key appears in multiple files, the later file overrides the earlier value.

**Important:** The command is reproduced as supplied. Verify that the intended rendered-manifest capture method is being used.

---

# PART 4 — SMF 26A INSTALLATION TROUBLESHOOTING

## Slide 26 — Image and Cluster-Scoped Resource Issues

### Issue 1 — Corrupted Worker Node Image

**Impact**

Pod deployment failed because of a corrupted cached container image on a worker node.

**Troubleshooting**

The failure was isolated to the local image cache on the affected worker node.

**Resolution**

- Manually deleted the corrupted image from the worker node.
- Retriggered the deployment.

### Issue 2 — `clusterScopeResources.enabled` Set to False

**Impact**

The following PriorityClass objects were not created:

```text
sasktel-smf-1-high-priority
sasktel-smf-1-very-high-priority
```

Even after manually creating PriorityClass objects, the `nf-resource` Pod was still not created.

**Root cause**

HQ investigation confirmed that:

```yaml
global:
  resourceControl:
    clusterScopeResources:
      enabled: false
```

This disabled chart-managed cluster-scoped resources such as:

- PriorityClass.
- ClusterRole.
- ClusterRoleBinding.

**Resolution**

Update the Helm values:

```yaml
global:
  resourceControl:
    clusterScopeResources:
      enabled: true
```

Re-render and redeploy.

### Troubleshooting flow

```text
clusterScopeResources.enabled = false
                 |
                 v
       PriorityClass missing
                 |
                 v
       Manual PriorityClass
                 |
                 v
        nf-resource still missing
                 |
                 v
          HQ investigation
                 |
                 v
       Root cause identified
                 |
                 v
       Set enabled = true
                 |
                 v
             Resolved
```

**Key lesson:** Do not rely on manually patching individual cluster-scoped resources. Enable the Helm chart flag so all required cluster-level objects are rendered consistently.

## Slide 27 — Lab Capacity Optimization and PCRF Connectivity

### Issue 3 — High Resource Utilization

**Problem**

Default multi-replica sizing exceeded available GSC Lab worker capacity.

**Resolution**

- Reduced Deployment replicas to `1`.
- Reduced StatefulSet replicas to `1`.
- Pods were scheduled successfully within lab capacity.

### Issue 4 — Resource Quota Exceeded

**Problem**

CPU and memory requests and limits exceeded the available lab namespace and node budget.

**Resolution**

- Reduced resource allocation by 50%.
- Stabilized deployment within GSC Lab resource limits.

### Issue 5 — SMF to PCRF Link Down

**Problem**

Post-installation validation showed the SMF-to-PCRF connection was Down.

**Resolution**

- Enabled the `sync` function in the configuration.
- Verified that the SMF-to-PCRF link transitioned to UP.

### GSC Lab pre-install checklist

1. **Image hygiene:** Clear stale or corrupted cached images on affected worker nodes.
2. **Cluster-scope flag:** Verify `global.resourceControl.clusterScopeResources.enabled: true`.
3. **Lab sizing:** Keep GSC Lab resource overrides separate from production sizing.
4. **Post-install:** Confirm the sync function is enabled and verify the SMF-to-PCRF link state.

### Files referenced

| File | Purpose |
|---|---|
| `partial1_custom_values.yaml` | Base custom values |
| `partial2_resources.yaml` | Resource configuration |
| `GSC_resource.yaml` | GSC Lab resource overrides |
| `smf_custom_final_edit_5_removedresourced.yaml` | Final custom deployment values |

**Note:** Keep the GSC Lab one-replica and 50% resource-reduction overrides separate from production resource sizing.

---

# PART 5 — ARCHITECTURE REVIEW AND SIGN-OFF

## Slide 28 — Architecture Validation Checklist

| Area | Validation item |
|---|---|
| VLAN mapping | Reconcile `bond2.130`, `bond2.132` and `bond2.150` with NAD master interfaces |
| ext0 interface | Confirm whether the actual master is `bond2.130` or `bond2.150` for each network |
| Internal IP allocation | NAD range ends at `10.0.133.106`; ServiceConfig shows `10.0.133.107/22` |
| CNI plugin | Confirm actual Multus secondary CNI plugin type |
| MTU | Validate cluster MTU 1400 versus secondary NAD MTU 1500 |
| CLB health checks | Confirm backend health-check behaviour |
| CLB failover | Confirm backend selection and failover behaviour |
| Configuration reload | Confirm CLB configuration reload and startup dependencies |
| SMF–PCRF | Verify sync function and link state UP |

## Slide 29 — Deployment Evidence and Sign-off

Recommended evidence for final architecture review:

- OpenShift cluster network configuration.
- Worker-node network interfaces and VLAN configuration.
- NetworkAttachmentDefinitions.
- Pod network annotations.
- Helm-rendered manifests.
- CLB NetConfigMap and ServiceConfigMap.
- Pod status and scheduling information.
- SMF-to-PCRF connectivity validation.
- Packet captures for relevant signaling interfaces.

### Final takeaway

The 5G Macro Core deployment uses OVN-Kubernetes for default cluster networking and Multus-based secondary network attachments for telecom network connectivity.

The SMF 26A architecture introduces protocol-grouped CLBs, while the deployment experience highlights the importance of correct cluster-scoped Helm configuration, lab resource sizing and post-install connectivity verification.

---

# APPENDIX — TECHNICAL REFERENCES

## A. Network address summary

| Network | Address range | Purpose |
|---|---|---|
| Cluster Pod network | `10.128.0.0/14` | Default Pod networking |
| Kubernetes Service network | `172.30.0.0/16` | ClusterIP allocation |
| Internal VLAN 132 | `10.0.132.0/22` | Internal CNF connectivity |
| OAM VLAN 130 | `10.0.130.0/24` | OAM / Management |
| Signaling VLAN 150 | `10.0.150.0/24` | Signaling connectivity |

## B. CLB Configuration Pattern

```text
cpNfClbc*
    |
    +-- NetworkAttachmentDefinition
    |
    +-- NetConfigMap
    |
    +-- ServiceConfigMap
```

## C. SMF 26A CLB Names

```text
cpNfClbcSbi
cpNfClbcGtpc
cpNfClbcSctp
cpNfClbcUdp
cpNfClbcTcp
cpNfClbcOam
```

## D. Important Helm Configuration

```yaml
global:
  resourceControl:
    clusterScopeResources:
      enabled: true
```

## E. Important Validation Note

This document consolidates the supplied deployment notes. Validate the final network mappings, CNI plugin types, service definitions, MTU settings and CLB runtime behaviour against the actual deployed manifests before architecture sign-off.


---
### IMAGES to use

<img width="1705" height="3907" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/e9d22c61-e7d0-48d7-b850-33da2ce6b923" />

