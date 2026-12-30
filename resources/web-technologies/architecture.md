# Client-server architecture and request tracing

[Web technologies and programming](README.md) · [Core resources](../README.md)

## Essential — identify the responsibilities

A client initiates a request. A server listens for requests and returns results. Roles depend on the interaction. A web application acts as a server for the browser and as a client when it queries a separate database server.

| Architecture | Arrangement | Strength and cost |
|---|---|---|
| Two-tier | Desktop client communicates directly with database server | Few components, but business rules may need deployment to many clients |
| Three-tier | Presentation calls application service, which accesses data | Central validation and reusable operations, with another interaction to manage |
| Peer-to-peer | Peers can both request and provide resources | Distributed capacity, with greater coordination effort |

A **layer** is a logical responsibility. A **tier** is a deployment boundary. A small program may implement several layers in one process. The [local exercise](server.md) uses SQLite inside the application process. The diagram below represents a deployment with a separate database server.

```text
Presentation                 Application                    Data
Browser ── HTTP request ──→ Report service ── SQL query ──→ Database
Browser ←─ HTML or JSON ─── Report service ←─ rows ───────── Database
```

A thin client delegates most computation to a service. A rich client can perform substantial local interaction and validation. The server still has to enforce the rules for operations it accepts.

## Worked trace — from a URL to a result

Use this illustrative URL. It is an example for tracing, not a live service.

```text
https://reports.example.org:443/api/branches?id=1#summary
```

| Part | Value | Role |
|---|---|---|
| Scheme | https | Request HTTP over a protected connection |
| Host | reports.example.org | Name to resolve |
| Port | 443 | Default HTTPS port, shown explicitly |
| Path | /api/branches | Resource path |
| Query | id=1 | Input parameter |
| Fragment | summary | Client-side reference, omitted from the HTTP request target |

Assume a fresh connection, no cached response, HTTP/1.1 over TLS and TCP, and a remote IPv4 server.

1. The browser parses the URL. The [resolver](../computer-networks/services.md) obtains a server IP address for the hostname.
2. The host uses its [routing table](../computer-networks/routing.md) to select a next hop. For Ethernet it may need to resolve the gateway's MAC address.
3. The client establishes a [TCP connection](../computer-networks/transport.md). The TLS exchange establishes a protected channel and lets the browser check the server's identity.
4. The browser sends a GET request with target `/api/branches?id=1`. The server selects the handler for that path.
5. The application parses the ID and runs a parameterized query. The database returns North, count 3, total 1,200.
6. The server sends a status, headers and JSON. On the [practice page](browser.md) JavaScript reads this response and updates the displayed text. Opening the API URL directly instead displays a data response.

A reused connection can skip new connection setup. A server-rendered page can send ready-made HTML. Client-side rendering can fetch JSON and update selected elements after the first page load.

## Important — place additional components

A forward proxy acts on behalf of clients. A reverse proxy receives requests on behalf of services. A load balancer distributes work across available instances. A cache can serve reusable results without repeating the full computation. Replicating a service helps throughput only when a shared bottleneck, such as the database, can sustain the increased demand.

## Original written practice

**Question 1.** A desktop program connects directly to a shared database. A new mobile client needs the same balance rule. Propose an architecture and give one trade-off.

**Model answer.** Put the rule behind a shared application service. Both clients submit requests to the service, which validates them before database access. This centralizes rule changes. The service introduces another component requiring capacity planning and failure handling.

**Question 2.** A DNS lookup takes 15 ms, TCP setup one 30 ms round trip, and TLS setup one further 30 ms round trip. The HTTP exchange to the first byte needs one more round trip plus 5 ms server processing. Estimate the total without overlap.

**Model answer.** 15 + 30 + 30 + 30 + 5 = 110 ms. This estimate excludes response-body transfer, rendering and any additional resources. The handshake costs are exercise assumptions.
