# How to Manually Test for SQL Injection

> [!NOTE]
> **Goal**
> Find and confirm a [[SQL Injection]] point by hand, before reaching for an automated tool like [[sqlmap]]. Manual testing is quieter and teaches you what the automated tool is actually doing under the hood.

## Steps

1. **Submit a legitimate query, then a broken one.** Try a normal input (e.g. `flowers`), then the same input with a stray quote appended (`flowers'`). If the application returns a database-flavoured error message on the second attempt, the input is very likely being concatenated directly into a SQL statement without sanitisation.

2. **Determine the number of columns** the underlying query selects, by incrementing `n` until the query breaks:
   ```sql
   ORDER BY 1#
   ORDER BY 2#
   ORDER BY 3#   -- etc., until this errors — that tells you the column count
   ```

3. **Determine the database version**, once you know the column count, using a `UNION SELECT` that puts `version()` into a column position you know gets reflected back in the response:
   ```sql
   UNION SELECT 1,2,version()#
   ```
   A follow-up like `substring(version(),2,1)=5` can confirm a specific major version character by character.

4. **If there's no visible output at all (blind injection)**, test with True/False pairs and compare the application's behaviour (response content, timing, or HTTP status) between them:
   ```sql
   and 1=1;#     -- should behave like a normal/true request
   and 1=2;#     -- should behave differently if the injection point is real
   ```

## See also

- [[SQL Injection]] — the underlying vulnerability class and defences.
- [[sqlmap]] — automates this entire process (and is far more likely to get you detected/blocked, since it's noisy).
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- Lab: [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
