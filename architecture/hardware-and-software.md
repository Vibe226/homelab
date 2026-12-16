# Hardware and Software Inventory

## Hardware

| Component | Specification |
|---|---|
| Host machine | Repurposed ASUS VivoBook |
| Processor | TBD |
| RAM | TBD |
| Storage | TBD |
| Network connection | Wi-Fi |
| Device role | Dedicated homelab server |

## Software Stack

| Software | Purpose |
|---|---|
| Ubuntu Linux | Host operating system |
| Docker | Container runtime |
| CasaOS | Application and server management |
| Pi-hole | DNS filtering and network-wide ad blocking |
| Tailscale | Remote network access |
| Uptime Kuma | Service availability monitoring |
| Mealie | Self-hosted recipe management |

## Design Rationale

The homelab utilizes repurposed laptop hardware to minimize infrastructure costs while providing a practical environment for learning Linux administration, networking, containerization, and self-hosting.

## Hardware Limitations

- Limited hardware expansion capabilities.
- Wireless network dependency.
- Single physical host with no hardware redundancy.
- Potential thermal and power management limitations.

## Future Improvements

- Evaluate wired Ethernet connectivity.
- Implement automated backups.
- Evaluate storage and memory expansion.
- Investigate power consumption and system resource utilization.