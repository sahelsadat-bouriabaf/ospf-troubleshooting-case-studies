# Ticket 1 – MILAN–TURIN neighbour missing

| Field | Detail |
|---|---|
| Reported by | Network monitoring |
| Ticket | "Since a change on TURIN last night, the MILAN–TURIN OSPF neighbour is missing. Milan–Turin traffic is taking the slow backup route." |
| Fault type | Area mismatch |
| Devices | MILAN, TURIN |

## Scope
- **Affected:** the Milan–Turin link (10.0.12.0/30)
- **Still working:** connectivity between offices – OSPF rerouted over the backup link, which is why users only notice slowness
- **Clue:** a change on TURIN

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | MILAN | `show ip ospf neighbor` | Only 3.3.3.3 listed – **2.2.2.2 missing** |
| 2 | MILAN | `show ip ospf interface brief` | Gi0/1 in **area 0** |
| 3 | TURIN | `show ip ospf interface brief` | Gi0/0 (link to Milan) in **area 1** |

```
TURIN# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi0/0        1     1               10.0.12.2/30       1     DR    0/0
Gi0/1        1     0               10.0.23.1/30       1     BDR   1/1
Gi0/2        1     0               192.168.2.1/24     1     DR    0/0
```

## Root cause
TURIN's `network` statement for 10.0.12.0/30 placed the link in area 1, while MILAN uses area 0. OSPF hellos carry the area ID, and routers reject hellos from a different area, so no adjacency forms.

## Fix
```
TURIN(config)# router ospf 1
TURIN(config-router)# no network 10.0.12.0 0.0.0.3 area 1
TURIN(config-router)# network 10.0.12.0 0.0.0.3 area 0
```

## Verification
- Console: `%OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0 from LOADING to FULL`
- All three adjacencies FULL; pings succeed; traceroutes go through Turin in both directions

## Prevention
Keep the area plan in the design documentation and review `network` statements in every change request.

## Key takeaway
A missing neighbour after a change → compare the **area** on both ends first.

Evidence: <!-- add screenshots/ticket-01-*.png -->
