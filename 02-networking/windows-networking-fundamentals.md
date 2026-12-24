# Windows Networking Commands

| Command | Purpose |
|---------|---------|
| ipconfig | View network configuration |
| ipconfig /all | View detailed adapter information |
| getmac | Display MAC addresses |
| arp -a | Inspect the ARP cache |
| ping 127.0.0.1 | Test the local IP stack |
| ping 8.8.8.8 | Test ICMP reachability |
| route print -4 | Inspect IPv4 routing table |
| netstat -ano | Inspect connections and process IDs |
| netsh advfirewall show allprofiles | Inspect firewall profiles |

## Practical Observations

- Network adapters have logical and physical addresses.
- The ARP cache stores IPv4-to-MAC mappings.
- The default gateway provides access to other networks.

## Privacy and Ethics

All exercises are performed on my own device
or authorised training environments.

Personal network addresses and sensitive
information are excluded from this repository.