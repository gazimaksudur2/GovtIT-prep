# State, cookies and caching

[Web technologies and programming](README.md) · [Core resources](../README.md)

## Essential — where does the state live?

HTTP is stateless in the sense that requests have their own meaning. A server can still keep persistent application data. A sequence of requests can also represent one user's session.

| Mechanism | Location | Typical lifetime and use |
|---|---|---|
| Cookie | Browser, sent automatically on eligible requests | Session or explicit expiry, for example a preference |
| Server-side session | Application memory or shared store | Until expiry or termination, for example a draft report selection |
| localStorage | Browser storage for an origin | Normally persists across visits until cleared |
| sessionStorage | Browser storage scoped to an origin and page session | Usually lasts for that tab's page session |
| HTTP cache | Private browser cache or shared intermediary | Stores reusable responses according to caching rules |

A browser origin consists of scheme, hostname and effective port. Paths do not define separate origins. Browser storage entries do not automatically become HTTP headers. Cookie matching follows its own domain, path and other attribute rules.

## Worked trace — remember a preference

A response includes this illustrative preference cookie.

```http
Set-Cookie: language=bn; Path=/; Max-Age=3600
```

An eligible subsequent request within the hour can include the following field.

```http
Cookie: language=bn
```

The preference itself is in the browser. With a server-side session, a cookie can instead hold an opaque identifier that the application uses to locate a record. If two application instances keep unrelated in-memory records, moving between them can lose the draft. Shared session storage is one solution. Routing the same session to one instance helps until that instance becomes unavailable.

## Important — freshness and validation

A cache can reuse a stored response while fresh. When validation is required it can send a validator such as an entity tag (ETag) from a previous response. Consider a public branch directory with no personal details. Assume zero initial age and negligible transmission time.

```http
Cache-Control: max-age=120
ETag: "directory-v3"
```

At 10:00:00 the browser stores the directory. At 10:01:30 its age is 90 seconds and the response is still fresh. At 10:02:10 the age is 130 seconds. To revalidate, the browser may send this header.

```http
If-None-Match: "directory-v3"
```

If the representation is unchanged, a 304 response lets the browser reuse its stored body. If changed, a 200 response can supply the new representation. `no-cache` allows storage but requires validation before reuse. `no-store` instructs caches not to store this exchange. `private` limits storage to private caches. The practice [report handler](server.md) uses no-store so each exercise reads the data again.

## Original written practice

**Question 1.** Are `https://reports.example.org/a` and `https://reports.example.org:443/b` the same origin? What changes if the second port is 8443?

**Model answer.** The first two share scheme, host and effective port 443. The paths differ but the origin is the same. Port 8443 creates a different origin.

**Question 2.** A user closes a tab. The next day a language preference remains but an unfinished form is gone. Give one design that would produce this result.

**Model answer.** Store the language in localStorage and keep the incomplete form in sessionStorage for that tab. After the page session ends, opening a fresh tab can retain the preference without retaining that form. Browser settings and session restoration can affect persistence.
