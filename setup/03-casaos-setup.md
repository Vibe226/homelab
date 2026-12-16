# CasaOS Setup

## Objective

Provide a centralized web interface for managing self-hosted applications and homelab resources.

## Installation

Original installation method: TBD.

## Access

The CasaOS dashboard is available on TCP port 80.

```text
http://SERVER-IP
```

## Core Services

- casaos-gateway
- casaos-message-bus
- casaos-user-service
- casaos-local-storage
- casaos-app-management
- casaos

## Service Verification

```bash
systemctl status casaos-gateway --no-pager
systemctl list-units 'casaos*'
```

## Troubleshooting

Inspect gateway logs:

```bash
sudo journalctl -u casaos-gateway -b --no-pager
```

Check port 80 availability:

```bash
sudo ss -ltnp 'sport = :80'
```

## Known Issues

Apache2 previously occupied TCP port 80, preventing CasaOS Gateway from initializing.

The conflict was resolved by stopping Apache2 and disabling its automatic startup.

See [Incident 001](../incidents/001-dns-outage.md) for additional details.