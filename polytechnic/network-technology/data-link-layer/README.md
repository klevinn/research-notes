# Topic 04 - Data Link Layer

## 1. Purpose of the Data Link Layer

The Data Link Layer is responsible for transferring frames between devices on the same local network.

It provides framing and controls access to the transmission medium.

## 2. Data Link Sublayers

The IEEE 802 model divides the Data Link Layer into two sublayers.

### Logical Link Control (LLC)

The LLC sublayer provides communication between higher-layer protocols and the network interface.

### Media Access Control (MAC)

The MAC sublayer controls how devices access the transmission medium and how data is placed into frames.

## 3. Network Topologies

The slides introduce physical and logical topologies.

They also cover common LAN and WAN topologies.

A topology describes how devices and communication links are arranged.

## 4. Duplex Communication

Two communication modes are introduced:

- Half duplex: devices can transmit in both directions, but not simultaneously.
- Full duplex: devices can transmit and receive simultaneously.

## 5. Access Control

Access control methods determine how devices share a communication medium.

The appropriate method depends on the network technology.

## 6. Data Link Frames

A frame is the Protocol Data Unit used at the Data Link Layer.

The slides cover:

- Frame structure
- Frame fields
- Layer 2 addressing
- LAN and WAN frames
- Ethernet encapsulation

## 7. Ethernet and MAC Addresses

Ethernet uses MAC addresses to identify devices on a local network.

A MAC address is 48 bits long and is commonly represented using 12 hexadecimal digits.

Common delivery types include:

- Unicast: communication to one destination.
- Broadcast: communication to all devices within the relevant broadcast domain.
- Multicast: communication to a selected group of devices.

The Ethernet broadcast MAC address is `FF:FF:FF:FF:FF:FF`.

## Key Takeaways

The Data Link Layer provides local frame delivery. Ethernet framing and MAC addressing are central to communication within a LAN.