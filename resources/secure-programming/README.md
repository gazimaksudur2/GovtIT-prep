# Secure programming

[Core resources](../README.md)

Work from a precise contract. Which values are valid, who may use them, what state may change and what should happen on failure? The code samples are independent classroom exercises intended for local testing with fictional data.

## Study sequence

- [ ] [Input validation and memory safety](validation.md) — parse a bounded numeric field in C without partial updates.
- [ ] [Web application controls](web.md) — write and test an authorization decision for a branch report.
- [ ] [Secure development and assurance](assurance.md) — design release checks, safe logs and a duplicate-resistant workflow.

## Quick revision

| Question | Essential distinction |
|---|---|
| Is the request well formed? | Validate type, format, length and range |
| Does the action make business sense? | Check current state and the applicable business rules |
| May the caller perform it? | Evaluate the authenticated identity, action and resource |
| How will another component interpret the value? | Bind SQL values and use the correct rendering method for the output context |
| What happens twice or on failure? | Check transaction boundaries, duplicate handling, errors and logs |

The OWASP cheat sheets cited in these lessons were consulted on 30 December 2026.

Review [C strings and storage](../structured-programming/arrays-and-memory.md), [the branch report](../web-technologies/server.md) and [software testing](../software-engineering/testing.md) as needed.
