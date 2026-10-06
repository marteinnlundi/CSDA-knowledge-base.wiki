# OAuth 2.0 and the Authorization Code Flow

> [!NOTE]
> **TLDR**
> [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth) ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) is the framework for **delegated access** — letting an application use some of your resources *without* handing it your password. Supported by Google, Facebook and Microsoft; described by the developers who have to implement it as "an absolute dog's breakfast."

## The four roles

| Role | Who it is |
|---|---|
| **Client** | The application that wants access (App XYZ) |
| **Resource owner** | The user who owns the data |
| **Authorization server** | Issues tokens after the user approves (Service ABC's authorization endpoint) |
| **Resource server** | Holds the data and checks the token before serving it |

## Authorization Code Flow (RFC 6749 §4.1)

The most secure flow, and the one the lecture diagrams:

1. The app asks the user whether to link to Service ABC; the user says yes.
2. The app makes an **authorization request** to the authorization server's authorization endpoint.
3. The service returns an authorization page, which the app displays.
4. The user checks the requested permissions, logs in to the service, and approves.
5. The service issues a short-lived **authorization code** back to the app.
6. The app presents that code to the service's **token endpoint**.
7. The service issues an **access token** to the app.
8. The app presents the access token and requests the resource; the resource server verifies the token (via the authorization server's introspection endpoint) and returns the resource.

The point of the two-step dance is that the credential the browser handles (the code) is short-lived, single-use, and useless on its own — the actual access token is exchanged server-to-server.

## Token types

- **Access token** — short-lived key to the resource. Treat as a bearer credential: whoever holds it has the access.
- **Refresh token** — long-lived, used to obtain new access tokens without re-prompting the user. The reason "log out everywhere" is harder than it sounds, and the same caching problem [[Single Sign-On (SSO)]] has generally.

## Other flows

- **Implicit** — token returned straight from the authorization endpoint, no refresh token. Largely deprecated.
- **Client Credentials** — server-to-server, no user involved at all.
- **Resource Owner Password** — the app takes the user's password directly, which defeats the entire purpose. Discouraged.

## What it is not

OAuth handles **access**, not **identity** — it does not tell the client *who* the user is. That layer is [[Federated Identity (OIDC, SAML and Entra ID)|OpenID Connect]], built on top of it.

## See also

- [[Federated Identity (OIDC, SAML and Entra ID)]] · [[Single Sign-On (SSO)]] · [[Identity and Access Management (IAM)]]
- [[JWT Vulnerabilities and Attacks]] · [[Broken Authentication and Session Attacks]]
- [[AAA (Authentication, Authorisation and Accountability)]]
- Reading: [[Week 08 - Identity and Access Management]]
