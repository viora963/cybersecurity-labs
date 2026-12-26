# Lab 9: Web attacks and fixes

[← All labs](../README.md)

## Brief

**Scenario:** *ShopLab*, a small online shop, is about to go live. Test it as an attacker would, then fix it and replay every attack.

**Objectives**

- Find and exploit injection, XSS and authentication flaws.
- Fix the root cause of each one.
- Prove that the original attacks no longer work.

**Environment:** Docker containers with PHP, Apache, MySQL and an attacker machine.

| Finding | Weakness | Root cause | Fix |
|---|---|---|---|
| SQL injection | CWE-89 | Input concatenated into SQL | Prepared statements, least privilege |
| Password cracking | CWE-916 | Unsalted MD5 | bcrypt |
| Stored XSS | CWE-79 | Output not escaped, cookie readable by JavaScript | Escaping, `HttpOnly`, CSP |
| Command injection | CWE-78 | Input passed to a shell | Strict validation, `escapeshellarg` |
| Brute force | CWE-307 | Unlimited attempts | Captcha and lockout per IP |

## Part 1: attacks

### SQL injection on the login

```text
Username:  ' OR '1'='1' -- 
```

The quote closes the string, the condition is always true, and `--` comments out the password check. The database returns the first user, which is the administrator.

![Injection in the login form](images/sqli-login.png)

A single `'` was enough to reveal the flaw, because the error is displayed:

![SQL error shown to the visitor](images/sqli-error.png)

### Reading other data with UNION

`ORDER BY 3` failed, so the search query has two columns. That is enough to append any other table:

```sql
zzz' UNION SELECT username, password FROM utilisateurs -- 
```

![Accounts and MD5 hashes](images/union-users.png)

The application's database account also had access to an unrelated HR database, so salaries, ID numbers and bank details leaked too (fictional data):

![HR data from another database](images/union-hr-data.png)

The admin's MD5 hash was found by an online lookup: `password`.

### Stored XSS

A script posted in the guest book sends each visitor's cookie to the attacker:

```text
[172.21.0.1]  PHPSESSID=<session id removed>
```

It worked because the session cookie had no `HttpOnly` flag. The next step is to replay the cookie to take over the session. **I do not present that as proven:** the screenshot I kept shows `admin.php` still refusing access.

### Command injection

The diagnostic page runs `ping` with the visitor's input. A `;` adds a second command, which exposed the database credentials and the system accounts:

![/etc/passwd read through the ping form](images/command-injection.png)

### Brute force

Using the accounts from `/etc/passwd`, a 15-word dictionary found four SSH passwords out of five accounts. The same list found alice's web password on the fourth try. The `backup` account was not a target: its shell is `nologin`.

## Part 2: fixes

### SQL injection

```php
$st = mysqli_prepare($c, "SELECT username, role, password FROM utilisateurs WHERE username = ?");
mysqli_stmt_bind_param($st, 's', $u);
```

The query structure and the values travel separately, so input can no longer become SQL. The login bypass is refused and the UNION returns nothing:

![UNION injection returns no result](images/union-blocked.png)

As a second layer, the database account was limited to the `app` database. I did not capture a separate test of that layer.

### Passwords

Hashes were migrated to bcrypt and are checked with `password_verify`. The online lookup no longer recognises them.

### XSS

Messages go through `htmlspecialchars`, the cookie is `HttpOnly` and `SameSite`, and a Content Security Policy blocks inline scripts. The payload is now shown as plain text:

```text
anonyme
<script>alert('xss')</script>
```

### Command injection

Only an IP address or a host name is accepted, and the argument is escaped:

![Invalid target message](images/command-injection-blocked.png)

### Brute force

Failures are counted per IP address: captcha after 3, 60-second lockout after 5. The script is stopped at its third password:

```text
[-] password
[-] 123456
[!] Bloqué sur 'azerty' (protection active) — brute force stoppé.
```

## Remaining risks

- **Brute force:** the counter is per IP address, so an attacker using many addresses can avoid it. A per-account limit and multi-factor authentication would close that gap.
- **Session cookie:** the lab runs over HTTP. In production the cookie also needs the `Secure` flag, and the site needs HTTPS.
- **Error messages:** `display_errors` must be off in production, because the SQL error above helped the attack.

## Troubleshooting notes

- **The old code kept running.** PHP's OPcache still held the vulnerable version after I copied the fixed files. Restarting the web container solved it.
- **"MySQL server has gone away".** The corrected search page called `mysqli_prepare(db(), …)` without keeping the connection, so PHP closed it straight away. Storing it first (`$c = db();`) fixed it.

## Key takeaways

- Three of these attacks are the same mistake: data interpreted as code.
- Least privilege limits the damage when another defence fails.
- Fixing a login does not log out sessions that are already open. They must be invalidated as well.
