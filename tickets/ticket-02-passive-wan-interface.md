# Ticket 2 – No neighbour between TURIN and ROME

| Field | Detail |
|---|---|
| Reported by | Network monitoring |
| Ticket | "There is no OSPF neighbour between TURIN and ROME. Both routers are up and the cable is fine." |
| Fault type | Passive interface on a WAN link |
| Devices | TURIN, ROME |

## Scope
- **Affected:** the Turin–Rome link (10.0.23.0/30)
- **Still working:** all offices reachable via the remaining links
- **Clue:** the physical link is fine, so the problem is in the OSPF configuration

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | TURIN | `show ip ospf neighbor` | Only 1.1.1.1 – **3.3.3.3 missing** |
| 2 | TURIN | `show ip interface brief` | Gi0/1 up/up – link is fine |
| 3 | ROME | `show ip protocols` | **GigabitEthernet0/0** listed as passive |

```
ROME# show ip protocols
...
  Passive Interface(s):
    GigabitEthernet0/0
    GigabitEthernet0/1
```

## Root cause
ROME's link to Turin (G0/0) was configured as a passive interface. A passive interface still advertises its network but **sends no hellos**, so TURIN never discovered ROME on that link.

## Fix
```
ROME(config)# router ospf 1
ROME(config-router)# no passive-interface g0/0
```

## Verification
- Console: `%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0 from LOADING to FULL`
- All standard tests pass

## Prevention
Only LAN interfaces facing end devices should be passive. Consider `passive-interface default` with explicit `no passive-interface` on WAN links, so the intent is obvious.

## Key takeaway
Link up, no neighbour, no errors → check `show ip protocols` for **passive** interfaces.

Evidence: <!-- add screenshots/ticket-02-*.png -->
