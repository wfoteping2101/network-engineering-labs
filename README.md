# Network Engineering Labs

Routing and switching labs I use to practice and to teach. Every lab has a topology, an addressing plan, copy-paste configs, the `show` commands that prove it works, and a break-and-fix section, because the job is mostly fixing things other people broke.

| Lab | Topic | Level |
|---|---|---|
| [01](labs/01-vlans-trunking-router-on-a-stick) | VLANs, 802.1Q trunks, voice VLAN, router-on-a-stick, DHCP, guest isolation | CCNA |
| [02](labs/02-stp-protection) | Rapid PVST+, root placement, PortFast, BPDU guard, root guard, loop guard, storm control | CCNA |
| [03](labs/03-ospf-multi-area) | OSPFv2 multi-area, point-to-point links, HMAC-SHA authentication, summarization at the ABR, stub areas | CCNA to ENCOR |
| [04](labs/04-hsrp-gateway-redundancy) | HSRPv2 with authentication, preemption, interface tracking, alignment with the STP root | CCNA to ENCOR |
| [05](labs/05-bgp-dual-isp-failover) | eBGP to two providers, inbound local preference, outbound AS-path prepending, prefix filtering | ENCOR |
| [06](labs/06-qos-for-voice) | Voice VLAN trust, DSCP marking, LLQ and shaping at the WAN edge | CCNA to ENCOR |

Security labs (segmentation, 802.1X, IPsec, Layer 2 attacks, hardening) live in [network-security-labs](https://github.com/wfoteping2101/network-security-labs).

## Platform

The configs target Cisco IOS and IOS XE. They were written for IOSv and IOSvL2 in Cisco Modeling Labs, GNS3 or EVE-NG, and for Catalyst 9000 / ISR 4000 where noted. Interface names change between platforms; check them with `show ip interface brief` before pasting.

Addressing follows two rules:
- Inside networks use RFC 1918 space (10.0.0.0/8).
- Anything that would be public uses the documentation ranges from RFC 5737 (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) and documentation AS numbers from RFC 5398 (64496 to 64511), so nothing here collides with a real network.

## How to run a lab

1. Build the topology in the README.
2. Paste the configs from the `configs` folder, one device at a time.
3. Run every command in the Verify section and compare with the expected result.
4. Do the Break and fix section without looking at the answer.
5. Wipe it and build it again from memory.

Passwords and keys in these files are lab placeholders. Change them, and never reuse them on a real network.

## Related

- [network-engineer-roadmap](https://github.com/wfoteping2101/network-engineer-roadmap)
- [network-incident-playbooks](https://github.com/wfoteping2101/network-incident-playbooks)

## License

MIT
