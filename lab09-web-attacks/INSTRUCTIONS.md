# Lab 9: Web attacks and fixes (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

*ShopLab*, an online shop, is due to open soon. Its search, login, guest book and diagnostic pages were written quickly. Assess it as an outside attacker would, then deliver a version in which the same attacks fail.

## Scope

- In scope: the ShopLab website, its database and the SSH service of its server.
- Rule: everything runs locally in containers. No real website is tested.

## Requirements

| Area | Expected result |
|---|---|
| Injection | Assess the login and search pages, and measure how much data can be reached. |
| Stored credentials | Assess how well the stored passwords resist cracking. |
| Client side | Check whether a visitor's session can be stolen through published content. |
| Server side | Check whether a page can be made to run system commands. |
| Authentication | Assess resistance to automated password guessing. |
| Correction | Fix the cause of each flaw, then add a second layer of defence. |

## Acceptance criteria

- The original payloads no longer work.
- The database account reaches only the data it needs.
- Passwords are stored with a slow, salted hash.
- Session cookies cannot be read by JavaScript.
- Automated guessing is slowed down, then blocked.

## Deliverables

- The payload, impact and cause of each flaw.
- The corrected code.
- Evidence of each attack before and after.
