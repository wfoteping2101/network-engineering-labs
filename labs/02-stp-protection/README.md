# Lab 02: Spanning tree protection

## Objective

Put the root bridge where you designed it, keep it there, and stop the three most common Layer 2 outages: a looped patch cable, a rogue switch, and a broadcast storm.

On an unprotected access layer, one looped patch cable can take down a whole building. The fix takes five lines per port.

## Topology

```mermaid
flowchart TB
  DSW1[DSW1<br/>root, priority 4096] --- |Gi0/0| DSW2[DSW2<br/>backup root, priority 8192]
  DSW1 --- |Gi0/1 to ASW1 Gi0/1| ASW1[ASW1 access]
  DSW2 --- |Gi0/1 to ASW1 Gi0/2| ASW1
  ASW1 --- U[User ports Gi1/0 to Gi1/3]
```

VLANs 10, 20, 30 and 99 exist on all three switches. All inter-switch links are 802.1Q trunks.

## Build

Paste [DSW1.cfg](configs/DSW1.cfg), [DSW2.cfg](configs/DSW2.cfg) and [ASW1.cfg](configs/ASW1.cfg).

What each feature does:

| Feature | Where | Why |
|---|---|---|
| Rapid PVST+ | All switches | Converges in about a second instead of 30 to 50 |
| Priority 4096 / 8192 | DSW1 / DSW2 | Root and backup root are chosen, not left to the lowest MAC address |
| PortFast | User ports | Ports forward right away; no 30-second wait and no topology change on every PC reboot |
| BPDU guard | User ports | A port that hears a BPDU shuts down. Catches looped cables and unmanaged switches |
| Root guard | Distribution ports facing access | A downstream switch that claims to be root is blocked instead of taking over |
| Loop guard | Access uplinks | If BPDUs stop arriving on a blocking port, it stays blocked instead of forwarding into a loop |
| Storm control | User ports | Caps broadcast and multicast so a storm on one port cannot flood the site |
| Errdisable recovery | Access switch | Ports shut by BPDU guard come back after five minutes, so nobody has to drive out for a cable |

## Verify

| Command | Device | Expected |
|---|---|---|
| `show spanning-tree root` | Any | Root ID for every VLAN is DSW1's MAC with priority 4096 + VLAN |
| `show spanning-tree vlan 10` | ASW1 | Gi0/1 root port, Gi0/2 alternate (blocking) |
| `show spanning-tree summary` | ASW1 | Mode rapid-pvst, BPDU guard and loop guard enabled |
| `show spanning-tree interface Gi1/0 detail` | ASW1 | Port is edge, BPDU guard enabled |
| `show storm-control broadcast` | ASW1 | Upper level 5.00% on user ports |

## Break and fix

1. Patch Gi1/0 to Gi1/1 on ASW1. What happens, and how fast?
2. Connect a new switch to ASW1 Gi1/3 with `spanning-tree vlan 10 priority 0`. Then connect it to a DSW1 port configured like Gi0/1 instead.
3. Shut DSW1. Who becomes root, and how long does traffic stop?
4. Remove storm control and generate a broadcast flood from one host. Watch CPU on all three switches.

<details>
<summary>Answers</summary>

1. The first BPDU out of one port arrives on the other; BPDU guard err-disables it within a second. `show interfaces status err-disabled` shows the port, and the log shows `%SPANTREE-2-BLOCK_BPDUGUARD`. Errdisable recovery brings it back in 300 seconds; if the loop is still there it goes down again.
2. On ASW1 Gi1/3 the BPDU guard shuts the port. On the DSW1 root-guard port the port goes root-inconsistent (`show spanning-tree inconsistentports`) and recovers by itself once the superior BPDUs stop.
3. DSW2 becomes root because its priority is next lowest. With Rapid PVST+ the access switch moves its alternate port to forwarding in about a second.
4. Without storm control every switch floods the broadcasts out every port in the VLAN, CPU climbs and management access slows. With storm control at 5% the port drops the excess and sends a trap.

</details>
