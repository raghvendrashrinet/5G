# ARPing — Example

## Command

```bash
arping -I <interface> -c <count> <target_ip>   
```

```bash
oc exec -n ss-amfmme svc-mme-anintf-sctp-0 \
  -c engine -- arping -I ext0 -c 5 10.0.150.74
```
| Flag | Meaning |
|------|---------|
| `-I ext0` | Send ARP out of `ext0` interface |
| `-c 5` | Send 5 ARP requests |
| `10.0.150.74` | Target IP to resolve |

```
Pod (10.0.150.70)
     │
     │  ARP Request (broadcast): "Who has 10.0.150.74?"
     ▼
┌─────────────────────────────────────────┐
│         L2 Broadcast Domain (VLAN)      │
│                                         │
│  Pod A (10.0.150.70)  → "Not me"        │
│  Pod B (10.0.150.74)  → "That's me!"    │  ← ARP Reply
│  Pod C (10.0.150.80)  → "Not me"        │
└─────────────────────────────────────────┘   
```
