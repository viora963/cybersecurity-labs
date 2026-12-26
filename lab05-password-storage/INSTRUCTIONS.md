# Lab 5: Password storage and offline cracking (instructions)

[← All labs](../README.md) · [My solution](README.md)

## Context

A company has found a copy of its password table on the internet. It wants to know how long its users' passwords will hold, and how to store them so that the next leak does much less damage.

## Scope

- In scope: sample hashes created for the exercise and a small login service.
- Rule: never test hashes that belong to real people.

## Requirements

| Area | Expected result |
|---|---|
| Identification | Recognise common hash formats by eye, then compare with automated tools. |
| Fast hashes | Measure cracking speed on ordinary hardware and recover weak passwords. |
| Salt | Show what a salt protects against, and what it does not. |
| Slow hashes | Compare the cost of bcrypt and Argon2id with that of a fast hash. |
| Migration | Build a login that upgrades outdated hashes without asking users to do anything. |

## Acceptance criteria

- Speeds and timings are measured, not quoted from elsewhere.
- A salted but weak password is shown to be crackable.
- New passwords are stored with Argon2id.
- An account with outdated settings is upgraded at its next login.

## Deliverables

- The measurements, with the hardware used.
- The login service and its test results.
- A recommendation for password storage.
