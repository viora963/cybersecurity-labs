# Lab 10: OWASP Top 10 (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

The first round of fixes on *ShopLab* is finished, and new features have been added: invoices, profile photos and image import. A customer account is enough to reach them. Find out what an ordinary customer can do beyond their rights.

## Scope

- In scope: the features available to a logged-in customer, and the server configuration.
- Starting point: one ordinary account, without administrator rights.
- Rule: everything runs locally in containers.

## Requirements

| Area | Expected result |
|---|---|
| Access control | Try to read other customers' data and to gain administrator rights. |
| Configuration | Look for exposed files, unnecessary information and missing security headers. |
| Outgoing requests | Check whether the server can be used to reach internal services. |
| File upload | Check whether an uploaded file can be executed. |
| Correction | Fix each flaw in the source code or the server configuration. |
| Retest | Look for ways around the fixes, not only at the original attack. |

## Acceptance criteria

- A customer sees only their own invoices.
- Administrator actions are refused to everyone else, on the server.
- No backup, diagnostic page or folder listing is public.
- Internal addresses cannot be reached, including by redirect or DNS rebinding.
- An uploaded file never runs, whatever its name.

## Deliverables

- The findings, classified by OWASP category and CWE.
- The fixes, with evidence.
- The limits of the fixes and the hardened versions.
