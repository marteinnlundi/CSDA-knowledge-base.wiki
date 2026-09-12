# SQL Injection (SQLi)

An attack that inserts or **injects** malicious SQL code into a query that an application sends to its database. When the database executes the tampered query, the attacker can read, modify, or delete data — or in some configurations execute OS commands.

---

## How it works

A web login form might build a query like:

```sql
SELECT * FROM users WHERE username = '<input>' AND password = '<input>';
```

If user input is not sanitised, an attacker enters:

```
username: admin'--
password: anything
```

Which produces:

```sql
SELECT * FROM users WHERE username = 'admin'--' AND password = 'anything';
```

`--` comments out the rest of the query, bypassing the password check entirely.

---

## Types

| Type | How it works | When to use |
|------|-------------|-------------|
| **Error-based** | Forces DB errors that leak schema/data in messages | Error messages visible in the response |
| **Union-based** | Appends a `UNION SELECT` to read other tables | Column count + types can be matched |
| **Boolean-blind** | True/false conditions — page changes reveal one bit at a time | No visible output, only page differences |
| **Time-based blind** | Injects `SLEEP(N)` — response delay leaks one bit at a time | No visible output, response timing measurable |
| **Out-of-band** | Exfiltrates via DNS or HTTP callbacks | Outbound connections allowed from DB server |

> **Time-based blind** is the most common type sqlmap finds in modern MySQL apps. It is slow — each bit costs a round-trip with a `SLEEP()` call. Multi-threading is auto-disabled for this type.

---

## Attack flow (Lab 03)

1. Discover the injectable parameter (a login form field).
2. Confirm injection type with `sqlmap`.
3. Enumerate databases → enumerate tables → dump credentials.
4. Look for **plaintext passwords** — a common misconfiguration.
5. Attempt **credential reuse** on SSH or other services.

See **[Lab 03 — Web SQLi & Reverse Shell](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)**.

---

## Defences

- **Parameterised queries / prepared statements** — the single most effective control. User input is never interpolated into SQL syntax.
- **Stored procedures** (correctly implemented).
- **Input validation** — reject unexpected characters at the boundary.
- **Least privilege on the DB account** — the web app user should not be able to `DROP` tables or access other schemas.
- **WAF** — adds detection, but is not a substitute for parameterised queries.
- **Error suppression** — never expose raw DB error messages to the browser.

---

## See also

- **[Tools/sqlmap](Tools/sqlmap)** — automated SQLi detection and exploitation
- **[Concepts/Lateral-Movement](Concepts/Lateral-Movement)** — credential reuse after a DB dump
- **[Labs/Lab-03-Web-SQLi-and-Reverse-Shell](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)**
