# Lab 03: OSPF multi-area

## Objective

Run OSPFv2 across two areas, authenticate every adjacency, keep OSPF off user-facing interfaces, and summarize a branch into one route at the area border.

## Topology

```mermaid
flowchart LR
  R1[R1<br/>RID 1.1.1.1<br/>LAN 10.0.1.0/24] --- |10.0.12.0/30<br/>area 0| R2[R2 ABR<br/>RID 2.2.2.2]
  R2 --- |10.0.23.0/30<br/>area 1| R3[R3<br/>RID 3.3.3.3<br/>LANs 10.1.0.0/24 to 10.1.3.0/24]
```

| Device | Interface | Address | Area |
|---|---|---|---|
| R1 | Gi0/0 | 10.0.1.1/24 (LAN) | 0 |
| R1 | Gi0/1 | 10.0.12.1/30 | 0 |
| R2 | Gi0/1 | 10.0.12.2/30 | 0 |
| R2 | Gi0/2 | 10.0.23.1/30 | 1 |
| R3 | Gi0/2 | 10.0.23.2/30 | 1 |
| R3 | Lo1 to Lo4 | 10.1.0.1/24 to 10.1.3.1/24 | 1 |

## Build

Paste [R1.cfg](configs/R1.cfg), [R2.cfg](configs/R2.cfg) and [R3.cfg](configs/R3.cfg).

Design choices:
- OSPF is enabled per interface (`ip ospf 1 area x`) instead of with `network` statements, so the config shows exactly which interface is in which area.
- `passive-interface default` keeps OSPF from sending hellos on LANs. Only the transit links are made active.
- Transit links are `point-to-point`: no DR/BDR election and faster adjacency.
- `auto-cost reference-bandwidth 100000` makes 1, 10 and 100 Gbps links get different costs. It must be the same on every router.
- Authentication uses a key chain with HMAC-SHA-256 (IOS XE 16.x and later). On classic IOSv 15.x, use the MD5 lines in the comments instead.
- R2 summarizes the four branch LANs into 10.1.0.0/22 with `area 1 range`. R1 learns one inter-area route instead of four, and a flapping branch LAN does not ripple into area 0.
- R2 installs a discard route to Null0 for the summary automatically, which prevents loops for unused parts of the /22.

## Verify

| Command | Device | Expected |
|---|---|---|
| `show ip ospf neighbor` | R2 | Two FULL neighbors, state `FULL/  -` (point-to-point) |
| `show ip ospf interface brief` | R1 | Gi0/1 P2P, Gi0/0 listed but passive |
| `show ip route ospf` | R1 | `O IA 10.1.0.0/22` via 10.0.12.2, not four /24 routes |
| `show ip route 10.1.0.0 255.255.252.0` | R2 | Summary to Null0 |
| `show ip ospf database summary` | R1 | One type 3 LSA for 10.1.0.0/22 from 2.2.2.2 |
| `show ip ospf interface Gi0/1` | R1 | Cryptographic authentication enabled |

## Extend: stub area

Area 1 only has one way out. Make it totally stubby on R2 with `area 1 stub no-summary` and on R3 with `area 1 stub`. R3's table shrinks to its own routes plus one inter-area default route.

## Break and fix

1. Change R3's hello interval on Gi0/2 to 5 seconds.
2. Change the key string on R2 Gi0/1 only.
3. Make R1 Gi0/1 passive.
4. Set the reference bandwidth on R2 only to the default.

<details>
<summary>Answers</summary>

1. The adjacency drops. Hello and dead timers must match. `debug ip ospf hello` shows "Mismatched hello parameters".
2. The R1–R2 adjacency drops; `show ip ospf neighbor` on R1 is empty and the log shows authentication mismatch messages.
3. R1 stops sending hellos on the link, R2 loses the neighbor and R1 loses every OSPF route.
4. Routes still work, but cost math differs per router, which leads to paths nobody designed. OSPF logs a warning when the reference bandwidth changes.

</details>
