# SQL injection in a WHERE clause: retrieving hidden data

- **Lab:** [PortSwigger link](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)
- **Topic / level:** SQL injection / Apprentice
- **OWASP category:** Injection
- **Date solved:** 2026-12-20
- **Burp tools used:** Proxy (HTTP history), Repeater
- **Help used:** hint

## What was vulnerable

The product filter takes a `category` value straight from the URL
(`GET /filter?category=Gifts`) and drops it into a SQL `WHERE` clause without
escaping it. The query also has an `AND released = 1` filter so the shop only
lists released products. Because my input lands inside the query, I can break
out of the string and change what the `WHERE` clause means.

## How I found it

1. Browsed the shop and caught `GET /filter?category=Gifts` in Proxy > HTTP
   history, then sent it to Repeater.
2. Added a single quote: `category=Gifts'`. The response changed from
   `200 OK` to `500 Internal Server Error`. That told me the quote reached the
   database and broke the query, so my input was not being escaped.
3. Reasoned the query was roughly
   `... WHERE category = 'Gifts' AND released = 1`, and that my `'` was closing
   the string early and leaving a stray quote behind.
4. Built a payload to neutralise the `released = 1` filter: close the string,
   add an always-true condition, and comment out the rest.

```http
GET /filter?category=Gifts'+OR+1=1-- HTTP/2
Host: <lab-id>.web-security-academy.net
```

The response went back to `200 OK` and the body grew from ~4,877 bytes
(Gifts only) to ~11,696 bytes — every product, released or not, including the
hidden ones. Lab solved.

![Repeater showing the Gifts' OR 1=1-- request returning 200 OK with all products](../screenshots/01-sqli-hidden-data.png)

## Impact

The injected `category` value is interpreted as SQL. Here it only reveals
unreleased products, but the same unescaped parameter would let an attacker
read other tables via a UNION query (usernames, password hashes), enumerate the
database, or in the worst case alter or delete data. Any input that reaches a
SQL query unescaped is a foothold for all of that.

## Root cause

The query is built by concatenating the user-supplied `category` straight into
the SQL string. The database cannot tell my data apart from the developer's
query text, so characters like `'`, `--` and keywords like `OR` are executed as
code instead of being treated as a literal category name. The `released = 1`
filter was never a security control — it is just another part of a string I can
comment out.

## How I'd fix it

Use a parameterised query (prepared statement) so the `category` value is always
passed as data, never as SQL. The fix is the same whatever the ORM: never build
query text out of user input.

```python
# Vulnerable (my reconstruction)
category = request.args["category"]
query = (
    "SELECT * FROM products "
    f"WHERE category = '{category}' AND released = 1"
)
db.execute(query)
```

```python
# Fixed
category = request.args["category"]
query = "SELECT * FROM products WHERE category = %s AND released = 1"
db.execute(query, (category,))   # value is bound, not concatenated
```

Defence in depth: the `released = 1` filter should be enforced server-side as a
real condition the client cannot influence, and the app should return a generic
error page instead of leaking a 500 that confirms the injection.

## How I'd detect or test for it

- **Code review:** flag any SQL string built with f-strings, `+`, `%` or
  `.format()` around request data. Parameterised queries only.
- **Test:** an automated test that sends `category=x'` and asserts the response
  is a clean 400/404, never a 500.
- **Logs / WAF:** watch for `'`, `--`, `UNION`, `OR 1=1` in query-string values,
  and alert on spikes of 500s from a single parameter.
