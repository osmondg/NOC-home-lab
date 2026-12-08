# Runbook: ISP Link Down

**Applies to:** EDGE-R1 uplinks — G0/0 (ISP-A, primary) and G0/1 (ISP-B, backup)
**Last updated:** 2026-12-07
**Owner:** Osmond Graham

## 1. What the alert means

One of the edge router's internet links has gone down. The network has two links so that losing one doesn't take users offline. When one link fails, the network is still running but has **no redundancy left**: the next failure is a full outage.

**Syslog messages that trigger this runbook** (seen on NOC > Services > SYSLOG, host 10.0.0.1):

- `%LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to down`
- `%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down`
- The same messages for GigabitEthernet0/1

## 2. Severity

| Situation | Severity | Why |
| --- | --- | --- |
| One link down, users still have internet | **P2 (high)** | Working, but one failure away from an outage |
| One link down, users have lost internet | **P1 (critical)** | Failover didn't work; users are affected |
| Both links down | **P1 (critical)** | Full internet outage |

Open a ticket (GitHub Issue) with the severity, the first alert time, and the time you started working it.

## 3. First checks (in this order)

**On EDGE-R1:**

1. Which link, and how is it down?
   ```
   show ip interface brief
   ```
   | Status / Protocol | Meaning | Go to |
   | --- | --- | --- |
   | `administratively down` / `down` | Someone shut the port on our router | Cause A |
   | `down` / `down` | No signal: cable or the ISP's equipment | Cause B |
   | `up` / `down` | Signal present, but the link isn't working | Cause C |

2. Did failover happen?
   ```
   show ip route
   ```
   - ISP-A down: the default route should show `S* 0.0.0.0/0 [10/0] via 198.51.100.1` (backup).
   - No default route at all: both links are down. **P1.**

3. Was there a recent config change?
   Check the NOC syslog for `%SYS-5-CONFIG_I` from 10.0.0.1 just before the link went down. A change right before an outage is the first suspect.

**From PC1 (Desktop > Command Prompt):**

4. Are users affected?
   ```
   ping 192.0.2.53
   ```
   - Replies: users still have internet → **P2**.
   - Fails: users are offline → **P1**. Go straight to step 5.

**Back on EDGE-R1:**

5. Is address translation working on the backup link?
   ```
   show ip nat translations
   ```
   Translations should show the backup address (198.51.100.2) while ISP-A is down. If they still show only 203.0.113.2, or nothing, NAT isn't covering the backup link. See Cause D.

## 4. Causes and fixes

**Cause A: Port administratively shut down on EDGE-R1**
Someone ran `shutdown` on the interface, usually by mistake or during a change.
```
configure terminal
interface g0/0
no shutdown
end
write memory
```
Find out who made the change and whether it had a ticket.

**Cause B: No signal (down/down)**
- Check the cable on the topology. A red link at the ISP end means the ISP's side is down.
- In this lab, check the ISP router (`show ip interface brief` on ISP-A or ISP-B). In a real network you can't log in to the ISP's equipment, so you **escalate** (section 5).
- If the cable is missing or wrong, reconnect it to the correct ports (see the README cabling table).

**Cause C: Up/down**
The cable is connected but the two ends don't agree. Check:
- IP addresses are in the same /30 on both ends (`show running-config interface g0/0`)
- `ping 203.0.113.1` (ISP-A) or `ping 198.51.100.1` (ISP-B) from EDGE-R1

**Cause D: Failover happened, but users are still offline**
The backup route works but NAT only translates on the primary link. Users' traffic reaches ISP-B with private addresses, and ISP-B can't reply.
- Check `show running-config | include nat` for a rule covering G0/1.
- Short term: restore the primary link.
- Long term: add NAT for the backup link and record it as a follow-up action.

## 5. Escalation

Escalate when the problem is outside your control, or not fixed within your response target.

| When | Escalate to | Include |
| --- | --- | --- |
| Down/down and our side is correct | The ISP's support line (in this lab: check the ISP router yourself) | Circuit ID, time down, what you've already checked |
| Both links down for more than 15 minutes | Senior network engineer / on-call lead | Ticket link, timeline, impact |
| You find an unauthorized change | Security / change management | The `%SYS-5-CONFIG_I` log line and time |

## 6. Confirm it's fixed

All of these must be true before closing the ticket:

- [ ] `show ip interface brief`: both G0/0 and G0/1 are `up` / `up`
- [ ] `show ip route`: default route back to `[1/0] via 203.0.113.1` (primary)
- [ ] PC1 can `ping 192.0.2.53`
- [ ] NOC syslog shows the link `changed state to up` with a timestamp

## 7. Close the ticket

Record in the GitHub Issue:

- Time detected, time acknowledged, time resolved
- Root cause (which cause, A to D)
- Exact commands used to fix it
- Whether users were affected, and for how long
- Any follow-up action (e.g. "add NAT on the backup link")

Add a row to `scorecard.md` with the detection and resolution times.
