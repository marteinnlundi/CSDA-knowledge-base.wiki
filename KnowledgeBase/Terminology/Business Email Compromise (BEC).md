# Business Email Compromise (BEC)

> [!NOTE]
> **TLDR**
> [BEC](https://en.wikipedia.org/wiki/Business_email_compromise) spoofs an email address to look like it comes from a trusted source (an executive, vendor, or colleague) to trick staff into wiring money or sending sensitive data. The sender's real account is **not** compromised — only its appearance is faked.

## Definition

Attacker impersonates an executive, vendor, or colleague by email — typically via a spoofed or look-alike sender address — to trick staff into wiring money or handing over sensitive data.

## BEC vs EAC

These two are closely related and often paired, but the mechanism differs:

| | Account itself | Mechanism |
|---|---|---|
| **BEC** | Not compromised | Sender address is **spoofed** to *look* trusted |
| [[Email Account Compromise (EAC)]] | Actually compromised | Email genuinely **comes from** the hijacked real account |

EAC is in some ways more dangerous, since the emails pass normal authentication checks (SPF/DKIM) that would catch a naively spoofed BEC attempt.

## See also

- [[Email Account Compromise (EAC)]] · [[Spoofing]] · [[Vishing]]
- Reading: [[Week 02 - Scanners Live in Vain]]
