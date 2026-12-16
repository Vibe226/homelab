# Tailscale

## Purpose

Tailscale provides remote networking capabilities for accessing homelab resources through an encrypted private network.

## Deployment

- Deployment method: Docker
- Container name: tailscale
- Docker image: tailscale/tailscale

## Configuration

- Authentication method: TBD
- Authorized devices: Document privately
- Subnet routing: TBD
- Exit node configuration: TBD
- Persistent state storage: TBD

## Verification

```bash
sudo docker ps --filter name=tailscale
sudo docker exec tailscale tailscale status
```

## Troubleshooting

```bash
sudo docker logs --tail 50 tailscale
```

Verify that the container is running and that the expected devices are connected to the private network.

## Security Considerations

- Never publish authentication keys.
- Remove unused authorized devices.
- Review access control policies.
- Avoid exposing unnecessary services to the public internet.

## Future Improvements

- Review access control configuration.
- Document remote access procedures.
- Verify remote connectivity after system reboots.