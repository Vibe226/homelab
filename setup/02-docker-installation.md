# Docker Installation and Configuration

## Objective

Implement a containerized application environment to simplify application deployment, isolation, and maintenance.

## Docker Architecture

Docker Engine manages the application containers, while containerd provides the underlying container runtime functionality.

## Installation

Original installation method: TBD.

## Service Management

```bash
sudo systemctl status docker
sudo systemctl status containerd
sudo systemctl enable docker
```

## Container Management

List running containers:

```bash
sudo docker ps
```

List all containers:

```bash
sudo docker ps -a
```

Inspect container configuration:

```bash
sudo docker inspect CONTAINER_NAME
```

Review application logs:

```bash
sudo docker logs --tail 50 CONTAINER_NAME
```

## Persistent Storage

Application data should be maintained using persistent Docker volumes or bind mounts.

Actual volume locations: TBD.

## Known Issues

Docker startup was previously blocked by a failed CasaOS dependency following a system reboot.

See [Incident 001](../incidents/001-dns-outage.md) for the root cause analysis and resolution.