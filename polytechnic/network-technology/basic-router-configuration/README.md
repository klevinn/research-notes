# Topic 08 - Basic Router Configuration

## 1. Initial Router Configuration

The slides introduce the basic steps required to configure a Cisco router.

These include:

- Setting the device hostname
- Securing privileged EXEC mode
- Configuring console access
- Configuring remote access
- Encrypting plaintext passwords
- Adding a message-of-the-day banner
- Saving the configuration

## 2. Common Configuration Commands

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `hostname R1` | Set the device hostname |
| `enable secret password` | Configure privileged EXEC authentication |
| `line console 0` | Configure console access |
| `line vty 0 4` | Configure virtual terminal lines |
| `service password encryption` | Encrypt plaintext line passwords in the configuration |
| `banner motd # message #` | Configure a message-of-the-day banner |
| `copy running-config startup-config` | Save the active configuration |

## 3. Configuring Router Interfaces

Interfaces require appropriate IP addressing and activation.

Example commands:

```text
Router(config)# interface g0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
```

Serial interfaces may also require clock-rate configuration when the local interface is the DCE side.

## 4. Verification Commands

The slides introduce commands for checking interface configuration and router status.

Examples include:

```text
show ip interface brief
show running-config
show startup-config
show interfaces
```

These commands help confirm whether interfaces are configured and operational.

## 5. Default Gateway

A default gateway allows a host to communicate with devices outside its local network.

The slides also introduce configuring a default gateway on a switch for management traffic.

## Key Takeaways

Basic router configuration involves securing device access, assigning interface addresses, enabling interfaces, and saving the configuration. Verification is necessary to confirm that the configuration is working.