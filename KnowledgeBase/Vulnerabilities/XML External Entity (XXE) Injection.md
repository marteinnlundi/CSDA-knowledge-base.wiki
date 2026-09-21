# XML External Entity (XXE) Injection

> [!NOTE]
> **TLDR**
> [XXE](https://en.wikipedia.org/wiki/XML_external_entity_attack) abuses an XML parser that resolves external entity references, letting an attacker read local files, trigger SSRF, cause denial of service, or fingerprint an internal network — all through a data format nobody originally designed with security in mind.

## How it works

The XML standard includes an **External General Parsed Entity**: a reference inside an XML document that points somewhere else, which a parser will expand and splice into the document it returns. XML is common in backends and is sometimes used at the protocol level, so the attacker just needs to get their crafted entity reference parsed.

A **[Document Type Definition (DTD)](https://en.wikipedia.org/wiki/Document_type_definition)** defines an XML document's structure and attributes so two systems can agree on an interchange format — and it can be supplied *externally* to the document itself. As the lecture puts it: **"Nobody was thinking about security with these things."**

## Example: port scanning through XXE

An XXE-vulnerable parser can be turned into a blind network probe by embedding a reference that forces the server to fetch a URL on the attacker's behalf:

```html
<img src="192.168.1.30:4444">
```

- If the request **times out**, nothing is listening on that host/port.
- If an `onError()` handler fires, an HTTP response *was* triggered — something is there.

This timing/error side-channel lets an attacker fingerprint hosts sitting behind a firewall — for example, identifying other machines inside a [[Demilitarized Zone (DMZ)]] — purely by how the vulnerable server's XML parser reacts.

> [!NOTE]
> **Source note**
> The course material also references "Out of Band XML External Entity" as a distinct technique, but the corresponding lecture slides carried only a heading with no extractable explanatory text — flagging rather than guessing at the out-of-band mechanics here.

## Defences

- **Disable external entity and DTD processing** in the XML parser entirely — the standard, complete fix.
- Treat any server that fetches attacker-influenced URLs (even indirectly, via a parser) as an SSRF risk.

## See also

- [[Demilitarized Zone (DMZ)]]
- [[Cross-Site Scripting (XSS)]] · [[SQL Injection]] — other injection classes with the same root cause: trusting attacker-controlled input.
- Reading: [[Week 04 - The Wild Wide Web]]
