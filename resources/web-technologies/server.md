# Server-side programming and SQL

[Web technologies and programming](README.md) · [Core resources](../README.md)

## Essential — specify the endpoint

This exercise uses a Python 3 application and SQLite. The server adapter turns an HTTP request into a Python environment, calls the application and writes its returned bytes to the connection. The application uses the standard Web Server Gateway Interface (WSGI). The same separation between routing, validation, query and response applies in other languages.

| GET request | Status | Expected JSON |
|---|---:|---|
| `/api/branches?id=1` | 200 | `{"branch":"North","accounts":3,"total":1200}` |
| `/api/branches?id=3` | 200 | `{"branch":"East","accounts":0,"total":0}` |
| `/api/branches?id=9` | 404 | `{"error":"Unknown branch"}` |
| `/api/branches?id=0` | 400 | `{"error":"Invalid ID"}` |

Accept exactly one id parameter containing one to six decimal digits, first digit nonzero. A positive ID may be syntactically valid even when the database has no matching branch. Reject other query parameters for this small exercise.

## Worked program — a local report service

Use a separate practice folder. Save the first code block from the [SQL setup](../database-management/sql.md) as `setup.sql`. Save the [browser lesson](browser.md) blocks as `index.html` and `report.js`. Save the following block as `server.py` in the same folder. It uses only the Python standard library.

```python
import json
import re
import sqlite3
from pathlib import Path
from urllib.parse import parse_qs
from wsgiref.simple_server import make_server

root = Path(__file__).resolve().parent
db = sqlite3.connect(":memory:")
db.executescript((root / "setup.sql").read_text(encoding="utf-8"))

def lookup(query):
    params = parse_qs(query, keep_blank_values=True)
    ids = params.get("id", [])
    if (len(params) != 1 or len(ids) != 1
            or not re.fullmatch(r"[1-9][0-9]{0,5}", ids[0])):
        return "400 Bad Request", {"error": "Invalid ID"}

    row = db.execute("""
        SELECT b.branch_name, COUNT(a.account_id), COALESCE(SUM(a.balance), 0)
        FROM branch AS b LEFT JOIN account AS a ON a.branch_id = b.branch_id
        WHERE b.branch_id = ?
        GROUP BY b.branch_id, b.branch_name
    """, (int(ids[0]),)).fetchone()

    if row is None:
        return "404 Not Found", {"error": "Unknown branch"}
    return "200 OK", {"branch": row[0], "accounts": row[1], "total": row[2]}

def app(env, start_response):
    path = env["PATH_INFO"]
    files = {"/": ("index.html", "text/html"),
             "/report.js": ("report.js", "text/javascript")}
    extra = []
    mime = "application/json"
    if path not in files and path != "/api/branches":
        status, data = "404 Not Found", {"error": "Unknown path"}
    elif env["REQUEST_METHOD"] != "GET":
        status, data = "405 Method Not Allowed", {"error": "GET only"}
        extra = [("Allow", "GET")]
    elif path in files:
        name, mime = files[path]
        status = "200 OK"
        body = (root / name).read_bytes()
    else:
        status, data = lookup(env.get("QUERY_STRING", ""))

    if mime == "application/json":
        body = json.dumps(data, separators=(",", ":")).encode("utf-8")
    headers = [("Content-Type", mime), ("Content-Length", str(len(body))),
               ("Cache-Control", "no-store")]
    start_response(status, headers + extra)
    return [body]

if __name__ == "__main__":
    with make_server("127.0.0.1", 18743, app) as server:
        server.serve_forever()
```

Run `python3 server.py` from the practice folder and visit `http://127.0.0.1:18743/`. Stop with Ctrl+C. Each launch creates a fresh in-memory dataset. This demonstration uses a single-threaded local server, plain HTTP and fictional records. It omits production deployment, authentication and persistent storage.

## Important — explain the query

The placeholder `?` is bound to the ID separately from the SQL statement. The trailing comma in `(int(ids[0]),)` forms a one-element tuple. Browser validation helps ordinary form users, while the handler independently validates incoming parameters.

The [LEFT JOIN](../database-management/reports.md) keeps branch 3 even when there is no matching account. Counting the non-null account key gives zero. COALESCE converts the empty sum to zero. Grouping by the branch means that a missing branch produces no group. This is why `fetchone()` returns None for ID 9, while ID 3 yields a row.

The handler serializes a dictionary to JSON and then encodes the text as bytes. Content-Length counts the transmitted bytes. The [browser script](browser.md) parses the JSON and updates the existing page.

## Original written practice

**Question 1.** A developer changes the LEFT JOIN to an INNER JOIN. Which test in the contract reveals the mistake? What if the developer changes only the count to `COUNT(*)`?

**Model answer.** Branch 3 loses its row under an inner join, producing 404 instead of a valid empty report. With the left join retained, `COUNT(*)` counts the one null-extended row and incorrectly returns one account. Testing branch 1 alone misses both defects.

**Question 2.** Design tests for an ambiguous parameter, a missing parameter and a valid but unknown ID.

**Model answer.** Use `id=1&id=2` and an empty query to expect 400. Use `id=9` to expect 404. Check both status and error body. A second submission for ID 1 should still return the original report because this GET handler only reads the tables.
