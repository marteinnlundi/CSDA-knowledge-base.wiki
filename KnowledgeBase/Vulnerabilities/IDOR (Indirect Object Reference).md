# IDOR (Indirect Object Reference)

> [!NOTE]
> **TLDR**
> If a URL identifies *which* record you're looking at — a user ID, a document number — and the server doesn't check whether *you're* allowed to see that particular record, changing the identifier is often all it takes to see someone else's.

## How it's found

Browsers default to hiding the full URL bar on some platforms, which makes this class of bug easy to miss as a user — the lecture's own advice is to default to *showing* the URL bar, precisely so patterns like this are visible.

Many web applications generate URLs procedurally: a username, a numeric ID, a record number, sometimes a hex string that may or may not be a hash. Whatever the format, **some kind of predictable pattern is very hard to avoid entirely** — and a predictable pattern is exactly what makes IDOR exploitable: increment an ID, swap a username, and see what comes back.

## Why it's dangerous

The vulnerability isn't in the URL structure itself — it's in the *missing check* on the server side. A URL like `/invoices/1042` is completely fine if the server verifies the logged-in user owns invoice 1042 before returning it. It's an IDOR vulnerability if the server just fetches whatever ID is asked for.

## Defences

- Enforce authorisation on every object access, server-side — never rely on an ID being "hard to guess" as the only protection.
- Prefer indirect references (a per-session mapping table) over exposing raw database IDs where feasible.
- Log and rate-limit sequential access patterns against object-identifier endpoints.

## See also

- [[Same-Origin Policy]] · [[Cross-Site Request Forgery (CSRF)]]
- Reading: [[Week 04 - The Wild Wide Web]]
