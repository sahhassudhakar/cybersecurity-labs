# Networking Fundamentals

## IP Addresses

IP addresses provide logical addressing for
communication between network interfaces.

IPv4 uses 32 bits, while IPv6 uses 128 bits.

Private IPv4 ranges:
- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

## MAC Addresses and ARP

MAC addresses are used for local frame delivery.

ARP resolves IPv4 addresses to MAC addresses
on a local network.

ARP spoofing can enable traffic interception
or disruption.

## Network Devices

- Switch: forwards frames using MAC addresses.
- Router: forwards packets between networks.
- Firewall: controls traffic using security rules.
- IDS: detects suspicious activity.
- IPS: detects and can block suspicious activity.

## Network Services

- DHCP: automatically provides network configuration.
- NAT: translates network addresses.
- DNS: resolves domain names to IP addresses.

## Common Ports

| Port | Service |
|------|---------|
| 21 | FTP |
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP |

## Security Applications

- Identifying exposed network services.
- Investigating suspicious connections.
- Detecting abnormal ARP mappings.
- Understanding network segmentation.
- Analysing firewall rules.