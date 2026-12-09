# NOC Home Lab

A small enterprise network built in Cisco Packet Tracer and run like a Network Operations Center (NOC): faults are injected on purpose, detected, ticketed, fixed and documented, with detection and resolution times tracked over time.

**Author:** Osmond Graham, B.S. Cybersecurity student, Northeastern State University

<img width="440" height="374" alt="Screenshot 2026-12-04 233508" src="https://github.com/user-attachments/assets/8b4a56b0-0586-47f4-a4b0-810462ac1a9d" />

## What this lab demonstrates

- **Redundant internet access:** dual ISP uplinks with automatic failover using a floating static default route
- **Routing and switching:** OSPF (Open Shortest Path First) between the edge router and a Layer 3 core switch, VLAN segmentation, 802.1Q trunking, inter-VLAN routing with SVIs
- **Network services:** DHCP for user devices, PAT (Port Address Translation) for internet access
- **Telemetry:** centralized syslog with millisecond timestamps and NTP time synchronization to a dedicated NOC server
- **Hardening:** port security with sticky MAC learning, unused switch ports shut down, PortFast on end-device ports, dedicated management VLAN
- **Operations:** incident drills, GitHub Issues as the ticket queue, runbooks, incident reports and a scorecard of detection and resolution times

## Topology

| Device | Model | Role |
| --- | --- | --- |
| ISP-A | Cisco 2911 | Primary internet provider |
| ISP-B | Cisco 2911 | Backup internet provider |
| EDGE-R1 | Cisco 2911 | Edge router: dual uplinks, failover, NAT, OSPF |
| CORE-SW1 | Cisco 3560-24PS | Layer 3 core: VLAN gateways, DHCP, OSPF |
| ACC-SW1 | Cisco 2960-24TT | Access switch for users and servers |
| WEB | Server-PT | Web server (VLAN 20) |
| NOC | Server-PT | Monitoring server: syslog and NTP (VLAN 99) |
| PC1, PC2 | PC-PT | User devices (VLAN 10, DHCP) |

### Addressing

| Network | Subnet | Gateway |
| --- | --- | --- |
| EDGE-R1 to ISP-A | 203.0.113.0/30 | |
| EDGE-R1 to ISP-B | 198.51.100.0/30 | |
| EDGE-R1 to CORE-SW1 | 10.0.0.0/30 | |
| VLAN 10 USERS | 10.10.10.0/24 | 10.10.10.1 |
| VLAN 20 SERVERS | 10.10.20.0/24 | 10.10.20.1 |
| VLAN 99 MGMT | 10.10.99.0/24 | 10.10.99.1 |
| Simulated internet host | 192.0.2.53/32 (loopback on both ISPs) | |

## Project status

- [x] **Phase 1: Network** — topology built, dual-ISP failover tested, end-to-end connectivity verified
- [x] **Phase 2: Telemetry** — central syslog and NTP on the NOC server; all inside devices time-synced and logging to the NOC
- [x] **Phase 3: Runbooks** — ISP link down, OSPF neighbor down and port err-disabled, each tested with a live drill (see [`runbooks/`](runbooks/))
- [ ] **Phase 4: Incident drills** — scripted and blind fault injection with timed detection and resolution
- [ ] **Phase 5: Cloud NOC** — real monitoring stack (LibreNMS, alerting to Discord) on a cloud server

## Incident log

| # | Date | Type | Summary | Root cause | Found with |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-03 | Ticket | ISP-B link down after build | Interface left administratively down (missing `no shutdown`) | `show ip interface brief` |
| 2 | 2026-12-03 | Drill | ISP-A outage | Simulated: ISP-A interface shut down. Default route failed over to ISP-B and returned on recovery | `show ip route` |
| 3 | 2026-12-07 | Ticket | NTP unsynchronized on all three inside devices (reach 0) | NOC server's switch port (ACC-SW1 Fa0/24) was not in VLAN 99, cutting the NOC off from the management network. Fixed with `switchport access vlan 99` | Simulation mode packet trace, `ping`, `show ntp associations`, `show vlan brief` |
| 4 | 2026-12-08 | Drill | OSPF neighbor down between EDGE-R1 and CORE-SW1 | Simulated: hello-timer mismatch on CORE-SW1. Detected in about 31 seconds ("Dead timer expired"); outage about 8 min 52 sec. Found a monitoring blind spot: EDGE-R1's recovery alert never reached the NOC | NOC syslog, `show logging`, `show ip ospf interface` |
| 5 | 2026-12-09 | Drill | Access port err-disabled by port security | Simulated: unauthorized MAC address on ACC-SW1 Fa0/2. Alert reached the NOC in under 1 second, naming the offending MAC; outage about 3 min 42 sec | NOC syslog, `show port-security interface`, `show logging` |

Full write-ups are in [`incidents/`](incidents/). Detection and resolution times are tracked in [`scorecard.md`](scorecard.md).

## Repository layout

```
noc-home-lab/
  README.md
  noc-home-lab.pkt     Packet Tracer file
  topology.png         network diagram screenshot
  configs/             running configs for each device
  runbooks/            step-by-step fix guides, one per alert type
  incidents/           incident reports
  scorecard.md         detection and resolution times per drill
```

## How to use

1. Install Cisco Packet Tracer (free with a Cisco Networking Academy account).
2. Open `noc-home-lab.pkt`.
3. From PC1's Command Prompt, run `ping 192.0.2.53` to confirm internet access through NAT.
4. To test failover, shut down `GigabitEthernet0/0` on ISP-A and run `show ip route` on EDGE-R1.
