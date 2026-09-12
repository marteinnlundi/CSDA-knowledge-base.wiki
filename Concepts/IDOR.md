# IDOR — Insecure Direct Object Reference

**IDOR** is a web vulnerability where an application exposes internal object references (database IDs, filenames, account numbers) directly in URLs or parameters **without verifying that the requester is authorised** to access that object.

---

## How it works

A legitimate user sees their account at:

```
https://example.com/account?id=1234
```

They change the `id` parameter:

```
https://example.com/account?id=1235
```

If the server returns another user's account data without checking ownership — that is IDOR.

**Attack flow:**
1. Attacker identifies a URL that contains a direct object reference (numeric ID, hash, filename).
2. They manipulate the reference to point at a different object.
3. Server executes the request without an authorisation check.
4. Attacker reads or modifies data they should not have access to.

---

## Why URLs reveal object references

- Many URLs are **generated procedurally**: user ID, item number, invoice number appear directly in the path.
- Hexadecimal strings may look like hashes but are often sequential or predictable.
- **Browsers hide the URL bar by default on mobile** — users do not see what IDs are being sent.
- It is very hard to avoid all patterns entirely.

> Finding IDOR targets via Google: `inurl:"id="` returns thousands of sites with ID-based parameters.

---

## Real-world impact

- Read other users' private data (messages, invoices, medical records).
- Modify or delete other users' objects.
- Escalate privileges by referencing admin-owned objects.

---

## Defences

- **Authorisation check on every request** — verify the requesting user owns or may access the referenced object, server-side.
- **Indirect references** — map internal IDs to per-user, per-session tokens that cannot be guessed or enumerated across users.
- **Avoid sequential IDs** for sensitive objects — use UUIDs or cryptographically random values.
- **Access control tests in code review** — for every endpoint that takes an object ID, confirm that the check exists.

---

## See also

- **[Concepts/XSS](Concepts/XSS)**
- **[Concepts/Same-Origin-Policy](Concepts/Same-Origin-Policy)**
- **[Concepts/Attack-Surface](Concepts/Attack-Surface)**
