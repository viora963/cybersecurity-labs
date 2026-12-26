# Lab 1: Bell-LaPadula and Biba

[← All labs](../README.md)

## Brief

**Scenario:** an internal document app lets every user read and edit everything. The organisation needs classified documents to stay confidential and trusted documents to stay reliable.

**Objectives**

- Enforce confidentiality with Bell-LaPadula.
- Enforce integrity with Biba.
- Check that every forbidden read and write is refused on the server.

**Environment:** PHP and MySQL, running locally.

| Model | Protects | Read rule | Write rule |
|---|---|---|---|
| Bell-LaPadula | Confidentiality | No read up | No write down |
| Biba | Integrity | No read down | No write up |

## Implementation

Users and documents each get a level from 1 to 4 for confidentiality, and a separate one for integrity.

```sql
ALTER TABLE utilisateurs ADD niveau_habilitation_conf INT DEFAULT 1;
ALTER TABLE documents    ADD classification_conf      INT DEFAULT 1;
ALTER TABLE utilisateurs ADD COLUMN niveau_confiance_integ INT DEFAULT 1;
ALTER TABLE documents    ADD COLUMN niveau_integ           INT DEFAULT 1;
```

The four rules live in one file, `security.php`:

```php
// Bell-LaPadula: confidentiality
function peutLireBellLaPadula($user, $document) {
    return $user['niveau_habilitation_conf'] >= $document['classification_conf'];
}
function peutEcrireBellLaPadula($user, $document) {
    return $document['classification_conf'] >= $user['niveau_habilitation_conf'];
}

// Biba: integrity
function peutLireBiba($user, $document) {
    return $document['niveau_integ'] >= $user['niveau_confiance_integ'];
}
function peutEcrireBiba($user, $niveauIntegDocCible) {
    return $niveauIntegDocCible <= $user['niveau_confiance_integ'];
}
```

The read, create and edit pages call these functions before doing anything.

## Tests

**Bell-LaPadula** (alice = 4, bob = 1)

Bob opens a level 4 document and is refused (no read up):

![Read refused: insufficient confidentiality level](images/blp-no-read-up.png)

Alice tries to save a level 1 document and is refused (no write down). Creating one is refused too.

![Edit refused: classification below the user's clearance](images/blp-no-write-down.png)

**Biba** (alice = 1, bob = 4)

Bob opens a level 1 document and is refused, because `1 >= 4` is false (no read down):

![Read refused: insufficient integrity level](images/biba-no-read-down.png)

Alice edits a level 4 document and is refused, because `4 <= 1` is false (no write up):

![Edit refused: no write up](images/biba-no-write-up.png)

## Key takeaways

- The two models mirror each other because they answer different questions: who may *learn* this, and who may *be trusted to change* it.
- "No write down" looks odd at first. It stops a highly cleared user from leaking secrets into a public document.
- **Check the stored level, not the submitted one.** My first edit page checked the classification chosen in the form, which the user controls. In the second exercise I changed it to check the document's level from the database.
