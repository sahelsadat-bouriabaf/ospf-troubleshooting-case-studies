# Ticket 5 – Neighbours FULL, Rome LAN unreachable

| Field | Detail |
|---|---|
| Reported by | Users in Milan and Turin |
| Ticket | "All OSPF neighbours are FULL, but nobody can reach the Rome LAN." |
| Fault type | Network not advertised |
| Devices | ROME |

## Scope
- **Affected:** every office trying to reach 192.168.3.0/24
- **Still working:** all adjacencies, and the Milan and Turin LANs
- **Clue:** OSPF itself is healthy – so the problem is *what* is advertised

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | MILAN | `show ip ospf neighbor` | Both neighbours FULL |
| 2 | MILAN | `show ip route ospf` | **No route to 192.168.3.0/24** |
| 3 | PC-A | `ping 192.168.3.10` | `Reply from 192.168.1.1: Destination host unreachable` – MILAN has no route |
| 4 | ROME | `show ip protocols` | 192.168.3.0 missing from *Routing for Networks* |

```
ROME# show ip protocols
...
  Routing for Networks:
    10.0.23.0 0.0.0.3 area 0
    10.0.13.0 0.0.0.3 area 0
```

## Root cause
ROME had no `network` statement covering its LAN interface, so it never advertised 192.168.3.0/24. The other routers had no way to learn the route, even though all adjacencies were FULL.

## Fix
```
ROME(config)# router ospf 1
ROME(config-router)# network 192.168.3.0 0.0.0.255 area 0
```

## Verification
- `show ip route ospf` on MILAN → `O 192.168.3.0/24 [110/3] via 10.0.12.2`
- PC-A → PC-C replies; all standard tests pass

## Prevention
After any OSPF change, check that every site LAN appears in the routing table of a remote router.

## Key takeaway
**FULL neighbours do not guarantee working routes.** Check what each router actually advertises.

Evidence: <!-- add screenshots/ticket-05-*.png -->
