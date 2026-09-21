# RADIUS

> [!NOTE]
> **TLDR**
> [RADIUS](https://en.wikipedia.org/wiki/RADIUS) (Remote Authentication Dial-In User Service) is a protocol for authenticating users against a remote server. It can be pointed at [[Active Directory]] to centralise authentication decisions.

## What it does

Rather than every service checking credentials itself, RADIUS lets a device (a VPN gateway, a WiFi access point, a switch) forward an authentication request to a central RADIUS server. That server can, in turn, be configured to check against [[Active Directory]] — letting an organisation reuse one identity store across many different kinds of network access points.

## Where it shows up in this course

Named in the Week 3 access-control material alongside [[LDAP]] and [[PAM (Pluggable Authentication Modules)|PAM]] as one of the ways Linux systems perform networked authentication.

## See also

- [[Active Directory]] · [[LDAP]] · [[PAM (Pluggable Authentication Modules)]] · [[Kerberos]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
