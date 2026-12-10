# Lab 05: BGP dual-ISP failover

## Objective

Connect one edge router to two internet providers with eBGP. Use ISP A for everything while it is up, fail over to ISP B automatically, steer inbound traffic toward ISP A, and make sure you only ever advertise your own prefix.

## Topology

```mermaid
flowchart LR
  ISPA[ISP-A<br/>AS 64500] --- |198.51.100.0/30| EDGE[EDGE<br/>AS 64510<br/>owns 203.0.113.0/24]
  ISPB[ISP-B<br/>AS 64501] --- |192.0.2.0/30| EDGE
  EDGE --- LAN[Inside 203.0.113.0/24]
```

| Device | Interface | Address |
|---|---|---|
| EDGE | Gi0/1 to ISP-A | 198.51.100.2/30 |
| EDGE | Gi0/2 to ISP-B | 192.0.2.2/30 |
| EDGE | Gi0/0 inside | 203.0.113.1/24 |
| ISP-A | Gi0/1 | 198.51.100.1/30 |
| ISP-B | Gi0/1 | 192.0.2.1/30 |

All addresses and AS numbers come from documentation ranges (RFC 5737, RFC 5398).

## Build

Paste [EDGE.cfg](configs/EDGE.cfg), [ISP-A.cfg](configs/ISP-A.cfg) and [ISP-B.cfg](configs/ISP-B.cfg).

Design choices:
- Outbound traffic (leaving us): routes from ISP A get local preference 200, ISP B keeps the default 100. Higher local preference wins, so ISP A carries all outbound traffic while its session is up.
- Inbound traffic (coming to us): we prepend our AS three extra times toward ISP B. The internet sees a longer path through ISP B and prefers ISP A. Prepending is a hint, not a guarantee; providers can override it.
- Filtering: `OWN-PREFIX` out means we can never leak a route we learned from one provider to the other and become a transit network by accident. `DEFAULT-ONLY` in means we only accept a default route, which is all a small edge needs.
- The static route to Null0 puts 203.0.113.0/24 in the routing table so the `network` statement can advertise it, and drops traffic for unused parts of the block.
- `maximum-prefix` protects the router if a provider suddenly sends a full table.

## Verify

| Command | Device | Expected |
|---|---|---|
| `show ip bgp summary` | EDGE | Two neighbors Established, one prefix received from each |
| `show ip bgp` | EDGE | Two default routes; best (`>`) via 198.51.100.1 with LocPrf 200 |
| `show ip route 0.0.0.0` | EDGE | Default via 198.51.100.1 |
| `show ip bgp neighbors 192.0.2.1 advertised-routes` | EDGE | Only 203.0.113.0/24 |
| `show ip bgp 203.0.113.0` | ISP-B | AS path `64510 64510 64510 64510` |

## Break and fix

1. Shut EDGE Gi0/1. Time how long until the default route moves to ISP B.
2. Add BFD to cut that time.
3. Remove the outbound prefix list toward ISP-B and have ISP-A advertise 198.18.0.0/15 to you. What would you now be advertising to ISP B?
4. Remove the Null0 route.

<details>
<summary>Answers</summary>

1. With the link down, the session drops right away and the default moves to ISP B in seconds. If the link stayed up but the provider broke upstream, BGP would wait for the hold timer, 180 seconds by default. That is why the config lowers timers to 10/30.
2. `bfd interval 300 min_rx 300 multiplier 3` on the interface and `neighbor 198.51.100.1 fall-over bfd` on EDGE, with matching BFD on the provider side. Failure detection drops below a second.
3. Nothing extra, because the inbound `DEFAULT-ONLY` list still drops 198.18.0.0/15. Remove that too and you would re-advertise ISP A's route to ISP B and offer transit between two providers. This is how route leaks happen.
4. The `network` statement no longer matches a route in the table, so the prefix disappears from both providers and inbound traffic stops.

</details>
