# Network Security

## Network communication

Computer networks connect devices that exchange data. In packet-switched networks, messages are divided into packets or frames and forwarded through intermediate devices such as switches and routers.

A message may pass through multiple network hops before reaching its destination. Each intermediate point can form part of the attack surface.

## Network attacker capabilities

A useful threat model distinguishes:

- **Eavesdropping:** observing communication, threatening confidentiality.
- **Message injection:** inserting unauthorised messages, threatening authenticity and integrity.
- **Modification:** changing messages or routing information, threatening integrity.
- **Blocking or jamming:** preventing legitimate communication, threatening availability.
- **Traffic analysis:** inferring communication patterns or metadata even when message contents are encrypted.

An attacker may have passive or active capabilities. Do not assume that encryption prevents traffic analysis or denial of service.

## Network security controls

Controls depend on the threat model and may include authenticated encryption, secure key establishment, endpoint authentication, secure routing, network segmentation, filtering, monitoring, and resilience against denial-of-service attacks.

Security must be considered end to end. Protecting one network hop does not necessarily protect data across the complete communication path.
