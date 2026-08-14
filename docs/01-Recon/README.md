# Recon

## Overview

Reconnaissance is the first phase of the engagement. Before scanning ports or services, the target's basic network reachability was confirmed.

## Objectives

- Confirm the target host is alive and reachable over the network.
- Record baseline latency to the target.
- Establish a starting point before deeper enumeration.

## Important Terminology

| Term | Definition |
|---|---|
| ICMP | Internet Control Message Protocol — used by `ping` to test host reachability |
| TTL | Time To Live — number of hops a packet can pass through before being discarded; can hint at target OS |
| RTT | Round Trip Time — time for a packet to reach the host and return |

## Concepts Explained

`ping` sends ICMP Echo Request packets to a target and listens for ICMP Echo Reply packets. A successful reply confirms the host is up and reachable at the network layer, and provides round-trip latency statistics.

## Commands and Syntax

```bash
ping 10.114.172.197
```

## Command Breakdown

| Component | Description |
|---|---|
| `ping` | Utility that sends ICMP Echo Request packets |
| `10.114.172.197` | Target IP address |

## Examples

**Purpose:** Confirm the target is online before proceeding with scanning.

**Syntax:** `ping <target-ip>`

**Arguments:** None used beyond the target IP.

**Explanation:** Sends continuous ICMP Echo Requests to the target until manually stopped (`Ctrl+C`).

**Why it was used:** To validate connectivity and get a baseline round-trip time reading before running heavier scans.

**Observed result:**

```text
PING 10.114.172.197 (10.114.172.197) 56(84) bytes of data.
64 bytes from 10.114.172.197: icmp_seq=1 ttl=62 time=113 ms
64 bytes from 10.114.172.197: icmp_seq=2 ttl=62 time=137 ms
64 bytes from 10.114.172.197: icmp_seq=3 ttl=62 time=158 ms
64 bytes from 10.114.172.197: icmp_seq=4 ttl=62 time=181 ms
^C
--- 10.114.172.197 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 113.203/147.188/181.174/25.185 ms
```

## Screenshots

![Ping Connectivity Check](../../images/ping-connectivity-check.png)

## Observations

- All 4 packets were received with **0% packet loss**, confirming the host is reachable.
- `ttl=62` was observed. A TTL close to but below 64 typically indicates a Linux/Unix-based host (default TTL of 64 minus hops traveled), which was later confirmed during enumeration.
- Latency ranged between ~113 ms and ~181 ms, consistent with the target being reached across multiple network hops rather than being on the local segment.

## Common Mistakes

- Assuming a host is down if `ping` fails — ICMP may be filtered by a firewall even when the host is reachable on TCP/UDP ports.
- Not recording baseline TTL/latency values, which can later help validate OS fingerprinting from other tools.

## Notes

- The observed TTL (62) lines up with the OS fingerprinting result from the later `nmap` scan, which reported a Linux kernel.

## Additional Context

> [!NOTE]
> This section contains supplementary information not directly derived from the lab session.

Common default initial TTL values by OS family (before hop decrement):

| OS Family | Common Default TTL |
|---|---|
| Linux/Unix | 64 |
| Windows | 128 |
| Some network devices (Cisco, etc.) | 255 |

An observed TTL of 62 suggests an original TTL of 64 with 2 hops traveled, which is consistent with a Linux-based target.

## References

- `man ping`

## Key Takeaways

- Always validate basic reachability before running deeper scans.
- TTL values from `ping` output can provide an early, low-confidence hint about target OS.
- Document raw output — don't summarize away details that later phases may need to cross-reference.
