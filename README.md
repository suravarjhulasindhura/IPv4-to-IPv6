# IPv4 to IPv6 Migration & Performance Analysis (GNS3 + Wireshark)

The world has run out of IPv4 addresses (about 4.3 billion), but IPv6 can't talk to IPv4 directly. This project simulates how an organization can **carry IPv6 traffic across an existing IPv4 network** with manual tunneling, then measures whether the migration hurts performance.

## Network design

```
IPv6 LAN ── R1 ── R2 ══════ IPv4 core (R3 ── R4) ══════ R5 ── R6 ── IPv6 LAN
                 dual-stack      6-in-4 manual tunnel       dual-stack
```

- **R2 and R5 are dual-stack edge routers.** They wrap each IPv6 packet in an IPv4 header (encapsulation) so it can cross the IPv4 core, then unwrap it on the far side.
- **OSPF** (link-state dynamic routing) handles routing, so the network adapts automatically when links change.
- **GNS3** emulates the routers and topology. **Wireshark** captures live packets to verify the encapsulated IPv6-in-IPv4 headers.

## What was measured

| Metric | How it was computed |
|---|---|
| Success rate | Share of ping packets delivered end to end |
| Round-trip time | Minimum, average, and maximum RTT from ping tests |
| Latency | Average RTT ÷ 2 (ms) |
| Throughput | Packet size ÷ latency (Mbps) |

## Result

Tunneling delivered IPv6 traffic successfully across the IPv4 core. In this setup, IPv6 showed **lower latency and higher throughput than IPv4**, so migration via tunneling did not cost performance. The latency and throughput comparison charts are in the [full report](ccn%20proj%20(1).pdf).

## Tools and concepts

GNS3 · Wireshark · Cisco IOS router configuration · OSPF · dual-stack · 6-in-4 tunneling · packet header analysis · network performance metrics

---

*Course project, Computer Communication Networks (UE20EC301), Department of Electronics & Communication Engineering, PES University.*
