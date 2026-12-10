# Lab 06: QoS for voice

## Objective

Keep calls clear when the internet circuit is full. Trust markings from phones at the access edge, mark softphone audio that arrives unmarked, and give voice a strict priority queue at the WAN edge, shaped just under the circuit speed so the queue lives on your router and not on the provider's.

## Topology

```mermaid
flowchart LR
  P[IP phone + PC] --- |Gi1/0 voice VLAN 20| ASW[Access switch]
  S[Laptop with Teams] --- |Gi1/1 VLAN 10| ASW
  ASW --- |trunk| R[WAN router<br/>Gi0/0 LAN, Gi0/1 WAN]
  R --- |100 Mbps circuit| ISP[(Internet)]
```

## Why shaping matters

A 1 Gbps router port on a 100 Mbps circuit never feels congested, so its queues never engage. The provider's equipment drops packets instead, without caring which ones are voice. Shaping to 95 Mbps moves the bottleneck onto your router, where the priority queue can protect voice.

## Classes

| Class | DSCP | Treatment |
|---|---|---|
| Voice media | EF (46) | Strict priority, capped at 30% of the shaped rate |
| Call signaling | CS3 (24), AF31 (26) | Guaranteed 5% |
| Everything else | Default | Fair queuing for the remaining bandwidth |

## Build

Paste [ASW.cfg](configs/ASW.cfg) and [WAN-R.cfg](configs/WAN-R.cfg).

Notes:
- The access switch config uses `mls qos`, which applies to Catalyst 2960, 3560 and 3750 and IOSvL2. Catalyst 9000 switches trust DSCP by default and use MQC instead; on those, use `auto qos voip cisco-phone` on phone ports as a starting point.
- `trust device cisco-phone` only trusts markings when CDP sees a Cisco phone. Other phones need `mls qos trust dscp` with the phone vendor's guidance.
- Microsoft recommends source ports 50000 to 50019 for Teams audio when client port ranges are configured in the Teams admin center. The marking policy uses that range. Check your tenant settings before relying on it.
- The priority queue is capped at 30%. An uncapped priority queue can starve everything else if something marks bulk traffic as EF.

## Verify

| Command | Device | Expected |
|---|---|---|
| `show mls qos interface Gi1/0` | ASW | Trust state: trust dscp, trust device: cisco-phone |
| `show policy-map interface Gi0/0 input` | WAN-R | TEAMS-AUDIO packets matched and marked EF |
| `show policy-map interface Gi0/1 output` | WAN-R | Shaper at 95 Mbps, VOICE class with priority, matches rising during calls |
| Packet capture on Gi0/1 | WAN-R | Voice RTP packets carry DSCP 46 |

## Break and fix

1. Saturate the circuit with a large download while on a call, first without the WAN policy, then with it.
2. Remove the shaper and keep only the child policy on Gi0/1. Repeat the test.
3. Remark everything from a test PC as EF.

<details>
<summary>Answers</summary>

1. Without the policy, audio breaks up and jitter climbs. With it, calls stay clean and the download slows a little.
2. The queues on a 1 Gbps port never fill at 100 Mbps, so the child policy does nothing and calls break up again.
3. The 30% cap on the priority queue protects the rest of the traffic. Fix the source with an ingress policy that remarks untrusted EF to default.

</details>
