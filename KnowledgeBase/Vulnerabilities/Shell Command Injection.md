# Shell Command Injection

> [!NOTE]
> **TLDR**
> Described in lecture as **"old but still out there"** — [shell/command injection](https://en.wikipedia.org/wiki/Code_injection#Shell_injection) happens whenever a program builds a shell command string from user input and hands it to something like `system()`. Whatever the attacker puts in the input field, the shell will happily execute.

## How it works

Example vulnerable pattern (PHP):

```php
<?php
if(isset($_GET['name']))
{
   system('echo '.$_GET['name']);
}
?>
```

`$_GET['name']` is concatenated directly into a shell command with no sanitisation. An attacker supplies shell metacharacters instead of a plain name:

```bash
`ls ../../../`
```

Backticks execute an arbitrary command and splice its output into the resulting string. Similarly, shell redirection can be smuggled in to write attacker-controlled content to disk:

```bash
echo "whatever you want" > /var/www/html/index.html
```

Anywhere user input reaches `system()`, `exec()`, backticks, or an equivalent shell-out call without strict sanitisation, this class of bug applies.

## Defences

- Never build shell commands by string concatenation with user input.
- Use language-level APIs that pass arguments as an array/list to the underlying process, rather than a single shell string (avoids shell metacharacter interpretation entirely).
- If a shell call is unavoidable, strictly allow-list the permitted input (e.g. only alphanumeric characters) rather than trying to blacklist dangerous characters.
- Run the invoking process with the minimum privilege it needs — see [[Linux Privilege Escalation]] for what an attacker does with a foothold gained this way.

## See also

- [[SQL Injection]] · [[LDAP Injection]] — the same underlying flaw (unsanitised input treated as code) against different interpreters.
- [[Linux Privilege Escalation]] · [[Reverse Shell]]
- Lab: [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
