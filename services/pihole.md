# Pi-hole

## Purpose

Pi-hole provides DNS-based advertisement and domain filtering for devices on the home network.

## Deployment

| Property | Value |
|---|---|
| Deployment method | Docker |
| Container name | pihole |
| Docker image | pihole/pihole |
| DNS port | 53 TCP/UDP |
| Web interface port | 8080 TCP |
| HTTPS port | 8443 TCP |

## Administration

The administrative dashboard is available at:

```text
http://SERVER-IP:8080/admin/
```

## DNS Configuration

- Upstream DNS provider: TBD
- Client DNS configuration method: TBD
- Blocklists: TBD
- Local DNS records: TBD
- Persistent storage location: TBD

## Verification

Check container status:

```bash
sudo docker ps --filter name=pihole
```

Test DNS resolution:

```bash
nslookup google.com SERVER-IP
```

Inspect container logs:

```bash
sudo docker logs --tail 50 pihole
```

## Troubleshooting

If client devices maintain network connectivity but cannot load websites:

1. Verify connectivity to an external IP address.
2. Test DNS resolution.
3. Check Docker service status.
4. Check Pi-hole container health.
5. Verify port 53 availability.
6. Review upstream DNS configuration.

## Known Incidents

- [Incident 001 — DNS Outage](../incidents/001-dns-outage.md)

## Future Improvements

- Implement DNS availability monitoring.
- Back up Pi-hole configuration.
- Evaluate DNS redundancy.
- Configure independent DNS resolution for the host operating system.