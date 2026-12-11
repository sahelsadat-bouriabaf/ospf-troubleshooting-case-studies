# OSPF troubleshooting method

## Step 1 – Classify the symptom

| Symptom | Look at first |
|---|---|
| A neighbour is missing from `show ip ospf neighbor` | The neighbour checklist below |
| All neighbours FULL, but a network is unreachable | `show ip route ospf` – is the route there? Then `show ip protocols` on the router that owns the network |
| Everything works but traffic takes the wrong path | `tracert` both directions, then `show ip ospf interface brief` for costs |
| Neighbour stuck in EXSTART / EXCHANGE | MTU on both ends |
| Neighbour stuck in INIT | Hellos only received in one direction – ACLs, timers, or one side passive |

## Step 2 – Neighbour checklist

Two routers become OSPF neighbours only if **all** of these hold. Check them on **both ends** of the link.

| # | Requirement | Command |
|---|---|---|
| 1 | Link is up/up | `show ip interface brief` |
| 2 | Interface is in OSPF (matched by a `network` statement) | `show ip ospf interface brief` |
| 3 | Same area | `show ip ospf interface brief` |
| 4 | Same subnet and mask | `show running-config` |
| 5 | Same hello and dead timers | `show ip ospf interface <if>` |
| 6 | Interface not passive | `show ip protocols` or `show ip ospf interface <if>` |
| 7 | Different router IDs | `show ip protocols` |
| 8 | Same MTU | `show interfaces <if>` |
| 9 | Same authentication settings | `show ip ospf interface <if>` |

## Step 3 – Fix one thing

Change only the setting that differs, on the side that is wrong according to the design. Watch the console for:

```
%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/1 from LOADING to FULL, Loading Done
```

Router ID changes need `clear ip ospf process` to take effect.

## Step 4 – Verify

Run the standard test set from the README: adjacencies, end-to-end pings, and traceroute in **both** directions. A fix is not finished until the traffic path matches the design.

## Incident report template

| Field | Content |
|---|---|
| Ticket | The reporter's words |
| Scope | Which link, routers and users are affected; what still works |
| Investigation | Commands run and what each showed |
| Root cause | The exact mismatch and why it caused the symptom |
| Fix | Commands applied |
| Verification | Tests that prove it works |
| Prevention | How to stop it happening again |
