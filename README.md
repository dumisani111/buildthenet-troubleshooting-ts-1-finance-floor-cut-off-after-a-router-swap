# Troubleshooting #1: Finance Floor Cut Off After a Router Swap

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — Interfaces_

**Status: Verified.** Completed; every requirement was machine-checked against the network built in BuildTheNet and passed.

> This snapshot was taken after completion and has changed since: 2 requirements no longer pass as it stands now.

Snapshot taken 2026-12-15. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Finance PCs reach each other but nothing beyond their own floor.

Helpdesk Ticket #101: Router-1 was swapped for a refurbished unit last night. This morning nobody on the second-floor finance LAN can open FileServer or anything else off the floor, although PCs on the floor still see each other's shared printers.

_Area: Interfaces_

## Required resolution

Get PC-1 and PC-2 back to FileServer through Router-1 without changing any addressing, and keep the floor working as it does now.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | PC-1 to FileServer works | Not yet passing | Sandbox check |
| 2 | PC-2 to FileServer works | Not yet passing | Sandbox check |
| 3 | PC-1 to PC-2 still works | Passed | Sandbox check |
| 4 | PC-1 keeps its documented addressing | Passed | Sandbox check |
| 5 | PC-2 keeps its documented addressing | Passed | Sandbox check |
| 6 | FileServer keeps its documented addressing | Passed | Sandbox check |
| 7 | Router-1 keeps its documented addressing | Passed | Sandbox check |

## Root cause

Router-1 GigabitEthernet0/0 (the finance LAN gateway) is administratively down.

## Changes so far

Nothing on the canvas differs from the starting topology.

## Result

Not resolved on this snapshot yet:

> Still failing: PC-1 to FileServer. Dropped at Router-1: GigabitEthernet0/0 is administratively down.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Router-1 | GigabitEthernet0/0 | 192.168.1.1/24 | 255.255.255.0 | routed |  |
| Router-1 | GigabitEthernet0/1 | 10.10.0.1/24 | 255.255.255.0 | routed |  |
| PC-1 | FastEthernet0 | 192.168.1.10/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |
| PC-2 | FastEthernet0 | 192.168.1.11/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |
| FileServer | FastEthernet0 | 10.10.0.20/24 | 255.255.255.0 | VLAN 1 | 10.10.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Router-1](configs/Router-1.txt)
- [SW-Floor2](configs/SW-Floor2.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
