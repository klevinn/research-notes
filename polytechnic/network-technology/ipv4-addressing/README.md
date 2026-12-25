# Topic 06A - IPv4 Addressing I

## 1. IPv4 Address Structure

An IPv4 address is a 32-bit address divided into four 8-bit sections called octets.

It is commonly represented in dotted-decimal notation.

Example:

`192.168.10.1`

Each octet can represent a decimal value from 0 to 255.

## 2. Binary Number System

Computers represent binary values using two digits:

- 0
- 1

The eight bit positions in an octet represent:

| Bit Position | Decimal Value |
|---|---:|
| 1 | 128 |
| 2 | 64 |
| 3 | 32 |
| 4 | 16 |
| 5 | 8 |
| 6 | 4 |
| 7 | 2 |
| 8 | 1 |

To convert binary to decimal, add the values of the positions containing a 1.

## 3. Converting IPv4 Addresses

Each decimal octet can be converted into an 8-bit binary number.

The process can also be reversed to convert binary octets into decimal values.

## 4. Network and Host Portions

An IPv4 address contains:

- Network portion: identifies the network.
- Host portion: identifies a device within that network.

The subnet mask determines where the network portion ends and the host portion begins.

## 5. Subnet Masks

A subnet mask is a 32-bit value used to distinguish network bits from host bits.

In binary, the network portion consists of 1s, followed by 0s for the host portion.

Example:

`255.255.255.0`

This is also represented as `/24`.

## 6. Network, Host, and Broadcast Addresses

The slides introduce three important address types:

- Network address: identifies the network.
- Host address: identifies a device within the network.
- Broadcast address: identifies all hosts within the relevant IPv4 network.

## 7. Address Assignment

IPv4 addresses can be assigned:

- Statically, through manual configuration.
- Dynamically, through an addressing service such as DHCP.

## Key Takeaways

IPv4 addressing uses 32-bit addresses. Understanding binary conversion and subnet masks is essential for identifying network and host portions.

## Topic 06B - IPv4 Addressing II

## 1. Subnet Masks and Prefix Lengths

A subnet mask determines how many bits are used for the network portion of an IPv4 address.

Prefix notation represents this using a slash followed by the number of network bits.

Examples:

| Prefix | Subnet Mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |

## 2. Network and Host Portions

The subnet mask separates the network portion from the host portion.

For example, an address using a `/24` prefix has:

- 24 network bits
- 8 host bits

## 3. Unicast, Broadcast, and Multicast

### Unicast

A packet is sent from one source to one destination.

### Broadcast

A packet is sent to all devices within the relevant broadcast domain.

### Multicast

A packet is sent to a selected group of devices.

## 4. Public and Private IPv4 Addresses

Public IPv4 addresses are globally routable on the Internet.

The slides identify three private IPv4 ranges:

| Private Range | CIDR |
|---|---|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

Private addresses are not directly routable across the public Internet.

## 5. Special-Use Addresses

The topic introduces special-use IPv4 addresses and their purposes.

These include addresses reserved for particular networking functions rather than ordinary public host assignment.

## 6. Classful and Classless Addressing

The slides introduce legacy classful addressing and classless IPv4 addressing.

Classless addressing uses prefix lengths to define network boundaries rather than relying on fixed address classes.

## Key Takeaways

IPv4 addressing involves understanding prefix lengths, address types, and public versus private address spaces. Classless addressing provides more flexible network allocation.