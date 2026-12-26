# Lab 10: OWASP Top 10

[← All labs](../README.md)

## Brief

**Scenario:** *ShopLab* has passed its first round of fixes. Assess it again from the account of an ordinary user, `alice`, against the OWASP Top 10 (2021).

**Objectives**

- Exploit flaws in access control, configuration, file upload and outgoing requests.
- Fix them in the source code.
- Replay each attack, then look for ways around the fixes.

**Environment:** Docker containers with PHP and Apache. The starter code is by Pr. NASRI, and I applied the first round of fixes following the lab instructions.

| Category | Weakness | Flaw | Fix |
|---|---|---|---|
| A01 Broken Access Control | CWE-639, CWE-862 | Other customers' invoices, self-promotion to admin | Check owner and role on the server |
| A05 Security Misconfiguration | CWE-548 | Directory listing, forgotten backup, `phpinfo`, missing headers | Remove, disable, add headers |
| A08 Integrity Failures* | CWE-434 | Any file accepted, then executed | Check type, rename, forbid execution |
| A10 SSRF | CWE-918 | Server fetches any URL | Allow only public HTTP(S) addresses |

\* The course files this flaw under A08. OWASP 2021 maps CWE-434 to A04, Insecure Design.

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

**First fix:** the server resolves the host and rejects private and reserved addresses.

> [!CAUTION]
> Do not reuse this version. It stops the original attack but can be bypassed. See [Second round](#second-round-bypassing-the-first-fixes).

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

## Second round: bypassing the first fixes

Blocking the original attack is not enough, so the fixes were tested again after the lab, in separate containers. The hardened versions below were tested there, not deployed in ShopLab.

### SSRF

The first fix checks an address, then lets PHP resolve the name again and follow redirects. Both gaps were exploitable:

| Test | First fix | Hardened version |
|---|---|---|
| Direct internal address | Refused | Refused |
| Public page redirecting to an internal one | **Secret leaked** | Refused |
| DNS rebinding (simulated) | **Secret leaked** | Refused |
| Response that is not an image | Accepted | Refused |
| Response above 5 MB | Accepted | Refused |
| Valid public image | Accepted | Accepted |

The hardened version connects to the exact address it checked, never follows redirects, and accepts only images (PHP 8.2 or later):

```php
function telecharger_image(string $url): ?string {
    $p = parse_url($url);
    $scheme = strtolower($p['scheme'] ?? '');
    $host   = strtolower($p['host'] ?? '');
    $ports  = ['http' => 80, 'https' => 443];
    if (!isset($ports[$scheme]) || isset($p['port']) || isset($p['user']) || isset($p['pass'])) return null;
    if (!preg_match('/^[a-z0-9]([a-z0-9.-]*[a-z0-9])?$/', $host)) return null;

    // Every address behind the name must be public (PHP 8.2+)
    $ips = gethostbynamel($host) ?: [];
    if (!$ips) return null;
    foreach ($ips as $ip) {
        if (!filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4 | FILTER_FLAG_GLOBAL_RANGE)) return null;
    }

    $query = isset($p['query']) ? '?' . $p['query'] : '';
    $data = '';
    $ch = curl_init("$scheme://$host" . ($p['path'] ?? '/') . $query);
    curl_setopt_array($ch, [
        CURLOPT_RESOLVE        => ["$host:{$ports[$scheme]}:{$ips[0]}"], // connect to the checked address
        CURLOPT_FOLLOWLOCATION => false,                                 // no redirect to an internal host
        CURLOPT_PROTOCOLS      => CURLPROTO_HTTP | CURLPROTO_HTTPS,
        CURLOPT_PROXY          => '',
        CURLOPT_CONNECTTIMEOUT => 3,
        CURLOPT_TIMEOUT        => 5,
        CURLOPT_WRITEFUNCTION  => function ($ch, $part) use (&$data) {
            $data .= $part;
            return strlen($data) > 5_000_000 ? 0 : strlen($part);        // stop above 5 MB
        },
    ]);
    $ok = curl_exec($ch) && curl_getinfo($ch, CURLINFO_RESPONSE_CODE) === 200;
    return $ok && @getimagesizefromstring($data) ? $data : null;
}
```

In production, an allowlist of trusted domains and a firewall rule on outgoing traffic add a second barrier.

### File upload

The first rule lists forbidden extensions, and such lists are easy to leave incomplete. The hardened rule refuses everything except the names the application generates, turns PHP off in the folder and ignores any uploaded `.htaccess`:

```apache
<Directory /var/www/html/uploads>
    AllowOverride None
    Options -Indexes -ExecCGI
    php_admin_flag engine off
    Require all denied
    <FilesMatch "^[0-9a-f]{16}\.(jpg|png|gif)$">
        Require all granted
    </FilesMatch>
</Directory>
```

This goes in the Apache configuration, not in `.htaccess`. Seven script and configuration files (`.php`, `.PHP`, `.phtml`, `.php5`, `.pht`, `.php.jpg`, `.htaccess`) were all refused. PHP code hidden inside a valid image was served as an image and did not run.

### Promotion link

`promouvoir.php` still changes data with a GET request, so a malicious link could make an administrator promote someone (CSRF, CWE-352). It should require POST and a session token:

```php
// At login: $_SESSION['csrf'] = bin2hex(random_bytes(32));
$jeton = $_SESSION['csrf'] ?? '';
$recu  = $_POST['csrf'] ?? '';
if ($_SERVER['REQUEST_METHOD'] !== 'POST' || $jeton === ''
    || !is_string($recu) || !hash_equals($jeton, $recu)) {
    http_response_code(403);
    exit;
}
```

Tested on its own, only a POST request with the right token passed.

## Key takeaways

- Access control must be checked for each object and each action, not only at login.
- Several of these flaws are leftovers, not bugs. Cleaning up before release is a security task.
- Two layers on the upload matter: the second one neutralised a file that had passed before the first existed.
- A fix needs its own attack test. The first SSRF check looked correct and still leaked the secret in two ways.
