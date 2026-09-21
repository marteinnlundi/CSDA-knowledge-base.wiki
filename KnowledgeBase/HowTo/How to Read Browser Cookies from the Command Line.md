# How to Read Browser Cookies from the Command Line

> [!NOTE]
> **Goal**
> Locate and inspect a Chrome/Chromium cookie store directly, without going through browser DevTools. Cookies are stored in a per-browser, per-OS [SQLite](https://en.wikipedia.org/wiki/SQLite) database.

## Steps

1. **Locate the Cookies file for your OS:**

   ```text
   Linux:   ~/.config/google-chrome/Default/Cookies
   OSX:     ~/Library/Application Support/Google/Chrome/Default/Cookies
   Windows: C:\Users\<yourusername>\AppData\Local\Google\Chrome\User Data\Default\Cookies
   ```

2. **Query it directly with `sqlite3` and page through the raw bytes:**

   ```bash
   sqlite3 Cookies "select * from cookies" | hexdump -C | less
   ```

3. **If the file is locked (browser running), check what's holding it open:**

   ```bash
   fuser Cookies
   ```

## Notes

- Cookie values may be stored as plain text, weakly encrypted, or encoded (e.g. Base64) — don't assume a readable dump means a readable value.
- The most common way an attacker actually gets these values remotely (rather than locally, as above) is [[Cross-Site Scripting (XSS)]] — stealing a cookie via injected JavaScript rather than reading the local SQLite file at all.

## See also

- [[sqlite3 for Browser Cookies]] — CommandLine reference.
- [[Broken Authentication and Session Attacks]] · [[Cross-Site Scripting (XSS)]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
