# Labs 3 & 4: Linux audit and hardening (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

An old Linux server is still running on the internal network and nobody knows exactly what it exposes. Before deciding its future, the company wants to know how easily it can be attacked and how far it can be secured.

## Scope

- In scope: one Metasploitable 2 virtual machine, tested from one Kali Linux machine.
- Rule: both machines stay on a private virtual network, with no exposure to the internet.
- Out of scope: exploiting the FTP backdoor and replacing the operating system.

## Requirements

| Area | Expected result |
|---|---|
| Exposure | List the reachable services and rank the five most critical. |
| Remote access | Assess how well SSH resists password guessing. |
| Traceability | Find the traces of the attack in the system logs. |
| Baseline | Measure the security level with an audit tool before any change. |
| Hardening | Restrict SSH, filter incoming traffic by default and stop services that are not needed. |
| Verification | Repeat the scan and the audit after the changes. |

## Acceptance criteria

- Only the administration port is still reachable from the attacker machine.
- Direct root login over SSH is disabled.
- The audit score is recorded before and after, with any difference in test conditions.
- The server can still be administered.

## Deliverables

- A risk table for the exposed services.
- The configuration changes, with a reason for each.
- A before and after comparison, including the remaining risks.
