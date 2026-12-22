# NOC Lab Scorecard

Every drill and real ticket, with how fast it was caught and fixed. **Blind** drills are faults injected by someone else without telling me what they did.

- **Time to detect:** from the fault happening to me noticing it (alert or report)
- **Time to resolve:** from the fault happening to service being fully restored

| # | Date | Fault | Blind? | Caught by | Time to detect | Time to resolve | Root cause | Runbook used |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-03 | ISP-A outage | No | `show ip route` | Immediate | Immediate (automatic failover) | Simulated provider outage | ISP link down |
| 2 | 2026-12-08 | OSPF neighbor down | No | NOC syslog (`%OSPF-5-ADJCHG`) | ~31 sec | ~8 min 52 sec | Hello timer mismatch on CORE-SW1 | OSPF neighbor down |
| 3 | 2026-12-09 | Port err-disabled | No | NOC syslog (`%PM-4-ERR_DISABLE`) | <1 sec | ~3 min 42 sec | Unauthorized MAC on ACC-SW1 Fa0/2 | Port err-disabled |

## Blind drills

| # | Date | Report received | Blind? | Caught by | Time to detect | Time to resolve | Root cause | Hint used? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-09 | "Something changed with one of our internet connections" | Solo (40-min gap) | Topology link red, `show interfaces g0/0` on both ends | 40 min (no one on shift) | 43 min total, 3 min hands-on | ISP-A G0/0 administratively shut down. Retest found users lose internet during failover (NAT on ISP-A only); manual NAT failover procedure created ([INC-001](incidents/INC-001.md)) | No |
| 2 | 2026-12-22 | "The internet is down" | **Yes, fully blind** (applied by my sister) | User report, NOC syslog (`%OSPF-5-ADJCHG`), config review | 2 min | 6 min total, 4 min hands-on | `passive-interface g0/1` under OSPF on CORE-SW1 ([INC-002](incidents/INC-002.md)) | No |
| 3 | 2026-12-22 | "PC1 can't get on the network, PC2 is fine" | Yes, fully blind | User report; NOC showed only a config change | ~3 min | ~40 min total, ~37 min hands-on | ACC-SW1 Fa0/1 moved to the wrong VLAN ([INC-003](incidents/INC-003.md)) | **Yes**: help reading `show vlan brief` |
| 4 | 2026-12-22 | "Users can reach the web server, but nobody can get to the internet" | Yes, fully blind | User report, NOC config-change alert, `show running-config \| include nat` | ~7 min (started after closing INC-003) | ~15 min total, ~8 min hands-on | `ip nat inside` removed from EDGE-R1 G0/2 ([INC-004](incidents/INC-004.md)) | No |
