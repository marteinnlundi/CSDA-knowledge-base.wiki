# Email Account Compromise (EAC)

> [!NOTE]
> **TLDR**
> Unlike [[Business Email Compromise (BEC)|BEC]], EAC involves a **genuinely hijacked** email account — the emails really do come from the trusted source, because the attacker has taken it over (password compromise, malware, etc.), not merely spoofed its address.

## Definition

Attacker takes control of a real email account — through password compromise, malware, or similar — and uses that genuine access for fraud. Closely related to, and often paired with, [[Business Email Compromise (BEC)|BEC]].

## Why it's harder to catch than BEC

Because the email genuinely originates from the real account and passes normal sender-authentication checks (SPF/DKIM/DMARC), EAC messages don't trigger the "spoofed sender" red flags that a naive BEC attempt might. Detection has to rely on behavioural signals instead — unusual login locations/times, forwarding-rule changes, or content that doesn't match the sender's normal style.

## See also

- [[Business Email Compromise (BEC)]] · [[Spoofing]]
- Reading: [[Week 02 - Scanners Live in Vain]]
