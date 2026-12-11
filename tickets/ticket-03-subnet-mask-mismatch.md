# Ticket 3 – Neighbour gone after an IP change

| Field | Detail |
|---|---|
| Reported by | Network monitoring |
| Ticket | "After an IP change on MILAN's link to Turin, the MILAN–TURIN neighbour disappeared." |
| Fault type | Subnet mask mismatch |
| Devices | MILAN, TURIN |

## Scope
- **Affected:** the Milan–Turin link
- **Clue:** an IP change on MILAN – check the addressing on both ends

## Investigation

| # | Device | Command | Result |
|---|---|---|---|
| 1 | MILAN | `show ip ospf neighbor` | 2.2.2.2 missing |
| 2 | MILAN | `show running-config` | G0/1: 10.0.12.1 **255.255.255.248** (/29) |
| 3 | TURIN | `show running-config` | G0/0: 10.0.12.2 **255.255.255.252** (/30) |

```
MILAN# show running-config
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.248
```

## Root cause
On Ethernet (broadcast) links, OSPF hellos carry the interface subnet mask and both ends must agree. MILAN's /29 did not match TURIN's /30, so the hellos were rejected. Both addresses are valid and the link pings – which makes this fault easy to miss.

## Fix
```
MILAN(config)# interface g0/1
MILAN(config-if)# ip address 10.0.12.1 255.255.255.252
```

## Verification
- `%OSPF-5-ADJCHG ... Nbr 2.2.2.2 ... LOADING to FULL`
- All standard tests pass

## Prevention
Use the addressing plan as the single source of truth; check both ends of a link after any IP change.

## Key takeaway
"Ping works but OSPF won't come up" → compare the **masks**, not just the addresses.

Evidence: <!-- add screenshots/ticket-03-*.png -->
