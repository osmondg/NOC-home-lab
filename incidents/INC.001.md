[INC-001.md](https://github.com/user-attachments/files/36730690/INC-001.md)
# INC-001: Primary ISP link down (ISP-A); backup link found unusable for users

**Severity:** P2 (high), raised to **P1 (critical)** once retesting showed users lost internet during the outage
**Status:** Resolved. Workaround documented; permanent fix limited by Packet Tracer
**Type:** Solo blind drill (fault card 1, applied by me, then worked after a 40-minute gap), followed by a failover retest
**Date:** 2026-12-09
**Runbook used:** [ISP link down](../runbooks/isp-link-down.md)

## Summary

The link between ISP-A and EDGE-R1 went down because ISP-A's G0/0 was administratively shut down. I restored it within 3 minutes of starting work.

I then repeated the outage to confirm that users would have stayed online through the backup link (ISP-B). **They would not.** Routing failed over to ISP-B correctly, but NAT (Network Address Translation) was only configured for the ISP-A link, so user traffic left through ISP-B with private addresses and got no replies. During any ISP-A outage, all users would have lost internet access even though a working backup link was available.

I diagnosed the gap, tested two fixes, and documented a manual NAT failover procedure that restores user access through ISP-B.

## Timeline (CST, real clock)

| Time | Event |
| --- | --- |
| 9:04 PM | Fault card read |
| 9:05 PM | Fault applied: `shutdown` on ISP-A G0/0 |
| 9:05–9:45 PM | No one on shift (deliberate gap to simulate an unattended alert) |
| 9:45 PM | Started troubleshooting |
| 9:48 PM | Link restored, both ends green |
| ~10:00 PM | Retest: ISP-A shut down again. PC1 `ping 192.0.2.53`: 0 of 4 replies. **Users offline during failover** |
| ~10:08 PM | Diagnosis complete: routing on ISP-B, NAT on ISP-A only |
| ~10:15 PM | Fix test A failed; fix test B (manual NAT failover) restored user internet through ISP-B |

## Investigation

**Original fault:**

1. Saw the ISP-A to EDGE-R1 link red on the topology.
2. Ran `show interfaces g0/0` on both EDGE-R1 and ISP-A to compare both ends.
3. ISP-A G0/0 showed **administratively down**: shut off by configuration, not a cable or hardware fault (runbook Cause A).

**Failover retest:**

| Check | Result | What it proved |
| --- | --- | --- |
| PC1 `ping 192.0.2.53` | 0/4 replies | Users have no internet during failover |
| EDGE-R1 `show ip route` | Default route via 198.51.100.1 (ISP-B) | Routing failover works |
| EDGE-R1 `ping 192.0.2.53` | Success | The ISP-B path works when no NAT is needed (EDGE-R1 sends from its own public address) |
| EDGE-R1 `show running-config \| include nat` | Only `ip nat inside source list NAT-INSIDE interface GigabitEthernet0/0 overload` | NAT only translates to ISP-A's address |

Because the edge router itself could reach the internet through ISP-B but PC1 couldn't, the problem was isolated to NAT rather than routing or the link.

## Root cause

**Original fault:** ISP-A's G0/0 interface was manually shut down.

**Underlying design flaw:** NAT was configured for the primary link only. During the build, Packet Tracer rejected the route-map NAT configuration that translates on whichever link traffic leaves by, so a single-link NAT rule was used as a fallback. The gap wasn't caught because failover had only been tested with `show ip route` and a ping from EDGE-R1, never end to end from a user's PC.

## Fixes tested

| Test | Change | Result |
| --- | --- | --- |
| A | Added a second NAT rule for ISP-B (`ip nat inside source list NAT-INSIDE-B interface g0/1 overload`) alongside the ISP-A rule | **Failed.** PC1 still got no replies. The router uses the first matching NAT rule regardless of exit link, so traffic kept getting ISP-A's address. Rule removed |
| B | Manual NAT failover: removed the ISP-A NAT rule and added one for ISP-B | **Worked.** PC1 reached 192.0.2.53 through ISP-B |

**Manual NAT failover (during an ISP-A outage), on EDGE-R1:**
```
clear ip nat translation *
configure terminal
no ip nat inside source list NAT-INSIDE interface g0/0 overload
ip nat inside source list NAT-INSIDE interface g0/1 overload
end
```

**Return to primary (after ISP-A is restored):**
```
clear ip nat translation *
configure terminal
no ip nat inside source list NAT-INSIDE interface g0/1 overload
ip nat inside source list NAT-INSIDE interface g0/0 overload
end
```

## Verification

- [x] ISP-A link restored; `show interfaces g0/0` confirmed on both ends
- [x] During failover, with the manual NAT procedure, PC1 reached 192.0.2.53 through ISP-B
- [x] After ISP-A returned: NAT swapped back to G0/0 and PC1 confirmed reaching 192.0.2.53 through ISP-A
- [x] Test A's leftover rule removed (`show running-config | include nat` shows only one NAT rule)
- [x] Configuration saved on EDGE-R1 (`write memory`)

## Lessons learned

- **Test failover from the user's point of view.** `show ip route` showed a successful failover, but users were offline. Only an end-to-end ping from a user PC revealed it.
- **Follow the runbook order.** In the original drill I fixed the link before checking user impact. Checking first would have exposed the NAT gap 15 minutes earlier and raised the severity to P1 immediately.
- **A workaround in the build can become a hidden risk.** Falling back to single-link NAT was reasonable when Packet Tracer rejected the route-map, but it should have been recorded as a known limitation at the time.
- **Detection gap:** 40 minutes passed with no one watching. Alerts need to reach a person on shift (planned: Discord paging in Phase 5).

## Follow-up actions

- [x] Add the manual NAT failover procedure to the ISP link down runbook (Cause D)
- [ ] In production or the cloud lab, use route-map NAT so translation follows the exit link automatically:
  ```
  route-map NAT-ISPA permit 10
   match ip address NAT-INSIDE
   match interface g0/0
  route-map NAT-ISPB permit 10
   match ip address NAT-INSIDE
   match interface g0/1
  ip nat inside source route-map NAT-ISPA interface g0/0 overload
  ip nat inside source route-map NAT-ISPB interface g0/1 overload
  ```
- [ ] Add alert paging (Discord) in Phase 5 so unattended alerts reach a person
