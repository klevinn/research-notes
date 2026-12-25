# Topic 05 - Network Layer

## 1. Purpose of the Network Layer

The Network Layer is responsible for logical addressing and forwarding packets between networks.

Routers operate at this layer.

## 2. IP Characteristics

The slides identify several characteristics of IP:

- Connectionless
- Best effort
- Media independent

IP does not establish a dedicated connection before sending packets.

It also does not guarantee delivery by itself.

## 3. IP Encapsulation

The Network Layer encapsulates transport-layer data into IP packets.

The IP header contains information used to forward the packet towards its destination.

## 4. IPv4 and IPv6

The topic introduces IPv4 packet structure and IPv6.

IPv4 has limitations, particularly its address-space size.

IPv6 introduces a larger addressing space and a revised packet format.

## 5. Host Routing

A host determines whether a destination is local or remote.

- Local destination: traffic can be sent directly to the destination on the local network.
- Remote destination: traffic is sent to the configured default gateway.

## 6. Routing

Routers examine destination IP addresses and consult routing tables to determine where packets should be forwarded.

The slides introduce:

- Static routing
- Dynamic routing
- Connected routes
- Routing-table information

## 7. Router Forwarding

A router uses its routing table to select an appropriate route for a packet.

The routing process determines the next hop or outgoing interface.

## Key Takeaways

The Network Layer enables communication between different networks through logical addressing and routing. IP provides connectionless, best-effort packet delivery.