# Lab 01: VLANs, trunking and router-on-a-stick

## Objective

Split one small office into staff, voice, guest and management VLANs, carry them over 802.1Q trunks, route between them on one router interface, hand out addresses with DHCP, and keep guests off the internal network.

## Topology

```mermaid
flowchart TB
  R1[R1 router<br/>G0/0 trunk] --- |G0/1 trunk| SW1[SW1]
  SW1 --- |G0/2 trunk| SW2[SW2]
  SW1 --- PC1[Staff PC + IP phone<br/>G1/0]
  SW2 --- PC2[Staff PC + IP phone<br/>G1/0]
  SW2 --- G1[Guest laptop<br/>G1/2]
```

## Addressing

| VLAN | Name | Subnet | Gateway (R1) | DHCP range |
|---|---|---|---|---|
| 10 | STAFF | 10.10.10.0/24 | 10.10.10.1 | .21 to .254 |
| 20 | VOICE | 10.10.20.0/24 | 10.10.20.1 | .21 to .254 |
| 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 | .21 to .254 |
| 99 | MGMT | 10.10.99.0/24 | 10.10.99.1 | none, static |
| 999 | NATIVE-UNUSED | none | none | none |

| Device | Management address |
|---|---|
| SW1 | 10.10.99.11 |
| SW2 | 10.10.99.12 |

## Build

Paste [R1.cfg](configs/R1.cfg), [SW1.cfg](configs/SW1.cfg) and [SW2.cfg](configs/SW2.cfg).

Design choices worth knowing:
- The native VLAN is moved to 999, which carries nothing. Untagged traffic on a trunk is a classic VLAN hopping path.
- Trunks only allow the VLANs in use. A VLAN that is not on the trunk cannot leak across it.
- `switchport nonegotiate` turns off DTP, so a user cannot turn an access port into a trunk.
- Access ports carry a data VLAN and a voice VLAN. The phone tags voice traffic with VLAN 20 and passes the PC's untagged traffic into VLAN 10.
- The guest ACL sits inbound on the guest subinterface and blocks every private range, so guests get internet only.
- On IOSvL2 and Catalyst 3560/3750, trunks need `switchport trunk encapsulation dot1q` before `switchport mode trunk`. Catalyst 2960 and 9000 only do 802.1Q and reject the command; leave it out there.

## Verify

| Command | Device | Expected |
|---|---|---|
| `show vlan brief` | SW1, SW2 | VLANs 10, 20, 30, 99, 999 exist; access ports in the right VLAN |
| `show interfaces trunk` | SW1, SW2 | Trunks up, native VLAN 999, allowed 10,20,30,99 |
| `show interfaces Gi1/0 switchport` | SW1 | Access VLAN 10, voice VLAN 20, negotiation off |
| `show ip interface brief` | R1 | G0/0.10, .20, .30, .99 up/up |
| `show ip dhcp binding` | R1 | Leases for the PCs and phones |
| `ping 10.10.10.1` from a staff PC | PC | Success |
| `ping 10.10.10.25` from the guest laptop | Guest | Fails: blocked by GUEST-IN |
| `show ip access-lists GUEST-IN` | R1 | Match counters rising on the deny lines |

## Break and fix

Try each fault, write down what you see, then fix it.

1. On SW2 Gi0/2, set `switchport trunk native vlan 1`. What does CDP log, and what happens to traffic?
2. On SW1 Gi0/2, remove VLAN 20 from the allowed list. Which devices lose service and why do the PCs still work?
3. Put the guest laptop port in VLAN 10 by mistake. How would you find it from R1 alone?
4. Delete `encapsulation dot1Q 30` from G0/0.30. What does `show ip interface brief` show, and what do guests see?

<details>
<summary>Answers</summary>

1. CDP logs `%CDP-4-NATIVE_VLAN_MISMATCH`. Untagged frames land in different VLANs on each side. With only tagged VLANs allowed here, little breaks right away, which is exactly why the mismatch goes unnoticed until someone relies on it.
2. Phones behind SW2 lose their path to the voice gateway because VLAN 20 no longer crosses the trunk. PCs keep working because VLAN 10 is still allowed.
3. `show ip dhcp binding` shows the laptop's MAC with a 10.10.10.x lease. Then `show mac address-table address <mac>` on the switches finds the port.
4. The subinterface stays up/up but has no VLAN to listen on, so guests get no DHCP lease and self-assign 169.254.x.x.

</details>
