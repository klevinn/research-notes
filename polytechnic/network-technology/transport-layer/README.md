# Topic 11 – Transport Layer

## 1. Role of the Transport Layer

The Transport Layer provides communication between applications running on different end devices.

It supports data transfer and identifies the applications involved in communication.

## 2. Transport Layer Protocols

The slides introduce two major transport protocols:

- Transmission Control Protocol (TCP)
- User Datagram Protocol (UDP)

## 3. TCP

TCP is connection-oriented and provides reliable data delivery.

Its features include:

- Connection establishment
- Acknowledgements
- Sequencing
- Retransmission
- Flow control
- Ordered delivery

TCP provides reliability but introduces additional overhead.

## 4. UDP

UDP is connectionless and provides a simpler transport service.

It does not provide the same acknowledgement and retransmission mechanisms as TCP.

Its lower overhead makes it suitable for applications that prioritise low latency or can handle delivery behaviour at the application level.

## 5. Port Numbers

Port numbers identify the application or service associated with network communication.

The slides introduce port-number groups and socket pairs.

A socket pair helps distinguish separate communications between devices.

## 6. TCP Connection Establishment

TCP uses a three-way handshake to establish a connection.

The process consists of:

1. SYN: the client requests a connection.
2. SYN-ACK: the server acknowledges the request and responds.
3. ACK: the client acknowledges the server's response.

## 7. Session Termination

TCP also provides a process for terminating an established communication session.

## 8. Reliability and Flow Control

TCP uses acknowledgements and retransmission to support reliable delivery.

Flow control helps prevent a sender from overwhelming a receiver.

## Key Takeaways

TCP provides reliable, ordered delivery through connection management and control mechanisms. UDP provides a simpler, lower-overhead transport service.