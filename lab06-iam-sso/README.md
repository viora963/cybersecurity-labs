# Lab 6: From identity silos to SSO

[← All labs](../README.md)

## Brief

**Scenario:** three internal applications each keep their own accounts, so people have several passwords and former staff keep their access.

**Objectives**

- Show the risks of separate accounts.
- Introduce single sign-on with OpenID Connect.
- Make one LDAP directory the source of identity.
- Test joining, changing role and an outage.

**Environment:** Docker, Keycloak, OpenLDAP, two PHP apps and one Flask app.

| App | Stack | Step 1 | Step 2 | Step 3 |
|---|---|---|---|---|
| BiblioGI (library) | PHP | Local accounts | Keycloak | Keycloak + LDAP |
| HelpDesk (tickets) | Python / Flask | Local accounts | Keycloak | Keycloak + LDAP |
| IntraGI (intranet) | PHP | Local accounts | Local accounts | LDAP directly |

```mermaid
flowchart LR
    B[BiblioGI] -->|OIDC| K[Keycloak]
    H[HelpDesk] -->|OIDC| K
    K -->|LDAP, read-only| L[(OpenLDAP)]
    I[IntraGI] -->|LDAP bind| L
```

## Step 1: the problem with silos

Alice has three accounts, three passwords and three password policies. The storage differs too: BiblioGI uses bcrypt, HelpDesk uses scrypt, and IntraGI uses unsalted MD5.

![IntraGI accounts with MD5 hashes](images/silo-md5-accounts.png)

Mehdi, a former intern who has left, could still log in to IntraGI. Removing someone means remembering every application.

## Step 2: single sign-on with Keycloak

I created a `gi4-lab` realm with users, roles and one OpenID Connect client per app. BiblioGI and HelpDesk were changed to redirect to Keycloak, and their password columns were dropped.

![Keycloak login page](images/keycloak-login.png)

The login uses the authorization code flow, with three protections: `state`, `nonce` and PKCE.

| Test | Result |
|---|---|
| Alice logs in to BiblioGI, then opens HelpDesk | No second password: SSO works |
| Eve has an account but no role | Authenticated, but access refused |
| Alice logs out of BiblioGI | HelpDesk stays logged in |

![HelpDesk opened through SSO](images/sso-helpdesk.png)

Eve's case shows the difference between **authentication** (who you are) and **authorisation** (what you may do):

![Eve is authenticated but has no role](images/no-role-denied.png)

The ID token says who the user is. The access token says what the client may access on their behalf.

## Step 3: one directory for everyone

OpenLDAP becomes the source of identity, with `ou=people` for users and `ou=groups` for groups. I added Alice from the command line (`ldapadd`, `ldappasswd`) and Bob with phpLDAPadmin.

Keycloak connects with a **read-only** service account. That account cannot read `userPassword`, which limits the damage if it leaks.

![Keycloak connection tests succeed](images/ldap-connection-test.png)

A mapper turns LDAP groups into Keycloak roles, and all six users were imported:

![Six users synchronised](images/ldap-sync.png)

IntraGI was changed to authenticate against LDAP directly, and its `password_md5` column was removed:

![Directory page fed by LDAP](images/ldap-directory.png)

### Scenarios

| Scenario | Result |
|---|---|
| New user added to LDAP | Works in all three apps, nothing else to configure |
| Bob moved to the `admin` group | Admin in all three apps |
| OpenLDAP stopped | IntraGI's directory page fails with "Can't contact LDAP server" |
| Traffic captured on port 389 | LDAP runs without TLS |

![Bob is now an administrator](images/bob-promoted.png)

## Limits

- **LDAP is not encrypted.** With a simple bind, passwords cross the network in clear text. My capture shows the unencrypted connection being opened, not a password. LDAPS or StartTLS is needed in production.
- **The directory is a single point of failure**, and IntraGI showed a raw PHP error when it was down.
- **Logging out is not global.** Each app keeps its own session unless back-channel logout is set up.
- IntraGI shares the password but does not get SSO, because an LDAP bind needs the password each time.

## Key takeaways

- Centralising identity makes joining, changing role and leaving a single action.
- Applications are safer when they never see a password.
- The central service becomes critical, so its availability and encryption matter more.
