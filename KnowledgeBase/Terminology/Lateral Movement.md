# Lateral Movement

> [!NOTE]
> **TLDR**
> Lateral movement is using access gained on one compromised account or host to reach *another* — most commonly by reusing stolen credentials — rather than needing a fresh exploit for every hop.

> [!NOTE]
> **Thin source coverage**
> This term appears in this course specifically as the label for the credential-reuse step in [[Lab 03 - Web App, SQL Injection and Reverse Shell|Lab 03]]. It isn't independently defined at length in the lecture material, so this page stays short rather than inventing detail beyond that lab's own framing.

## The textbook example from this course

[[Lab 03 - Web App, SQL Injection and Reverse Shell]] dumps a web application's user database via [[SQL Injection]] and finds plaintext passwords. The lateral-movement step is trying those same credentials against the target's OS-level SSH login — a very common real-world weakness, since the same password reused across a web app and an OS account turns one database dump into a full system compromise.

## See also

- [[SQL Injection]] · [[Reverse Shell]] · [[Advanced Persistent Threat (APT)]]
- Lab: [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
