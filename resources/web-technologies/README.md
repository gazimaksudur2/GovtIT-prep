# Web technologies and programming

[Core resources](../README.md)

Follow a single branch report from a browser form to a database and back. The example uses the fictional [DBMS practice tables](../database-management/sql.md). Branch 1 has three accounts totaling 1,200 units. Branch 3 exists with no accounts. Branch 9 does not exist. Preserve these differences throughout the exercise.

## Study sequence

- [ ] [Client-server architecture and request tracing](architecture.md) — follow the URL through the network and application tiers.
- [ ] [HTTP methods, status codes and APIs](http.md) — write a request and choose the correct response.
- [ ] [State, cookies and caching](state.md) — distinguish browser state, server state and cached responses.
- [ ] [HTML forms, CSS and JavaScript](browser.md) — build a form and render an asynchronous result.
- [ ] [Server-side programming and SQL](server.md) — validate input, run a report and return JSON.

## Try the example

The two programming lessons are self-contained as reading exercises. To run them together, save the HTML block as `index.html` and the JavaScript block as `report.js`. The [server lesson](server.md) gives the remaining files and local launch steps. These files are for practice. The repository itself uses plain Markdown.

## Quick revision

| Question | Key distinction |
|---|---|
| Two-tier or three-tier? | Identify which component has direct database access |
| GET or POST? | Identify whether the intended operation retrieves data or asks for processing that may change state |
| Cookie or session? | Identify what the browser holds and what the server stores |
| 200 or 404? | An existing branch with zero accounts is a valid result |
| Why check input twice? | Browser feedback helps the user. The server independently enforces its contract |

## Further reading

Kurose and Ross, *Computer Networking: A Top-Down Approach*, eighth edition, chapter 2, for the Web and application architectures. RFC 9110 and RFC 9111 cover HTTP semantics and caching. The HTML Living Standard covers form submission, and the Fetch Standard defines web request and response processing.
