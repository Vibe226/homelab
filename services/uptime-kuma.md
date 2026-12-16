# Uptime Kuma

## Purpose

Uptime Kuma provides availability monitoring for homelab applications and network services.

## Deployment

| Property | Value |
|---|---|
| Deployment method | Docker |
| Container name | uptimekuma |
| Docker image | louislam/uptime-kuma |
| Host port | 3001 |

## Access

```text
http://SERVER-IP:3001
```

## Proposed Monitoring Configuration

| Service | Monitor Type |
|---|---|
| CasaOS | HTTP |
| Pi-hole dashboard | HTTP |
| Pi-hole DNS | DNS |
| Mealie | HTTP |
| Internet connectivity | Ping |

## Verification

```bash
sudo docker ps --filter name=uptimekuma
sudo docker logs --tail 50 uptimekuma
```

## Notification Configuration

Notification provider: TBD.

## Limitations

Uptime Kuma runs on the same physical server as the monitored applications. A complete host outage may therefore prevent monitoring and alert delivery.

## Future Improvements

- Configure service availability alerts.
- Implement DNS-specific monitoring.
- Investigate external monitoring for host-level outages.