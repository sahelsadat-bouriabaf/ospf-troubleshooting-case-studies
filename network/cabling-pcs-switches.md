# Cabling, switches and PCs

Same physical network as Part 2.

## Devices (Cisco Packet Tracer)

| Device | Model | Configuration |
|---|---|---|
| MILAN, TURIN, ROME | 2911 router | See the `.txt` files in this folder |
| SW-MILAN, SW-TURIN, SW-ROME | 2960-24TT switch | Default settings |
| PC-A, PC-B, PC-C | PC-PT | Static IP (below) |

## Cabling

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| MILAN | G0/1 | TURIN | G0/0 | Copper Cross-Over |
| TURIN | G0/1 | ROME | G0/0 | Copper Cross-Over |
| MILAN | G0/2 | ROME | G0/2 | Copper Cross-Over |
| MILAN | G0/0 | SW-MILAN | G0/1 | Copper Straight-Through |
| TURIN | G0/2 | SW-TURIN | G0/1 | Copper Straight-Through |
| ROME | G0/1 | SW-ROME | G0/1 | Copper Straight-Through |
| SW-MILAN | Fa0/1 | PC-A | Fa0 | Copper Straight-Through |
| SW-TURIN | Fa0/1 | PC-B | Fa0 | Copper Straight-Through |
| SW-ROME | Fa0/1 | PC-C | Fa0 | Copper Straight-Through |

## PC settings (Desktop → IP Configuration → Static)

| PC | IP address | Subnet mask | Default gateway |
|---|---|---|---|
| PC-A | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC-B | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC-C | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
