# Lab 7: Network attacks and defences (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

A small company runs its intranet over HTTP and manages its router over Telnet. It believes the internal network is safe because it is internal. Test that belief, then rebuild the network so that an insider gains as little as possible.

## Scope

- In scope: an isolated container network with a server, a victim and an attacker.
- Rule: attack traffic must never leave the lab network.

## Requirements

| Area | Expected result |
|---|---|
| Confidentiality | Show what can be read by listening to the network. |
| Interception | Place the attacker between two machines without either noticing. |
| Availability | Measure the effect of a flood of connection requests. |
| Detection and blocking | Write IDS rules for these attacks, then block them with an IPS and study the side effects. |
| Protection | Fix the causes with SYN cookies, encryption, a VPN and protection against ARP spoofing. |
| Segmentation | Apply a default-deny firewall that keeps legitimate use working. |

## Acceptance criteria

- Passwords can be read before the fixes, and not after.
- Every attack is replayed after its fix.
- The server still answers during the flood.
- Administration is possible only through the VPN.
- At least one false positive is documented.

## Deliverables

- Commented evidence for each attack.
- The detection rules and firewall policy.
- A table of what the attacker can still see after each defence.
