# Runbook: Switch Port Err-Disabled (Port Security Violation)

**Applies to:** access ports on ACC-SW1 with port security enabled (tested on Fa0/2, PC2, VLAN 10)
**Last updated:** 2026-12-09
**Owner:** Osmond Graham

## 1. What the alert means

Port security lets a switch port remember which device is allowed to use it, by that device's MAC (hardware) address. When a device with a different MAC address sends traffic on the port, the switch treats it as an unauthorized device and shuts the port off. That shut-off state is called **err-disabled**: the switch disabled the port because of an error, and it stays off until someone resets it.

The user on that port loses their network connection. It can be harmless (someone replaced their PC or plugged in a dock) or a real security event (an unknown laptop plugged into a wall jack).

**Syslog messages that trigger this runbook** (from ACC-SW1, host 10.10.99.2):

- `%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/2, putting Fa0/2 in err-disable state.`
- `%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0060.2F5E.1A8C on port FastEthernet0/2.`

The second message names the MAC address that caused the violation. **Write it down before doing anything else**: it's the evidence.

## 2. Severity

| Situation | Severity | Why |
| --- | --- | --- |
| One user port, device identified as legitimate | **P3 (medium)** | One user affected, no security risk |
| MAC address is unknown or can't be explained | **P2 (high)** | Possible unauthorized device on the network: treat as a security event |
| Several ports err-disabled at once | **P2 (high)** | Possible attack, or a misconfiguration affecting many users |

Open a ticket (GitHub Issue) with the port, the violating MAC address and the alert time.

## 3. First checks (in this order)

**On ACC-SW1:**

| # | Command | What to look for |
| --- | --- | --- |
| 1 | `show port-security interface fa0/2` | Port Status **Secure-shutdown**; Security Violation Count above 0; Last Source Address (the MAC that caused it) |
| 2 | `show port-security` | Whether other ports have violations too |
| 3 | `show logging` | The full `PSECURE_VIOLATION` message with the offending MAC, if the NOC syslog shows `...` |
| 4 | `show running-config interface fa0/2` | The allowed (sticky) MAC address the port expects |
| 5 | `show interfaces fa0/2` | Port state. Packet Tracer shows it as administratively down; real switches show it as err-disabled (`show interfaces status err-disabled`) |

**Compare the two MAC addresses:** the one the port expects (step 4) and the one that caused the violation (step 1 or 3). Then find out which device the new MAC belongs to.

## 4. Causes and fixes

| Cause | How you spot it | Fix |
| --- | --- | --- |
| User replaced or swapped their device | User confirms a new PC, dock or adapter | Clear the old sticky MAC (below), then reset the port |
| Unknown or unauthorized device | No one can explain the MAC address | **Don't re-enable yet.** Escalate to security (section 5) |
| More devices than allowed (e.g. a small switch or phone + PC on one port) | Several MACs seen; `maximum 1` is set | Remove the extra device, or raise the maximum if the change is approved |
| Wrong port security settings | The allowed MAC in the config is wrong | Correct the configuration, then reset the port |

**Reset the port** (only after the cause is dealt with; if the wrong device is still connected, the port shuts down again immediately):
```
configure terminal
interface fa0/2
shutdown
no shutdown
end
```

**If the device was legitimately replaced**, remove the old learned MAC so the port can learn the new one:
```
configure terminal
interface fa0/2
no switchport port-security mac-address sticky <old MAC>
end
```
(On real Cisco switches, `clear port-security sticky interface fa0/2` does the same thing.)

## 5. Escalation

| When | Escalate to | Include |
| --- | --- | --- |
| The MAC address can't be identified | Security team | Port, switch, violating MAC, time of violation, physical location of the port if known |
| Several ports violate at the same time | Security team and senior network engineer | List of ports and MACs, times |
| The same port violates repeatedly | Senior network engineer | Ticket history for that port |

## 6. Confirm it's fixed

- [ ] `show port-security interface fa0/2` shows Port Status **Secure-up**
- [ ] The sticky MAC matches the device that should be on the port
- [ ] The user's PC can ping its gateway (`ping 10.10.10.1` from PC2)
- [ ] NOC syslog shows the port `changed state to up`

## 7. Close the ticket

Record in the GitHub Issue:

- Time of violation, time detected, time resolved
- The violating MAC address and who or what it belonged to
- Whether it was a security event, and whether it was escalated
- Exact commands used
- Follow-up actions, if any

Add a row to `scorecard.md`.

## Drill record

| Date | Fault injected | Detected | Resolved | Notes |
| --- | --- | --- | --- | --- |
| 2026-12-07 (lab clock) | Changed PC2's MAC from 0060.2F5E.1A7D to 0060.2F5E.1A8C, then generated traffic | 22:05:38, alert reached the NOC in under 1 second | 22:09:20, port back up after shutdown / no shutdown | Outage about 3 min 42 sec. All four alert messages reached the NOC. Unlike the OSPF drill, there was no monitoring blind spot, because the switch's path to the NOC wasn't affected |
