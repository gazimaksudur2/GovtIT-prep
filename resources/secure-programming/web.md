# Web application controls

[Secure programming](README.md) · [Core resources](../README.md)

## Essential — protect each boundary

The [branch report](../web-technologies/server.md) is a local programming demonstration with fictional data and no authentication. In this exercise an internal version permits only assigned staff to view a branch summary. A report contains no customer names, but its total remains restricted.

| Risk | Where the rule belongs | Defensive choice |
|---|---|---|
| Unauthorized access to a record | Service handling the request | Check current permission for the action and branch on every request |
| SQL injection, where data changes query structure | Database call | Use parameterized statements for values and fixed choices for query structure |
| Cross-site scripting (XSS), where content becomes active browser code | Rendering boundary | Use text output or context-appropriate escaping |
| Cross-site request forgery (CSRF), where a browser acts with existing credentials on an unintended request | State-changing endpoint using automatically attached credentials | Use the framework's CSRF protection and verify the intended request |
| Sensitive information in errors | Error handler | Return a useful, limited message and keep diagnostic details in restricted records |

Each safeguard addresses a different decision. A parameterized statement can safely query a branch the caller has no permission to see. A login check alone does not scope the rows returned.

## Worked program — test the authorization rule

Use Python 3. Assume a trusted authentication component supplies the staff reference and a policy store supplies current grants. A grant is an exact pair of action and branch. A request may supply the branch ID, but it cannot supply its own grants. This is a standalone policy exercise, not a complete login system.

```python
def can_read(staff_id, branch_id, grants):
    if staff_id is None:
        return False
    if type(branch_id) is not int or not 1 <= branch_id <= 999999:
        return False
    allowed = grants.get(staff_id, set())
    return ("read_summary", branch_id) in allowed

grants = {
    "A": {("read_summary", 1), ("prepare_draft", 2)},
    "B": {("read_summary", 3)},
}

for staff, branch in [("A", 1), ("A", 2), ("B", 3), ("C", 1), (None, 1)]:
    print(staff, branch, can_read(staff, branch, grants))
```

| Staff | Branch | Result | Reason |
|---|---:|---|---|
| A | 1 | True | Exact action and branch match |
| A | 2 | False | Draft permission grants no report access |
| B | 3 | True | The branch is permitted even though its account count is zero |
| C | 1 | False | No explicit grant |
| None | 1 | False | No authenticated principal |

In a service, authenticate the caller, validate the field, check the exact grant and only then run the scoped query. If policy information is missing or unavailable, withhold the report and handle the error. Record the decision. Apply the same policy to exports and background jobs. See [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

## Important — explain SQL and output boundaries

In the [report query](../web-technologies/server.md), SQL contains a fixed `WHERE b.branch_id = ?` expression with the integer supplied separately. The database receives a value for the placeholder. For sorting, choose between fixed application-owned column expressions. A value placeholder generally cannot represent a column name. See [OWASP on parameterized queries](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

The [browser example](../web-technologies/browser.md) assigns the returned label to `textContent` on an ordinary display element. A browser treats the label as text there. Setting a URL, inserting HTML and embedding data in script code are different contexts. Each needs its own safe API and validation. See [OWASP on rendering untrusted text](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

## Important — protect the session

Use an established session framework. Renew the session identifier after sign-in or a privilege change. Apply expiry and invalidate the server-side session on logout. For a session cookie, Secure limits transport to secure connections, HttpOnly restricts script access to the cookie and SameSite controls when cookies accompany cross-site requests. These attributes do different jobs.

Keep GET for retrieval. Use the framework's CSRF protection for state changes with cookie credentials. A POST method alone cannot establish that the user intended a change. See OWASP's [session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) and [CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) guides.

## Original written practice

**Question 1.** A staff member's right to read branch 1 expires at midday. The menu still displays the branch. Which component decides and what should a test verify?

**Model answer.** Use the service's current policy at the time of access. A test should verify that both the screen and download path withhold the report after revocation, that no report content is returned and that the decision is recorded. Refresh the menu for usability.

**Question 2.** Compare XSS and CSRF in two sentences.

**Model answer.** XSS occurs when the browser interprets untrusted content as active code in a page, so use safe rendering appropriate to the context. CSRF involves a browser submitting an unintended authenticated request, so verify state-changing requests with the framework's CSRF defences.
