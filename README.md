# Horizon University campus network

Two campuses run separate OSPF processes. A RIP v2 data centre joins them. The design challenge is to keep ordinary traffic flowing between campuses while blocking selected clients from one web server.

**13 routers · 11 switches · 19 PCs · 3 servers**  
[Open the Packet Tracer model](topology/horizon-campus.pkt) · [IP plan and router links](docs/addressing.md) · [View the full topology](docs/evidence/topology.png)

## Routing architecture

```mermaid
flowchart LR
    A["Main campus<br/>R1–R4 · OSPF 1"] --- B["R5<br/>Redistribution"]
    B --- C["R11"]
    subgraph DC["Data centre · RIP v2"]
        C --- D["R12 · DHCP LAN"]
        D --- E["R13 · NAT"]
        C --- E
    end
    E --- F["R10<br/>Redistribution"]
    F --- G["Research campus<br/>R6–R9 · OSPF 2"]
    E --- H["Residence J<br/>172.16.21.0/25"]
    G --- I["R9 · WEB-BLOCK<br/>Web 10.90.70.254"]
    A --- J["Mail 10.90.66.254"]
```

R5 and R10 redistribute routes in both directions. R13 translates residence traffic through a pool beginning at `10.90.71.130`. R9 applies the `WEB-BLOCK` access list outbound toward the server LAN.

## Try the policy in Packet Tracer

1. Download the `.pkt` file, open it in Cisco Packet Tracer and wait for routing to converge. Use Realtime mode first.
2. On **PC-A1**, open Desktop → Command Prompt. Confirm its address is `10.90.64.2` using `ipconfig`. Run `ping 10.90.67.2`, then `ping 10.90.70.254`.
3. Repeat the web-server ping from **PC-A2**. The hosts share a LAN, but only PC-A1 matches the single-host deny rule. A separate rule blocks network D from that server.
4. On **R9**, run `show access-lists` and inspect the match counts. Use Simulation mode to follow an ICMP packet to the boundary.

## Recorded checks

The screenshots below come from the original lab report. The topology capture shows the device layout during setup. The terminal captures document the connectivity tests.

| Test | Recorded outcome | Evidence |
| --- | --- | --- |
| PC-A1 → PC-E1 | Four replies across routing domains | [Ping capture](docs/evidence/cross-campus.png) |
| PC-A1 → Web | Four unreachable responses from R9 | [Blocked host](docs/evidence/blocked.png) |
| PC-A2 → Web | Three replies after an initial timeout | [Allowed host](docs/evidence/allowed.png) |
| PC-J1 → Web and PC-E1 | Four replies from each address | [Residence tests](docs/evidence/residence.png) |

![Packet Tracer layout with the two campuses above the data centre](docs/evidence/topology.png)

For a NAT check, generate traffic from PC-J1 and immediately run `show ip nat translations` on R13. The report recorded `172.16.21.2` translated to `10.90.71.130`. To verify route exchange, inspect `show ip route` on R4 and R8 for external OSPF routes.
