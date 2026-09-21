# SQL Injection

> [!NOTE]
> **TLDR**
> [SQL injection](https://en.wikipedia.org/wiki/SQL_injection) happens whenever user input is concatenated straight into a SQL query instead of being treated as pure data. On a typical [[LAMP Stack|LAMP]]-style site, it's one of the highest-value bugs an attacker can find — capable of dumping an entire user table, bypassing login, or worse.

## How it works

Requires a site backed by a SQL database where SQL statements incorporate user input directly. A classic vulnerable pattern (PHP):

```php
$sql = "SELECT username FROM users WHERE id=$id";
if ($result = $mysqli->query($sql)) {
    while ($obj = $result->fetch_object()) {
        print($obj->username);
    }
}
```

Because `$id` is spliced straight into the query string, an attacker can redefine the query entirely:

```text
http://localhost/?id=-1 UNION SELECT password FROM users where id=1
```

### Finding it

Submit a legitimate value (e.g. `flowers`), then a modified one (`flowers'`). If the response comes back with a SQL-flavoured error, the parameter is likely injectable. Vulnerable code patterns can also be searched for at scale using code-search engines such as `nerdydata.com` or `publicwww.com` (e.g. a search like `depth:all "mysqli query"`).

### "Dirty SQL tricks"

- **Comment out the rest of a statement:**
  ```text
  Username: sqladmin\'--
  ```
  against `SELECT * FROM users WHERE user='admin'--' AND pass='password'`
- **Stack multiple queries with `;`:**
  ```sql
  SELECT * from users; DROP users--
  ```
- **String concatenation to dodge filters** (`+`, `||`, `CHAR`, `CONCAT`):
  ```sql
  SELECT CONCAT('0x',HEX('c:\boot.ini'))
  ```
- **Comment markers to truncate a check:**
  ```sql
  SELECT * from users where user='Jacky'\# AND password=""
  ```
- **Character-code encoding** (e.g. `char(112,104,112)`) to bypass `magic_quotes_gpc=on` filtering.

### Blind SQL injection

When the application gives no direct data back, test True/False pairs and compare the responses:

```sql
and 1=1;#     -- true
and 1=2;#     -- false
```

From there, a blind attacker can still fully map a database: determine column count by probing `ORDER BY n#` until it errors, and pull the DB version via `UNION SELECT 1,2,version()#` or `substring(version(),2,1)=5`.

## Prevention

1. Sanitise all inputs.
2. Use prepared statements / parameterised queries.
3. Use stored procedures.
4. Use PDO (PHP Data Objects) rather than raw string-built queries.
5. Allow-list input validation.
6. Escape all user-supplied input.
7. Apply least privilege to database users — "who needs to drop tables?"
8. Always test all inputs, including inputs originating from other systems, not just the obvious form fields.

Parameterisation in practice:

```text
Vulnerable:
  userInput = "'; Drop Table Test; --"
  sql = ("select city, state from dbo.ZipCodes where zipcode = '" + userInput + "'")

Safe:
  sql = "Select City, State from dbo.ZipCodes where zipcode = ?"
  cursor.execute(sql, (userInput,))
```

The safe version treats `userInput` strictly as a data value bound to a placeholder — it is never interpreted as SQL syntax, no matter what it contains.

## Exploitation tooling

[[sqlmap]] automates the brute-force route end-to-end — detection, database/table enumeration, and dumping — but it is **very detectable**; any site that's actually monitoring will notice and block it. [[Lab 03 - Web App, SQL Injection and Reverse Shell]], [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]], and [[Lab 05 - Exposing the AI-Generated Site to the Internet]] all use it against the course's own targets.

## See also

- [[sqlmap]] · [[How to Manually Test for SQL Injection]]
- [[LDAP Injection]] · [[Shell Command Injection]] — the same root cause (unsanitised input trusted as code) against different backends.
- [[LAMP Stack]]
- Labs: [[Lab 03 - Web App, SQL Injection and Reverse Shell]] · [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]] · [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
