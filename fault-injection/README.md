# Fault injection

Start from the working network (`ospf-baseline.pkt`), apply **one** fault, save as `ticket-0X.pkt`, and troubleshoot from the symptom only. For a realistic exercise, ask someone else to apply the fault.

| Ticket | Device | Commands |
|---|---|---|
| 1 | TURIN | `configure terminal` → `router ospf 1` → `no network 10.0.12.0 0.0.0.3 area 0` → `network 10.0.12.0 0.0.0.3 area 1` |
| 2 | ROME | `configure terminal` → `router ospf 1` → `passive-interface g0/0` |
| 3 | MILAN | `configure terminal` → `interface g0/1` → `ip address 10.0.12.1 255.255.255.248` |
| 4 | ROME | `configure terminal` → `router ospf 1` → `router-id 2.2.2.2` → `end` → `clear ip ospf process` → `yes` |
| 5 | ROME | `configure terminal` → `router ospf 1` → `no network 192.168.3.0 0.0.0.255 area 0` |
| 6 | ROME | `configure terminal` → `interface g0/2` → `no ip ospf cost 10` |
| 7 | TURIN | `configure terminal` → `interface g0/1` → `ip ospf hello-interval 5` |
