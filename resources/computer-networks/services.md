# Internet services and name resolution

[Computer networks and the Internet](README.md) · [Core resources](../README.md)

## Essential — identify the service

The Internet interconnects networks using IP. The Web is one application of that infrastructure. Email, name resolution and time synchronization can work independently of a web browser. An intranet limits services to an organization. An extranet extends selected services to partners.

The following are conventional ports for written exercises. A service can be configured on another port.

| Protocol | Common transport and server port | Purpose |
|---|---|---|
| DNS | UDP or TCP 53 | Resolve names and retrieve records |
| DHCPv4 | UDP 67 server, 68 client | Lease an IPv4 configuration |
| HTTP | TCP 80 | Exchange web requests and responses |
| HTTPS | TCP 443 for HTTP/1.1 and HTTP/2, commonly UDP 443 for HTTP/3 | Carry HTTP over a protected connection |
| SMTP | TCP 25 for relay, 587 for message submission | Transfer or submit outgoing mail |
| IMAP | TCP 143, 993 with implicit TLS | Synchronize mailboxes |
| POP3 | TCP 110, 995 with implicit TLS | Retrieve mail |
| FTP | TCP 21 control | Coordinate file transfer on a separate data connection |
| SSH | TCP 22 | Remote terminal or file transfer through SSH services |
| NTP | UDP 123 | Synchronize clocks |

ICMP operates at the Internet layer and has no TCP or UDP port. A DNS reply can contain several addresses. It does not tell the browser which physical Ethernet port to use.

## Worked trace — get a configuration

During a typical initial DHCPv4 lease exchange, remember DORA.

1. **Discover.** A client without an address looks for configuration servers.
2. **Offer.** A server proposes an address and options.
3. **Request.** The client indicates its selected offer.
4. **Acknowledge.** The server confirms the lease and settings.

The options can include a subnet mask, gateway and DNS resolver. The client can renew its lease. A DHCP relay can connect a local broadcast domain to a server on another network. Static configuration can supply the same basic settings manually.

## Worked trace — look up a name

Suppose an exercise uses `reports.example.org` and a fictional result of 203.0.113.8. Assume empty caches, no aliases and a resolver performing ordinary iterative queries.

```text
Client → Recursive resolver     Find reports.example.org
Resolver → Root server          Referral to .org name servers
Resolver → .org server          Referral to example.org name servers
Resolver → Authoritative server Address answer for reports.example.org
Resolver → Client               Return the answer
```

The client requests a complete answer from its configured recursive resolver. The resolver follows referrals iteratively. An authoritative server supplies data for its zone. A caching resolver can reuse a record while its time to live remains valid. DNS TTL is measured in seconds. An IP packet's TTL limits forwarding through routers.

| Record | Meaning |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another name |
| MX | Mail exchanger for a domain |
| NS | Authoritative name server |
| PTR | Reverse mapping from a reverse-DNS name to a hostname |

**Mail example.** A mail client submits a message to its outgoing server using SMTP. The sending system can use MX records for the destination domain to identify a receiving server. The recipient can later synchronize the mailbox using IMAP. Sending and reading mail are separate operations.

## Original written practice

**Question 1.** A recursive resolver receives a record at 10:00:00 with a TTL of 300 seconds. The authoritative address changes at 10:02:00. What can the resolver return at 10:03:30?

**Model answer.** At 10:03:30, 210 seconds have passed and 90 seconds remain. Under ordinary caching rules the resolver can still return the earlier address. The entry expires at 10:05:00 unless refreshed or removed earlier.

**Question 2.** A host already knows a remote web server's IPv4 address. It needs the MAC address of its local gateway. Which service is involved?

**Model answer.** Use [ARP for the gateway](routing.md). DNS has already served the name-to-IP purpose. DHCP may have supplied the gateway's IP address when the host obtained its lease.

## Further reading

RFC 1034 and RFC 1035 describe DNS concepts and records. RFC 2131 describes DHCPv4.
