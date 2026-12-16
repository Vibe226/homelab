# Incident 001 — Homelab DNS Outage

## Incident Summary

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Date | December 2026 |
| Severity | High |
| Affected infrastructure | CasaOS, Docker, Pi-hole |
| Status | Resolved — host recovery verified after reboot |

## Description

Following an Ubuntu system update and reboot, devices using Pi-hole experienced DNS resolution failures despite maintaining network connectivity.

## Initial Symptoms

- Successful connectivity to external IP addresses.
- Failed domain name resolution.
- Docker service inactive.
- Docker startup commands hanging.
- Pi-hole unavailable.

## Diagnostic Process

### Network Connectivity

```bash
ping -c 4 1.1.1.1
ping -c 4 google.com
```

External IP connectivity succeeded, while domain name resolution failed.

### Docker and Container Runtime

```bash
systemctl status docker containerd --no-pager
```

Docker was inactive, while containerd was operational.

### System Resources

```bash
df -h
df -i
sudo dpkg --audit
```

Disk space and inode availability were sufficient. No incomplete package installations were reported.

### Dependency Analysis

```bash
systemctl list-jobs --after --before --no-pager
systemctl show docker -p After -p Before -p Requires -p Wants
```

Docker was waiting for CasaOS Local Storage to initialize.

### Gateway Investigation

```bash
sudo journalctl -u casaos-gateway -b -n 50 --no-pager
```

The logs revealed:

```text
listen tcp :80: bind: address already in use
```

Port inspection identified Apache2 as the conflicting process.

## Root Cause

Apache2 occupied TCP port 80, preventing CasaOS Gateway from starting. Dependent CasaOS services subsequently failed to initialize, blocking Docker startup and making Pi-hole unavailable.

## Failure Chain

```mermaid
graph TD
    A[Apache2 occupies port 80] --> B[CasaOS Gateway fails]
    B --> C[CasaOS dependencies blocked]
    C --> D[Docker cannot start]
    D --> E[Pi-hole unavailable]
    E --> F[DNS resolution failure]
```

## Resolution

```bash
sudo systemctl stop apache2
sudo systemctl reset-failed casaos-gateway
sudo systemctl start casaos-gateway
sudo systemctl start --no-block docker
sudo systemctl disable apache2
```

## Post-Reboot Verification

A controlled reboot was completed on December 13, 2026.

- CasaOS Gateway started automatically.
- Docker started automatically.
- Apache2 remained disabled.
- Pi-hole reported a healthy status.
- All four currently installed containers were running.
- Domain name resolution succeeded.
- Ping testing reported 0% packet loss.

## Preventive Measures

- Disabled unnecessary Apache2 automatic startup.
- Plan to implement independent host DNS resolution.
- Plan to configure service monitoring.
- Perform post-update service verification.

## Lessons Learned

- DNS failure does not necessarily indicate loss of internet connectivity.
- Systemd dependency analysis can identify blocked startup jobs.
- Port conflicts can cause cascading infrastructure failures.
- Diagnostic evidence should be collected before reinstalling software.
- Corrective measures should be verified after rebooting.

## Outstanding Items

- Record client-side DNS verification.
- Determine why Apache2 initially acquired port 80.
- Evaluate DNS redundancy and external monitoring.