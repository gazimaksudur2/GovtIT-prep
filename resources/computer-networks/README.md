# Computer networks and the Internet

[Core resources](../README.md)

Use the same question at each layer. What is delivered, between which endpoints, and which address or identifier is used? A switch selecting a port, a router selecting a next hop and a server selecting a connection solve different problems.

## Study sequence

- [ ] [Network layers, devices and LANs](layers.md) — trace encapsulation and compare forwarding devices.
- [ ] [IPv4 subnetting and VLSM](subnetting.md) — calculate address ranges and allocate several subnet sizes.
- [ ] [Routing, address translation and IPv6](routing.md) — select the most specific route and trace a packet across a router.
- [ ] [TCP, UDP and reliable delivery](transport.md) — trace connection setup, sequence numbers and acknowledgments.
- [ ] [Allocate a branch network, select next hops and trace overlapping segments](branch-network.md).
- [ ] [Internet services and name resolution](services.md) — distinguish address assignment, name resolution and application delivery.

## Quick revision

| Clue in a question | Start with |
|---|---|
| A host sends to a different subnet | Compare masked addresses and identify the gateway |
| Several routes match | Use the longest matching prefix |
| A network is split into smaller networks | Count borrowed bits and enforce aligned boundaries |
| A TCP acknowledgment follows received bytes | Write the next missing byte number |
| A hostname works on a second visit without a new lookup | Check the resolver cache and record lifetime |

Review [transmission delay](../data-communication/delay.md) before window calculations. Continue with the [browser request trace](../web-technologies/architecture.md).

## Further reading

Kurose and Ross, *Computer Networking: A Top-Down Approach*, eighth edition, chapters 2–6 on applications, transport, routing and local networks. The individual lessons identify relevant Internet standards for further study.
