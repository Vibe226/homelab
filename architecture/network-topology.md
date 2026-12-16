# Network Topology

## Overview

The homelab operates within a residential local area network. An Ubuntu-based server hosts containerized applications and provides DNS filtering through Pi-hole.

## Logical Architecture

```mermaid
graph TD
    Internet --> Router
    Router --> Clients[Client Devices]
    Router --> Host[Ubuntu Homelab Server]
    Host --> CasaOS
    Host --> Docker
    Docker --> PiHole[Pi-hole]
    Docker --> Tailscale
    Docker --> UptimeKuma[Uptime Kuma]
    Docker --> Mealie
    Clients -. DNS Requests .-> PiHole
    PiHole --> Upstream[Upstream DNS Resolver]
```

## Service Port Assignments

| Service | Host Port | Protocol |
|---|---|---|
| CasaOS | 80 | TCP |
| Pi-hole DNS | 53 | TCP/UDP |
| Pi-hole Web Interface | 8080 | TCP |
| Pi-hole HTTPS | 8443 | TCP |
| Uptime Kuma | 3001 | TCP |
| Mealie | 9925 | TCP |

## DNS Architecture

Client devices configured to use Pi-hole send DNS queries to the homelab server. Pi-hole evaluates these requests against its filtering rules and forwards eligible unresolved queries to an upstream DNS resolver.

## Remote Access

Tailscale is deployed as a container to provide remote networking capabilities.

## Network Limitations

Pi-hole currently represents a potential single point of failure for devices that depend exclusively on it for DNS resolution.

## Security Considerations

- Avoid unnecessary public port exposure.
- Protect administrative interfaces.
- Maintain current software versions.
- Do not publish private credentials or sensitive network identifiers.