# Lab 1: Bell-LaPadula and Biba (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

A company stores its documents in a small web application. Every account can open and change every file, from the public brochure to the source code of its main product. Management wants two guarantees: secrets must not leak downwards, and trusted content must not be corrupted from below.

## Scope

- In scope: the document application, its database and its read, create and edit pages.
- Out of scope: authentication, transport encryption and the hosting server.

## Requirements

| Area | Expected result |
|---|---|
| Classification | Give every user and document a confidentiality level and a separate integrity level, on a scale of four. |
| Confidentiality | Apply the Bell-LaPadula rules to every read and write. |
| Integrity | Apply the Biba rules to every read and write. |
| Central enforcement | Keep the rules in one module that every page calls before acting. |
| Trusted input | Base each decision on levels stored in the database, never on values sent by the browser. |

## Acceptance criteria

- A user cannot open a document above their clearance, even by typing its URL.
- A highly cleared user cannot write into a less classified document.
- A trusted user cannot rely on a document of lower integrity.
- A less trusted user cannot change a document of higher integrity.

## Deliverables

- The database changes and the control module.
- One piece of evidence for each of the four rules.
- A short comparison of the two models.
