# Ticket 7 – Neighbour lost after timer "tuning"

| Field | Detail |
|---|---|
| Reported by | Network team |
| Ticket | "The TURIN–ROME neighbour is missing after someone 'tuned' the OSPF timers on TURIN." |
| Fault type | Hello / dead timer mismatch |
| Devices | TURIN, ROME |

## Scope
- **Affected:** the Turin–Rome adjacency
- **Clue:** timers were changed on one router only

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | TURIN | `show ip ospf neighbor` | 3.3.3.3 missing |
| 2 | TURIN | `show ip ospf interface g0/1` | **Hello 5, Dead 20** |
| 3 | ROME | `show ip ospf interface g0/0` | **Hello 10, Dead 40** |

```
TURIN# show ip ospf interface g0/1
GigabitEthernet0/1 is up, line protocol is up
  Internet Address 10.0.23.1/30, Area 0
  Process ID 1, Router ID 2.2.2.2, Network Type BROADCAST, Cost: 1
  Timer intervals configured, Hello 5, Dead 20, Wait 20, Retransmit 5
```

## Root cause
`ip ospf hello-interval 5` on TURIN G0/1 also changed the dead interval to 20. Hello and dead timers must match exactly on both ends, so ROME rejected TURIN's hellos.

## Fix
```
TURIN(config)# interface g0/1
TURIN(config-if)# no ip ospf hello-interval
```

## Verification
- `show ip ospf interface g0/1` → Hello 10, Dead 40
- `%OSPF-5-ADJCHG ... Nbr 3.3.3.3 ... LOADING to FULL`; all standard tests pass

## Prevention
Timer changes must be applied to both ends of a link in one change window – or left at the defaults.

## Key takeaway
Changing the hello interval silently changes the dead interval too (4 × hello).

Evidence: <!-- add screenshots/ticket-07-*.png -->
