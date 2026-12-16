# Troubleshooting #38: Department Split Across a Switch Pair

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — VLANs_

**Status: Verified.** Completed on 2026-12-16; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-16. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Dept-A and Dept-B, one on each of a pair of Aruba switches, can't see each other.

Helpdesk Ticket #138: Two devices in the same department, one on each of a pair of Aruba switches, cannot see each other. Both have addresses in 172.18.4.0/24 and both desks are in the DEPT VLAN (40).

_Area: VLANs_

## Required resolution

Reunite the department across the two switches so Dept-A reaches Dept-B, keeping it in VLAN 40.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Dept-A to Dept-B works | Passed | Sandbox check |
| 2 | Dept-A keeps its documented addressing | Passed | Sandbox check |
| 3 | Dept-B keeps its documented addressing | Passed | Sandbox check |
| 4 | The ticket's service requirement is met | Passed | Sandbox check |

## Root cause

The uplink between the switches has both ends as access ports in different VLANs: ARU-SW1 1/1/2 in VLAN 40, ARU-SW2 1/1/2 in VLAN 50.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner changed the configuration of 1 device.

**ARU-SW2**

```diff
+ vlan 2
+ vlan 3
+ vlan 4
+ vlan 5
+ vlan 6
+ vlan 7
+ vlan 8
+ vlan 9
+ vlan 10
+ vlan 11
+ vlan 12
+ vlan 13
+ vlan 14
+ vlan 15
+ vlan 16
+ vlan 17
+ vlan 18
+ vlan 19
+ vlan 20
+ vlan 21
+ vlan 22
+ vlan 23
+ vlan 24
+ vlan 25
+ vlan 26
+ vlan 27
+ vlan 28
+ vlan 29
+ vlan 30
+ vlan 31
```
_12 more lines; the full running-config is in [configs/ARU-SW2.txt](configs/ARU-SW2.txt)._

## Result

Every check passed on this snapshot:

> The link between the switches carries VLAN 40 at both ends, and the department is whole again.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Dept-A | FastEthernet0 | 172.18.4.11/24 | 255.255.255.0 | VLAN 40 |  |
| Dept-B | FastEthernet0 | 172.18.4.12/24 | 255.255.255.0 | VLAN 40 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [ARU-SW1](configs/ARU-SW1.txt)
- [ARU-SW2](configs/ARU-SW2.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
