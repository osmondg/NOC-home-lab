# Runbook: OSPF Neighbor Down

**Applies to:** the OSPF adjacency between EDGE-R1 (router ID 1.1.1.1, G0/2) and CORE-SW1 (router ID 2.2.2.2, G0/1) on 10.0.0.0/30
**Last updated:** 2026-12-08
**Owner:** Osmond Graham

## 1. What the alert means

OSPF (Open Shortest Path First) is how EDGE-R1 and CORE-SW1 share routes. EDGE-R1 gives the core its default route to the internet, and the core gives EDGE-R1 the routes back to every VLAN. When their neighbor relationship (adjacency) drops, both lose those routes: users lose internet access and replies from outside can't get back in.

**Syslog messages that trigger this runbook:**

- From CORE-SW1 (host 10.10.99.1):
  `%OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/1 from FULL to DOWN, Neighbor Down: Dead timer expired`
- From EDGE-R1 (host 10.0.0.1):
  `%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/2 from FULL to DOWN, Neighbor Down: Dead timer expired`

**The reason at the end of the message points to the cause:**

| Reason | Meaning |
| --- | --- |
| `Dead timer expired` | Hello messages stopped arriving or are being rejected. Usually a settings mismatch. |
| `Interface down or detached` | The link itself went down. (Packet Tracer also logs this alongside "Dead timer expired"; treat the first reason as the real one.) |

**Known monitoring blind spot:** when the adjacency drops, EDGE-R1 loses its route to the NOC. Tested on 2026-12-05: EDGE-R1's "down" alert reached the NOC, but its "back up" alert did not, because it was sent before the route to the NOC was relearned. **Always check CORE-SW1's alerts, and confirm recovery directly on both devices.**

## 2. Severity

**P1 (critical).** All VLANs lose internet access. Open a ticket (GitHub Issue) immediately with the first alert time.

## 3. First checks (in this order)

| # | Where | Command | What to look for |
| --- | --- | --- | --- |
| 1 | Both | `show ip ospf neighbor` | Neighbor missing = down. FULL = healthy |
| 2 | Both | `show ip interface brief` | EDGE-R1 G0/2 and CORE-SW1 G0/1 both `up` / `up` |
| 3 | EDGE-R1 | `ping 10.0.0.2` | Can the two devices reach each other at all? |
| 4 | EDGE-R1 and CORE-SW1 | `show ip ospf interface g0/2` (EDGE-R1) and `show ip ospf interface g0/1` (CORE-SW1) | Area, Hello and Dead timers, network type: must match on both sides |
| 5 | Both | `show ip protocols` | "Routing for Networks" includes 10.0.0.0; the link is not listed as passive |
| 6 | NOC syslog, or `show logging` on each device | Look for `%SYS-5-CONFIG_I` just before the drop | A config change right before an outage is the first suspect |
| 7 | PC1 | `ping 192.0.2.53` | Confirms user impact |

If the NOC syslog shows `...` instead of the message text, run `show logging` on the device to read the full message.

## 4. Causes and fixes

| Cause | How you spot it | Fix |
| --- | --- | --- |
| Link down | Step 2 shows the interface down | Follow the ISP Link Down runbook approach: `no shutdown`, check cable |
| Hello/dead timer mismatch | Step 4 shows different Hello or Dead values | Make them match. Default is Hello 10, Dead 40. Remove a custom setting with `no ip ospf hello-interval` |
| Area mismatch | Step 4 shows different areas | Both sides must be area 0 |
| Missing or wrong network statement | Step 5: 10.0.0.0 not listed under "Routing for Networks" | `network 10.0.0.0 0.0.0.3 area 0` under `router ospf 1` |
| Passive interface on the link | Step 5 lists the link under "Passive Interface(s)" | `no passive-interface <interface>` under `router ospf 1` |
| Subnet mismatch | The two ends aren't in the same /30 | Correct the IP address or mask |
| Duplicate router ID | Logs show `%OSPF-4-DUP_RTRID` | Give each router a unique `router-id` |

## 5. Escalation

| When | Escalate to | Include |
| --- | --- | --- |
| Not fixed within 15 minutes | Senior network engineer / on-call lead | Ticket link, timeline, what you've checked |
| The cause was a config change with no ticket | Change management / security | The `%SYS-5-CONFIG_I` log line, time and device |

## 6. Confirm it's fixed

All of these must be true before closing the ticket:

- [ ] `show ip ospf neighbor` shows the neighbor in **FULL** state on **both** devices (don't rely on the NOC alone; see the blind spot above)
- [ ] CORE-SW1 `show ip route` shows `O*E2 0.0.0.0/0 via 10.0.0.1`
- [ ] PC1 can `ping 192.0.2.53`
- [ ] New log messages from EDGE-R1 (10.0.0.1) reach the NOC again

## 7. Close the ticket

Record in the GitHub Issue:

- Time of fault, time detected, time resolved
- Root cause (from the table in section 4)
- Exact commands used to fix it
- User impact and how long it lasted
- Follow-up actions, if any

Add a row to `scorecard.md`.

## Drill record

| Date | Fault injected | Detected | Resolved | Notes |
| --- | --- | --- | --- | --- |
| 2026-12-05 | `ip ospf hello-interval 5` on CORE-SW1 G0/1 (16:23:14) | 16:23:45, about 31 seconds (EDGE-R1 alert) | 16:32:06, adjacency FULL 7 seconds after fix | Outage about 8 min 52 sec. EDGE-R1's recovery alert never reached the NOC |
