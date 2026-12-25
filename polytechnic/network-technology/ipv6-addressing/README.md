# Topic 07 - IPv6 Addressing

## 1. Why IPv6?

IPv6 was developed to address limitations associated with IPv4, particularly the limited address space.

The slides explain that IPv4 address exhaustion became a major concern as the number of connected devices increased.

## 2. Benefits of IPv6

The topic introduces several IPv6 benefits:

- Much larger address space
- Improved support for modern networking
- Address autoconfiguration
- Mobility support
- Quality of Service considerations
- Privacy extensions

## 3. IPv4 and IPv6 Coexistence

IPv4 and IPv6 coexist during the transition to IPv6.

The slides introduce approaches that allow both protocols to operate during this period.

## 4. IPv6 Address Structure

An IPv6 address is 128 bits long.

It is represented using eight groups of hexadecimal digits called hextets.

Example:

`2001:0DB8:0000:0000:0000:0000:0000:0001`

## 5. Hexadecimal Number System

Hexadecimal is base 16 and uses:

`0-9` and `A-F`

Each hexadecimal digit represents four binary bits.

## 6. IPv6 Address Compression

IPv6 addresses can be shortened using two rules.

### Rule 1: Omit Leading Zeroes

Leading zeroes within a hextet can be removed.

For example:

`2001:0DB8:0000:0001`

can be shortened to:

`2001:DB8:0:1`

### Rule 2: Replace Consecutive Zero Hextets

A consecutive sequence of zero hextets can be replaced with `::`.

This compression can only be used once in an IPv6 address.

Example:

`2001:0DB8:0000:0000:0000:0000:0000:0001`

becomes:

`2001:DB8::1`

## 7. IPv6 Address Types

The slides introduce three address types:

- Unicast: identifies an individual interface.
- Multicast: identifies a group of interfaces.
- Anycast: an address assigned to multiple interfaces, with traffic delivered to an appropriate nearby interface according to routing.

## 8. IPv6 Prefix Length

IPv6 prefix lengths identify the network portion of an address.

They use slash notation, similar to IPv4 CIDR prefixes.

## Key Takeaways

IPv6 uses 128-bit addresses represented in hexadecimal. Address compression makes these longer addresses easier to read and write.