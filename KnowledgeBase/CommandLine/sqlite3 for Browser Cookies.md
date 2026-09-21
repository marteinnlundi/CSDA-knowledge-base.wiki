# sqlite3 for Browser Cookies

Browsers store cookies in a local [SQLite](https://en.wikipedia.org/wiki/SQLite) database file. The `sqlite3` CLI can read it directly — no browser UI or dedicated cookie-dumping tool required.

## Cookie store locations

| OS | Path |
|---|---|
| Linux | `~/.config/google-chrome/Default/Cookies` |
| macOS | `~/Library/Application Support/Google/Chrome/Default/Cookies` |
| Windows | `C:\Users\<yourusername>\AppData\Local\Google\Chrome\User Data\Default\Cookies` |

## Example commands

Dump the cookies table and inspect it as a hex/ASCII listing:

```bash
sqlite3 Cookies "select * from cookies" | hexdump -C | less
```

Check what process currently has the file open (useful if the browser is running and the file is locked):

```bash
fuser Cookies
```

> [!NOTE]
> **Cookies aren't always plain text**
> Values may be stored as plain text, encrypted (often weakly), or encoded (e.g. Base64) — don't assume a raw dump is immediately readable. See [[Broken Authentication and Session Attacks]] for how stolen cookies get used, and [[Same-Origin Policy]] / [[HTTP Strict Transport Security (HSTS)|HSTS]] for why cookies sent over a mixed HTTP/HTTPS page are a particular risk.

## See also

- How to Read Browser Cookies from the Command Line
- [[Broken Authentication and Session Attacks]]
- [[Cross-Site Scripting (XSS)]] — the most common way cookies get stolen remotely
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
