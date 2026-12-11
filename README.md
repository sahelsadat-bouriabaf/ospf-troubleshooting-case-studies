# OSPF Troubleshooting Case Studies (Cisco)

Seven realistic OSPF faults on a three-site company WAN, each diagnosed with Cisco IOS show commands, fixed with a single targeted change, verified with a standard test set and written up as an incident report.

> Builds on [Northbridge Logistics – OSPF Migration](https://github.com/sahelsadat-bouriabaf/northbridge-wan-ospf). Companion to my Layer 2 troubleshooting project, [Aurora Travel](https://github.com/sahelsadat-bouriabaf/aurora-travel-troubleshooting).
>
> Lab project built while studying for the Cisco CCNA (200-301). All faults were introduced on purpose in Cisco Packet Tracer.

---

## Why this project

Most OSPF problems come down to one thing: **two routers that disagree**. They must match on area, subnet, timers and more before they become neighbours – and even FULL neighbours can still route traffic the wrong way. These case studies show how I find the disagreement quickly by comparing both ends of a link with the right show command.

---

## The network

```mermaid
graph LR
  A[PC-A<br/>192.168.1.10] --- M[MILAN<br/>RID 1.1.1.1]
  M ---|10.0.12.0/30 · cost 1| T[TURIN<br/>RID 2.2.2.2]
  T ---|10.0.23.0/30 · cost 1| R[ROME<br/>RID 3.3.3.3]
  M -.-|10.0.13.0/30 backup · cost 10| R
  T --- B[PC-B<br/>192.168.2.10]
  R --- C[PC-C<br/>192.168.3.10]
```

Single-area OSPF (area 0), manual router IDs, passive LAN interfaces. **Design rule:** traffic between offices goes through Turin; the Milan–Rome link is a backup (cost 10) for failures only.

Working configurations: [`network/`](network/)

---

## Method

1. **Who is missing?** `show ip ospf neighbor` on the routers around the affected link
2. **Compare both ends** of that link with the command that shows the suspected setting
3. **Fix the side that differs** – one change
4. **Verify** with the standard test set and the console log (`%OSPF-5-ADJCHG ... FULL`)

| Suspected setting | Command |
|---|---|
| Area, cost, interface state | `show ip ospf interface brief` |
| Hello / dead timers, passive state | `show ip ospf interface <if>` |
| Router ID, advertised networks, passive interfaces | `show ip protocols` |
| IP address and mask | `show running-config`, `show ip interface brief` |
| Learned routes | `show ip route ospf` |
| Actual traffic path | `tracert` from a PC |

Full checklist: [`methodology.md`](methodology.md)

---

## Case studies

| # | Ticket | Root cause | Key evidence |
|---|---|---|---|
| 1 | [MILAN–TURIN neighbour missing](tickets/ticket-01-area-mismatch.md) | Area mismatch | `show ip ospf interface brief` – Area 1 vs 0 |
| 2 | [No neighbour between TURIN and ROME](tickets/ticket-02-passive-wan-interface.md) | WAN interface made passive | `show ip protocols` – passive list |
| 3 | [Neighbour gone after an IP change](tickets/ticket-03-subnet-mask-mismatch.md) | Subnet mask mismatch | `show running-config` – /29 vs /30 |
| 4 | [Copied config broke an adjacency](tickets/ticket-04-duplicate-router-id.md) | Duplicate router ID | `show ip protocols` – both 2.2.2.2 |
| 5 | [Neighbours FULL, LAN unreachable](tickets/ticket-05-missing-network-statement.md) | LAN not advertised | `show ip route ospf` – route missing |
| 6 | [Replies use the backup link](tickets/ticket-06-asymmetric-cost.md) | Cost set on one end only | `tracert` + cost 1 vs 10 |
| 7 | [Neighbour lost after timer "tuning"](tickets/ticket-07-hello-timer-mismatch.md) | Hello/dead timer mismatch | `show ip ospf interface` – Hello 5 vs 10 |

### Verification tests (after every fix)

| # | Test | Expected |
|---|---|---|
| 1 | `show ip ospf neighbor` on all routers | All three adjacencies FULL |
| 2 | PC-A → PC-B, PC-A → PC-C, PC-B → PC-C | Replies |
| 3 | `tracert` PC-A → PC-C | Via 10.0.12.2 (Turin), not the backup link |
| 4 | `tracert` PC-C → PC-A | Via 10.0.23.1 (Turin), not the backup link |

---

## Repository contents

| Folder | Contents |
|---|---|
| [`network/`](network/) | Baseline configuration of MILAN, TURIN, ROME + cabling |
| [`fault-injection/`](fault-injection/) | Exact commands to recreate each fault |
| [`tickets/`](tickets/) | Seven incident reports |
| [`methodology.md`](methodology.md) | OSPF neighbour checklist and troubleshooting flow |
| [`screenshots/`](screenshots/) | Evidence from Packet Tracer |
| [`packet-tracer/`](packet-tracer/) | The baseline `.pkt` file |

## What I learned

<!-- Write 3–5 sentences in your own words. For example: which fault was hardest to spot, why FULL neighbours did not guarantee working routes in ticket 5, and what ticket 6 taught you about OSPF cost direction. -->

## Tools

Cisco Packet Tracer · Cisco IOS (2911 routers, 2960 switches)
