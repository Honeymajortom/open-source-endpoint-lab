# Phase 4: Keycloak SSO federated to Active Directory

Keycloak reads users and groups from AD, then signs them into Fleet (SAML), Velociraptor (OIDC) and NetBird (OIDC). One AD login, MFA on top, access decided by AD group.

## What was built
- Keycloak 26.8.1 at `https://sso.lab.local`, database in the existing MySQL, heap capped at 768 MB
- AD: read-only service account `svc-keycloak`, group `Endpoint-Admins`
- **AD CS** on the DC (Enterprise Root CA) so the DC serves **LDAPS on 636**
- Realm `lab` with read-only LDAP federation and a group mapper; TOTP MFA enforced
- Fleet SAML SSO and Velociraptor OIDC SSO

## Tests passed
| Test | Result |
|---|---|
| Admin (`etorres`) signs in with AD password + OTP | Fleet ✅ Velociraptor ✅ |
| Wrong password | Rejected |
| Valid AD user with no tool account (`apatel`, Finance) | Refused by Fleet and Velociraptor |
| User disabled in AD | Next sign-in blocked |

## Key finding: Windows Server 2025 requires LDAP signing
Keycloak's first bind failed with a vague "Naming Error". Reproducing the bind with `ldapwhoami` showed the real cause: *Strong(er) authentication required*. Instead of weakening the DC, AD CS was installed so the DC serves LDAPS, and Keycloak trusts the CA via `KC_TRUSTSTORE_PATHS`. The certificate is issued to the DC's name, so Keycloak resolves it by name through `extra_hosts`.

**Lesson:** when an app gives a vague error, reproduce the step with a basic tool to get the real one.

## Other lessons
- Group sync failed with `GroupsMultipleParents` because AD nests groups under more than one parent; turning *Preserve Group Inheritance* off imports a flat list.
- Fleet matches SSO users by **email**, so every AD user who might sign in needs an email-format value (no mailbox needed).
- A negative test can fail for the wrong reason. `apatel` was first rejected because she had no email, not because she lacked access. Use logs to confirm *why* and *which path* a test took.
- Register SSO users in Velociraptor **before** switching the authenticator, or nobody can log in.
- A client secret pasted into chat was regenerated immediately.

## Mid-session revocation test
Disabling `etorres` in AD while she was signed in: **both open sessions kept working**. AD only blocks *new* sign-ins. Revocation needs a step in each tool or in Keycloak (end sessions, shorter session lifetimes). Keep two admins per tool so one can revoke the other.
