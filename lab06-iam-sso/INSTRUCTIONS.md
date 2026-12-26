# Lab 6: From identity silos to SSO (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

Three internal applications were built by three different teams, and each has its own accounts. Employees juggle several passwords, and a former intern can still log in to one of the tools. The company wants one identity per person, managed in one place.

## Scope

- In scope: a library app, a help desk, an intranet, an identity provider and a directory.
- Rule: applications must end up storing no passwords.
- Out of scope: high availability and production certificates.

## Requirements

| Area | Expected result |
|---|---|
| Assessment | Document how each application stores accounts, and the risks that follow. |
| Single sign-on | Connect two applications to an identity provider with OpenID Connect, using `state`, `nonce` and PKCE. |
| Authorisation | Give access through roles. A valid account without a role gets nothing. |
| Central directory | Make LDAP the only source of users and groups, read through an account with minimal rights. |
| Older application | Connect the third application to the directory directly. |
| Resilience | Observe what happens when a user joins, changes role, or the directory stops. |

## Acceptance criteria

- One login opens both connected applications.
- An authenticated user without a role is refused.
- A user added to the directory can use all three applications with no other change.
- A change of group changes the user's rights everywhere.
- No application database contains a password.

## Deliverables

- An architecture diagram.
- The result of each scenario.
- The remaining risks, especially encryption and availability.
