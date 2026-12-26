# Lab 2: DAC, MAC, RBAC and ABAC (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

The document application is now used by several teams. Authors want to share their files, security wants a clearance policy that no one can override, administrators want to manage roles instead of individuals, and legal wants editing limited to working hours.

## Scope

- In scope: sharing, clearance, roles and contextual rules in the document application.
- Out of scope: identity federation and account creation.

## Requirements

| Area | Expected result |
|---|---|
| Discretionary control | Authors decide who may read or edit their own documents. |
| Mandatory control | A clearance policy applies to everyone, authors included. |
| Role-based control | Permissions belong to roles, and users receive roles. |
| Attribute-based control | Drafts stay private, and editing is limited to working hours. |
| Combination | A request succeeds only if every model allows it. Unknown actions are refused. |

## Acceptance criteria

- Read access does not give write access.
- Sharing a document never bypasses the clearance policy.
- A user without the right role is refused, even with a direct URL.
- A draft is hidden from everyone except its author.
- An edit outside working hours is refused, whatever the user's other rights.

## Deliverables

- The data model and the control functions.
- Evidence of an allowed and a refused case for each model.
- An explanation of which model wins when they disagree.
