# Lab 5: Password storage and offline cracking

[← All labs](../README.md)

## Brief

**Scenario:** a password database has leaked. Work out how quickly it falls, then design storage that resists the same attack.

**Objectives**

- Identify hash formats and crack the weak ones.
- Measure the cost of fast and slow hash functions.
- Build a login that upgrades old hashes without disturbing users.

**Environment:** Kali Linux, Hashcat, John the Ripper, Python and MySQL.

## 1. Recognising a hash

| Hash looks like | Algorithm |
|---|---|
| 32 hex characters | MD5 |
| 40 hex characters | SHA-1 |
| 64 hex characters | SHA-256 |
| `$2b$12$…` | bcrypt, cost 12 |
| `$argon2id$v=19$m=…,t=…,p=…$…` | Argon2id |
| `$6$…` | SHA-512crypt (Linux `/etc/shadow`) |

Bare hex is ambiguous: `hashid` listed many candidates for the MD5 sample. Neither `hash-identifier` nor `hashid` recognised the bcrypt sample in my tests, although its `$2b$` prefix identifies it by eye. Tools help, but knowing the formats matters.

`hashid -m` also gives the Hashcat mode number, which Hashcat needs because it does not guess the algorithm.

## 2. Cracking fast hashes

Hashcat benchmark on my laptop CPU (Intel i5-10210U):

| Algorithm | Mode | Speed |
|---|---|---|
| MD5 | 0 | 558.0 MH/s |
| SHA-1 | 100 | 260.8 MH/s |
| SHA-256 | 1400 | 102.0 MH/s |

That is about **6.1 billion SHA-256 guesses per minute** without a dedicated GPU. With `rockyou.txt`, John found `hello` (MD5) and Hashcat found `123456` (SHA-256) almost instantly.

## 3. What a salt does, and does not do

Without a salt, two users with the same password get the same hash. With a random salt each, the hashes differ and precomputed rainbow tables become useless.

A salt is not secret, though. A dictionary attack still works on a weak password:

```text
<sha256 hash>:<salt>:supersecret

Session..........: hashcat
Status...........: Cracked
```

My first attempt failed. Mode `1420` expects `sha256(salt + password)`, but the script computed `sha256(password + salt)`, which is mode `1410`.

## 4. Slow hashes

| Function | Parameters | Time per hash |
|---|---|---|
| SHA-256 | none | 0.000686 ms |
| bcrypt | cost 10 | 64.35 ms |
| bcrypt | cost 12 | 225.92 ms |
| bcrypt | cost 14 | 908.75 ms |
| Argon2id | 64 MB, t=2, p=2 | 64.95 ms |

bcrypt at cost 12 is roughly **330,000 times slower** than SHA-256 here. A user does not notice 226 ms at login. An attacker drops from millions of guesses per second to four or five per core.

Argon2id also has a memory cost, which makes large parallel attacks on GPUs expensive.

## 5. Login with transparent rehash

I ran a Python and MySQL login service using Argon2id. It upgrades old hashes when a user logs in, the only moment the clear password is available:

```python
ph.verify(stored_hash, clear_password)

if ph.check_needs_rehash(stored_hash):
    new_hash = ph.hash(clear_password)
    # UPDATE users SET password_hash = %s WHERE id = %s
```

To test it, I created an account with weak parameters (`t=1, m=8192, p=1`), restored the strong ones (`t=3, m=65536, p=2`) and logged in again:

```text
[AUTH SUCCESS] Bienvenue, etudiant_gi !
[INFO] Migration de sécurité : mise à niveau des paramètres du hash...
[INFO] Empreinte mise à jour en base de données.
```

## Key takeaways

- Speed is a quality for checksums and a flaw for password storage.
- A salt defeats precomputation. Only a slow function defeats guessing.
- Cost settings age, so plan the upgrade path from the start.
