# Mealie

## Purpose

Mealie provides self-hosted recipe management and meal planning.

## Deployment

| Property | Value |
|---|---|
| Deployment method | Docker |
| Docker image | ghcr.io/mealie-recipes/mealie |
| Host port | 9925 |
| Container port | 9000 |

## Access

```text
http://SERVER-IP:9925
```

## Configuration

- Database configuration: TBD
- Persistent storage location: TBD
- User authentication configuration: TBD
- Backup location: TBD

## Verification

```bash
sudo docker ps --filter ancestor=ghcr.io/mealie-recipes/mealie:latest
```

Verify that the application dashboard loads and that stored recipes remain accessible.

## Maintenance

- Review application updates.
- Back up application data.
- Verify persistent storage before updating the container.
- Confirm application functionality after system maintenance.