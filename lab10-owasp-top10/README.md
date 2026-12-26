# Lab 10: OWASP Top 10

> Original instructions: [lab10.md](https://github.com/nasri-lab/introduction-cybersecurity/blob/main/labs/lab10.md)

[← All labs](../README.md)

## Goal

Exploit four OWASP Top 10 (2021) categories in *ShopLab*, then fix them in the source code. The attacker starts as `alice`, an ordinary user.

The starter code is by Pr. NASRI. I applied the fixes following the lab instructions.

| Category | Flaw | Fix |
|---|---|---|
| A01 Broken Access Control | Other customers' invoices, self-promotion to admin | Check owner and role on the server |
| A05 Security Misconfiguration | Directory listing, forgotten backup, `phpinfo`, missing headers | Remove, disable, add headers |
| A08 Integrity Failures | Any file accepted, then executed | Check type, rename, forbid execution |
| A10 SSRF | Server fetches any URL | Allow only public HTTP(S) addresses |

## IDOR (A01)

**Problem:** any logged-in user could read another client's invoice by changing `id` in the URL. Here alice opens the administrator's invoice with `facture.php?id=5`:

![Alice reads the admin's invoice](images/idor-admin-invoice.png)

**Fix:** the query now also checks that the invoice belongs to the logged-in user.

```diff
- SELECT client, montant, detail FROM factures WHERE id = ?
+ SELECT client, montant, detail FROM factures WHERE id = ? AND client = ?
```

**Proof:** the same `facture.php?id=5` is now refused.

![Invoice not found](images/idor-fixed.png)

## Forced browsing (A01)

**Problem:** `promouvoir.php?user=alice` is linked nowhere, but it worked for any logged-in user:

![Alice becomes an administrator](images/forced-browsing.png)

**Fix:** a hidden URL is not a protection, so the page now checks the role first.

```php
if (!est_admin()) {
    http_response_code(403);
    // …
    exit;
}
```

**Proof:** an ordinary user now gets a 403.

![403 for an ordinary user](images/forced-browsing-fixed.png)

## Security misconfiguration (A05)

**Problem:** the server gave away information.

- `/uploads/` listed its content, including a forgotten `backup.sql` with password hashes.
- `/phpinfo.php` revealed versions, modules and paths.
- `X-Frame-Options` and `X-Content-Type-Options` were missing, and `X-Powered-By` was present.

![Directory listing with the backup](images/directory-listing.png)

**Fix:** I deleted both files, disabled the listing and added the headers in the shared `inc.php`.

```php
header('X-Frame-Options: DENY');
header('X-Content-Type-Options: nosniff');
header('Referrer-Policy: no-referrer');
header_remove('X-Powered-By');
```

**Proof:** the browser's network tab then showed these headers.

```text
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

## SSRF (A10)

**Problem:** the import page downloads an image from a URL. Given `http://interne/secret.txt`, it returned the credentials of a service the browser cannot reach (values masked):

![Internal secret returned by the server](images/ssrf-secret.png)

**Fix:** the server now resolves the host and rejects private and reserved addresses.

```php
function url_autorisee($url) {
    $p = parse_url($url);
    if (!$p || empty($p['scheme']) || empty($p['host'])) return false;
    if (!in_array(strtolower($p['scheme']), ['http', 'https'], true)) return false;
    $ip = gethostbyname($p['host']);
    if (!filter_var($ip, FILTER_VALIDATE_IP)) return false;
    return (bool) filter_var($ip, FILTER_VALIDATE_IP,
        FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE);
}
```

**Proof:** the internal address is now refused.

![Internal URL refused](images/ssrf-fixed.png)

## Unrestricted file upload (A08)

**Problem:** the profile page kept the original file name and the `uploads` folder executed PHP. Uploading a small PHP script instead of a photo ran commands on the server:

![Output of the id command](images/webshell-id.png)

**Fix:** two independent layers.

1. **On upload:** the real type is checked with `getimagesize`, and the file gets a random name and a fixed extension.
2. **In the folder:** Apache refuses to serve any script.

```apache
Options -Indexes
<FilesMatch "\.(php|phtml|phar)$">
    Require all denied
</FilesMatch>
```

**Proof:** a PHP file is now refused at upload.

![PHP file refused at upload](images/upload-fixed.png)

The script uploaded before the fix was still on disk, but could no longer run:

![Forbidden](images/webshell-blocked.png)

## Going further

These fixes stop the attacks in the lab. In production I would also:

- **SSRF:** connect to the address that was checked, and refuse redirects. The host is currently resolved a second time when the file is fetched, which leaves room for DNS rebinding. An allowlist of domains would be stronger.
- **Upload:** re-encode images and store them outside the web root, since a valid image can still carry hidden code.
- **Promotion:** use a POST request with a CSRF token instead of a GET link.

## What I learned

- Access control must be checked for each object and each action, not only at login.
- Several of these flaws are leftovers, not bugs. Cleaning up before release is a security task.
- Two layers on the upload matter: the second one neutralised a file that had passed before the first existed.
