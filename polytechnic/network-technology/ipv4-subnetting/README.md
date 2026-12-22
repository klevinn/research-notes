# Topic 09 – IPv4 Subnetting

## 1. Network Segmentation

Large broadcast domains can generate substantial broadcast traffic.

Subnetting divides a network into smaller logical networks, reducing the size of individual broadcast domains.

## 2. Benefits of Subnetting

The slides identify several reasons for network segmentation:

- Reducing unnecessary broadcast traffic
- Improving network performance
- Supporting security policies between subnets
- Organising devices into logical network segments

## 3. Subnetting Fundamentals

Subnetting divides an existing network address space into smaller subnetworks.

This is achieved by borrowing bits from the host portion of an address.

Borrowing more bits creates more subnets but reduces the number of available host addresses per subnet.

## 4. Subnetting on Octet Boundaries

The slides demonstrate subnetting using prefix lengths that align with octet boundaries.

Examples include dividing `/8` and `/16` networks into smaller networks.

## 5. Subnetting Within an Octet

Subnetting can also occur within an octet.

The subnet mask identifies the network and host bits, including where the division occurs within an octet.

## 6. Subnetting to Meet Requirements

Network design requires considering:

- Number of required subnets
- Number of required hosts per subnet
- Available address space
- Appropriate subnet mask
- Efficient address allocation

## 7. Efficient Address Allocation

The slides introduce the importance of minimising unused host addresses while creating enough subnets to satisfy network requirements.

## Key Takeaways

Subnetting divides networks into smaller broadcast domains. The subnet design must balance the number of subnets against the number of usable host addresses available in each subnet.