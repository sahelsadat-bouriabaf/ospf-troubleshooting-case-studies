# Ticket 4 – Copied config broke an adjacency

| Field | Detail |
|---|---|
| Reported by | Network team |
| Ticket | "A new engineer copied TURIN's OSPF config onto ROME. Since then TURIN and ROME won't become neighbours." |
| Fault type | Duplicate router ID |
| Devices | TURIN, ROME |

## Scope
- **Affected:** the Turin–Rome adjacency; the OSPF database may also become inconsistent
- **Clue:** a copied configuration – anything unique per router may now be duplicated

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | TURIN | `show ip ospf neighbor` | 3.3.3.3 missing |
| 2 | TURIN | `show ip protocols` | Router ID **2.2.2.2** |
| 3 | ROME | `show ip protocols` | Router ID **2.2.2.2** – the same |

On real IOS the console also reports a duplicate router ID detected from the neighbour.

## Root cause
The copied `router-id 2.2.2.2` gave ROME the same OSPF identity as TURIN. Router IDs must be unique: a router ignores a neighbour that claims its own ID, and LSAs from two routers with one ID corrupt the shared map.

## Fix
```
ROME(config)# router ospf 1
ROME(config-router)# router-id 3.3.3.3
% OSPF: Reload or use "clear ip ospf process" command, for this to take effect
ROME(config-router)# end
ROME# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

## Verification
- `show ip protocols` on ROME → Router ID 3.3.3.3
- `%OSPF-5-ADJCHG ... Nbr 2.2.2.2 ... LOADING to FULL`; all standard tests pass

## Prevention
Never copy full configurations between routers without a checklist of per-device values: hostname, router ID, IP addresses, descriptions.

## Key takeaway
A new router ID only takes effect after `clear ip ospf process` (or a reload).

Evidence: <!-- add screenshots/ticket-04-*.png -->
