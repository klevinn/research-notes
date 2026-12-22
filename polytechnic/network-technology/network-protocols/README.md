# Topic 02 – Network Protocols and Communications

## 1. Communication Rules

Communication between devices requires agreed rules known as protocols.

Protocols define how information is formatted, transmitted, received, and interpreted.

Without common communication rules, devices may be unable to exchange information correctly.

## 2. TCP/IP Protocol Model

The TCP/IP model describes the protocols and functions involved in network communication.

It provides a layered approach to networking, separating responsibilities into distinct groups.

## 3. Layered Models

Layered models divide network communication into smaller functional areas.

Benefits include:

- Separating complex networking functions.
- Allowing different technologies to work together.
- Simplifying troubleshooting.
- Supporting standardisation.

## 4. OSI Reference Model

The OSI model consists of seven layers.

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Handles data formatting, encryption, and compression |
| 5 | Session | Establishes and manages communication sessions |
| 4 | Transport | Provides end-to-end data transport |
| 3 | Network | Handles logical addressing and routing |
| 2 | Data Link | Handles framing and local network delivery |
| 1 | Physical | Transmits bits through the physical medium |

## 5. Data Encapsulation

Encapsulation occurs when data receives additional protocol information as it moves down the network layers.

The slides introduce the concept of Protocol Data Units (PDUs).

The general progression is:

1. Application data
2. Transport segment
3. Network packet
4. Data Link frame
5. Physical bits

At the receiving device, the process is reversed through decapsulation.

## 6. Local and Remote Communication

### Communication Within the Same Network

Devices on the same network can communicate directly using local network addressing.

### Communication With a Remote Network

When the destination is outside the local network, the device forwards traffic to a default gateway.

The default gateway is generally a router interface that provides access to other networks.

## Key Takeaways

Protocols establish communication rules, while layered models organise networking functions. Encapsulation and decapsulation allow information to move through the network stack.