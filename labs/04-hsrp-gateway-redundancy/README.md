# Lab 04: HSRP gateway redundancy

## Objective

Give every VLAN a default gateway that survives the loss of a distribution switch or its uplink, and keep the active gateway on the same switch as the spanning-tree root so traffic does not take a detour.

## Topology

```mermaid
flowchart TB
  CORE[Upstream router 10.255.0.1] --- |Gi0/0 10.255.1.0/30| DSW1[DSW1<br/>HSRP active, STP root]
  CORE --- |Gi0/0 10.255.2.0/30| DSW2[DSW2<br/>HSRP standby, backup root]
  DSW1 --- |trunk| DSW2
  DSW1 --- |trunk| ASW1[ASW1]
  DSW2 --- |trunk| ASW1
  ASW1 --- H[Hosts in VLAN 10 and 20]
```

| VLAN | Subnet | Virtual IP | DSW1 | DSW2 |
|---|---|---|---|---|
| 10 | 10.20.10.0/24 | 10.20.10.1 | 10.20.10.2 | 10.20.10.3 |
| 20 | 10.20.20.0/24 | 10.20.20.1 | 10.20.20.2 | 10.20.20.3 |

Reuse the Layer 2 and STP setup from [lab 02](../02-stp-protection), with DSW1 as root for both VLANs.

## Build

Paste [DSW1.cfg](configs/DSW1.cfg) and [DSW2.cfg](configs/DSW2.cfg).

Design choices:
- HSRP version 2 allows group numbers up to 4095, so the group number can match the VLAN number. That makes `show standby brief` readable.
- DSW1 has priority 110, DSW2 keeps the default 100. Preemption on both lets DSW1 take back the active role after it recovers. `preempt delay minimum 60` gives routing a minute to converge before it takes over.
- DSW1 tracks its uplink. If Gi0/0 goes down, its priority drops by 20 to 90, below DSW2, and DSW2 becomes active. Without tracking, DSW1 would stay active and black-hole traffic.
- MD5 authentication stops a stray device from joining the group with a higher priority.
- HSRP active and STP root on the same switch: frames from hosts go straight to the active gateway instead of crossing the inter-switch link.

## Verify

| Command | Device | Expected |
|---|---|---|
| `show standby brief` | DSW1 | Groups 10 and 20 Active, priority 110, preempt P |
| `show standby brief` | DSW2 | Standby, priority 100 |
| `show standby vlan 10` | DSW1 | Virtual MAC 0000.0C9F.F00A, tracking object 1 up |
| `show track 1` | DSW1 | Interface Gi0/0 line-protocol Up |
| `ping 10.20.10.1` then `show ip arp 10.20.10.1` | Host | Virtual MAC, not a physical one |

## Break and fix

1. Shut DSW1 Gi0/0. Run a continuous ping from a host to the upstream router during the change.
2. Bring it back. When does DSW1 become active again, and why not right away?
3. Remove `standby 10 preempt` from DSW1, then reload DSW2.
4. Change the authentication key on DSW2 only.

<details>
<summary>Answers</summary>

1. The track object goes down, DSW1 priority falls to 90, DSW2 preempts and becomes active. Expect one or two lost pings with default timers.
2. After the 60-second preempt delay, DSW1 takes the active role back.
3. DSW1 stays standby after DSW2 comes back, because without preempt the current active keeps the role even with a lower priority.
4. Each switch ignores the other's hellos, both go Active, and both answer for the virtual IP. Logs show authentication failures. Duplicate active gateways cause intermittent loss.

</details>
