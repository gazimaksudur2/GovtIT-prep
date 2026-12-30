# HTTP methods, status codes and APIs

[Web technologies and programming](README.md) · [Core resources](../README.md)

## Essential — read an exchange

HTTP describes requests and responses. An API defines how a caller can use an application, including accepted inputs, the representation of the result and error behaviour. A web API can exchange JSON, XML or other representations.

Here is a simplified HTTP/1.1 exchange for the [branch report](architecture.md). Blank lines separate header fields from content. Transport framing details are omitted.

```http
GET /api/branches?id=1 HTTP/1.1
Host: reports.example.org
Accept: application/json

```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"branch":"North","accounts":3,"total":1200}
```

The request line states the method, target and protocol version. Accept describes the client's preferred response formats. Content-Type describes the actual representation in the message. A JSON object uses named properties. An array preserves the order of its elements. In the example, 1200 is a number and "North" is a string.

## Essential — choose a method

**Safe** means the client requests a read-only operation. **Idempotent** means repeating the same request has the same intended effect on the server as sending it once. Status codes and incidental logging may still differ.

| Method | Typical intent | Safe | Idempotent by method semantics |
|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Obtain corresponding headers without response content | Yes | Yes |
| POST | Ask the target to process submitted data | No | No guarantee |
| PUT | Create or replace state at the specified target | No | Yes |
| PATCH | Apply a partial change | No | No guarantee |
| DELETE | Remove the target's current association | No | Yes |

Setting a label to "Reviewed" is idempotent. Incrementing a counter by one is not. Repeating DELETE can yield 204 on the first request and 404 later, with the item absent after either. Sending a form via POST does not itself provide confidentiality.

## Worked decisions — pick a status

| Situation | Response | Why |
|---|---|---|
| Known branch, even with zero accounts | 200 OK | A valid representation is available |
| New report job created | 201 Created | Can include Location for the created resource |
| Request accepted for later processing | 202 Accepted | Work is outstanding |
| Successful operation without content | 204 No Content | No JSON body to parse |
| Use a still-valid stored representation after revalidation | 304 Not Modified | No replacement representation is sent |
| Invalid ID syntax | 400 Bad Request | The request fails the input contract |
| Required authentication missing or invalid | 401 Unauthorized | Authentication challenge is needed |
| Understood request refused by policy | 403 Forbidden | Permission is denied |
| Branch does not exist | 404 Not Found | No matching resource |
| POST to a GET-only endpoint | 405 Method Not Allowed | Include the permitted methods in Allow |
| Change conflicts with current resource state | 409 Conflict | The caller may need to resolve the conflict |
| Unexpected application error | 500 Internal Server Error | Server failed while fulfilling the request |
| Temporary service unavailability | 503 Service Unavailable | Service currently cannot handle the request |

The first digit identifies informational (1xx), success (2xx), redirection (3xx), client error (4xx) or server error (5xx) responses. Redirects can use Location. For example, 303 can direct a browser to retrieve a result page after a form submission.

## Important — REST and protocol versions

REST is an architectural style with constraints including a uniform interface, client-server separation, stateless interactions and explicit cacheability. Resource identifiers name resources, and representations describe them. JSON alone does not establish that an API satisfies REST constraints. A SOAP service uses a structured XML envelope for messages. SOAP is a messaging protocol and REST is a design style.

HTTP/1.1 can reuse TCP connections. HTTP/2 multiplexes streams over a TCP connection. A missing TCP segment can delay multiple streams sharing that byte stream. HTTP/3 uses QUIC over UDP, allowing independent stream delivery when losses affect only one stream. Method meanings remain substantially the same.

## Original written practice

**Question.** A client submits a new report job with POST. The server creates it but the response is lost. Explain the risk of repeating the call and suggest a design for recognizing retries.

**Model answer.** A second POST might create another job. Give each logical submission a unique request ID. Store it with the result under a uniqueness constraint in the same transaction. On a retry by the same caller with the same inputs, return the stored result. Handle reuse with conflicting inputs separately. See [transactions](../database-management/transactions.md) for the atomicity requirement.

## Further reading

RFC 9110 for methods and status semantics, RFC 5789 for PATCH, RFC 9113 for HTTP/2 and RFC 9114 for HTTP/3.
