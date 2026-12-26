# Lab 2: DAC, MAC, RBAC and ABAC

[← All labs](../README.md)

## Brief

**Scenario:** the same document app now needs sharing between colleagues, mandatory classification, job roles and rules that depend on context.

**Objectives**

- Let authors share their own documents (DAC).
- Impose a clearance policy that nobody can override (MAC).
- Grant permissions through roles (RBAC).
- Restrict drafts and editing hours (ABAC).

**Environment:** PHP and MySQL, running locally.

| Model | Who or what decides | Rule in this lab |
|---|---|---|
| DAC | The document's owner | The author shares read or write access |
| MAC | A central policy | Clearance must be at least the classification |
| RBAC | The user's role | A role grants `DOC_READ`, `DOC_CREATE`, `DOC_EDIT` |
| ABAC | Attributes and context | Drafts are private; editing only from 08:00 to 18:00 |

## 1. DAC: the owner decides

A `partages` table links a document, a user and a right. The author gets a sharing form:

![Sharing form where alice gives bob read access](images/dac-share-form.png)

Before sharing, bob could not open the document. With read access he can view it, but editing is still refused:

![Edit refused for bob](images/dac-write-denied.png)

## 2. MAC: the policy overrides the owner

```php
function peutAccederMAC($user, $document) {
    return (int)$user['niveau_habilitation'] >= (int)$document['classification_niveau'];
}
```

Alice shares a level 3 document with bob, whose clearance is 1. DAC says yes, MAC says no, and access is refused:

![Access refused by MAC](images/mac-overrides-dac.png)

Alice herself was blocked from her own document until her clearance was raised to 3. Under MAC, being the author gives no special right.

## 3. RBAC: the role decides

```php
function aPermissionRBAC($user_id, $nom_permission, $pdo) {
    $sql = "SELECT COUNT(*)
            FROM user_roles ur
            JOIN role_permissions rp ON ur.role_id = rp.role_id
            JOIN permissions p ON rp.permission_id = p.id
            WHERE ur.user_id = ? AND p.nom = ?";
    $stmt = $pdo->prepare($sql);
    $stmt->execute([$user_id, $nom_permission]);
    return $stmt->fetchColumn() > 0;
}
```

Bob is a student (read only), so opening `creer.php` directly by URL is refused. Alice is a teacher and can create and edit.

![Create refused for the student role](images/rbac-create-denied.png)

## 4. ABAC: the context decides

```php
function peutAccederABAC($user, $document, $action, $heureAujourdhui) {
    if ($action === 'lecture') {
        if ($document['statut'] === 'brouillon')
            return (int)$user['id'] === (int)$document['auteur_id'];
        if ($document['statut'] === 'publie')
            return true;
    }
    if ($action === 'ecriture') {
        return $heureAujourdhui >= 8 && $heureAujourdhui < 18;
    }
    return false;
}
```

Alice cannot read another author's draft:

![Draft refused to a non-author](images/abac-draft-denied.png)

With the time simulated at 22:00, editing is refused even to someone who has every other right:

![Edit refused outside working hours](images/abac-outside-hours.png)

## Key takeaways

- The models stack: a request must pass **every** check, so the strictest one wins.
- DAC is flexible but relies on each owner's judgement. MAC removes that choice.
- RBAC is easiest to administer. ABAC expresses rules that roles cannot, such as time of day.
- Ending `peutAccederABAC` with `return false` means an unknown action is refused by default.
