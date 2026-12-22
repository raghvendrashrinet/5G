# MME S1AP Trace & Network Diagnostics

## 1. S1AP Trace Analysis

### Trace Overview

| Field | Value |
|-------|-------|
| Protocol | S1AP |
| Message Type | Initial UE Message |
| Direction | RAN → MME (uadpf101) |
| Entity | mme-comm-787c864c7-wd2nz / MME / EMSC / MM_SESS_584 |
| Time | 2026-12-22 04:31:51:093 |
| eNB UE S1AP ID | 0xB3 |

### NAS Message: Attach Request

| Field | Value |
|-------|-------|
| NAS Msg Type | Attach Request |
| Security Header | No Security Protection |
| EPS Attach Type | Combined EPS/IMSI Attach |
| NAS Key Set Id | TSC(0) KSI(7) |
| EPS Mobile Identity | GUTI (234 15 H'0001 H'01 H'08000044) |
| TMSI Status | Invalid |
| Last Visit TAI | MCC(234) MNC(15) TAC(H'0001) |
| Additional Update Type | SMS Only |

### ESM Container: PDN Connectivity Request

| Field | Value |
|-------|-------|
| NAS Msg Type | PDN Connectivity Request |
| EPS Bearer Identity | 0 |
| PDN Type | IPv4 |
| NAS Request Type | Initial Attach |
| ESM Info Transfer | Request |

### UE Network Capabilities (Security)

| Algorithm | Supported |
|-----------|-----------|
| EEA | 0, 1, 2, 3 |
| EIA | 0, 1, 2, 3 |
| UEA | None |
| UCS2 | No |

### Voice Domain Preference

| Field | Value | Meaning |
|-------|-------|---------|
| UE Voice Mode | **Voice Centric** | UE prioritises voice over data |
| Voice Domain Preference | **IMS PS Pref, CS Second** | VoLTE preferred, CS Fallback as fallback |

> The UE is configured for **VoLTE** (IMS over PS), falling back to CS if VoLTE is unavailable.

### IMS Request?

**No.** This trace shows only:
- Attach Request (Combined EPS/IMSI)
- PDN Connectivity Request for default IPv4 bearer

**No IMS APN request, no ESM Information Request for IMS, no SIP REGISTER.** The IMS PDN connection and SIP REGISTER come **after** initial attach completes.

---

## 2. ARPing from MME Pod

### Command

```bash
oc exec -n ss-amfmme svc-mme-anintf-sctp-0 \
  -c engine -- arping -I ext0 -c 5 10.0.150.74   
