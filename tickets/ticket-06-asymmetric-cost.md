# Ticket 6 – Replies from Rome use the backup link

| Field | Detail |
|---|---|
| Reported by | Network monitoring |
| Ticket | "Everything works, but replies from Rome to Milan use the expensive backup link." |
| Fault type | OSPF cost set on one end only (asymmetric routing) |
| Devices | MILAN, ROME |

## Scope
- **Users:** no outage
- **Impact:** traffic violates the design rule; the backup link (possibly metered or slower) carries production traffic
- **Clue:** only one direction is affected

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | PC-A | `tracert 192.168.3.10` | Milan → Rome goes via 10.0.12.2 (Turin) – correct |
| 2 | PC-C | `tracert 192.168.1.10` | Rome → Milan hop 2 is **10.0.13.1** – the backup link |
| 3 | MILAN | `show ip ospf interface brief` | Gi0/2 cost **10** |
| 4 | ROME | `show ip ospf interface brief` | Gi0/2 cost **1** |

```
ROME# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0        1     0               10.0.23.2/30       1     DR    1/1
Gi0/1        1     0               192.168.3.1/24     1     DR    0/0
Gi0/2        1     0               10.0.13.2/30       1     DR    1/1
```

## Root cause
OSPF cost applies to the **outgoing** interface. MILAN's side of the backup link was 10, so Milan avoided it; ROME's side was 1, so for Rome the direct path (1 + 1 = 2) beat the path via Turin (3).

## Fix
```
ROME(config)# interface g0/2
ROME(config-if)# ip ospf cost 10
```

## Verification
- `tracert 192.168.1.10` from PC-C → hop 2 is 10.0.23.1 (Turin)
- All standard tests pass, including both traceroute checks

## Prevention
Treat link costs as a pair: change both ends in the same change, and verify the path with traceroute in **both** directions.

## Key takeaway
Always trace **both directions**. A path can be correct one way and wrong the other.

Evidence: <!-- add screenshots/ticket-06-*.png -->
