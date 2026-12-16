# Ubuntu Installation and Configuration

## Objective

Repurpose an existing ASUS VivoBook laptop as a dedicated Linux homelab server.

## Operating System Selection

Ubuntu was selected as the host operating system because of its package management ecosystem, community support, and compatibility with Docker and self-hosted applications.

## Installation Procedure

Document the original installation process:

1. Obtain the Ubuntu installation image.
2. Create bootable installation media.
3. Boot the laptop from the installation media.
4. Install Ubuntu.
5. Configure the local user account.
6. Connect the server to the local network.

## System Maintenance

Standard package maintenance commands:

```bash
sudo apt update
sudo apt upgrade
```

## System Verification

```bash
lsb_release -a
uname -r
hostnamectl
ip -br addr
df -h
free -h
```

## Additional Configuration

- Network configuration: TBD
- SSH configuration: TBD
- Laptop lid and power management: TBD
- Static IP or DHCP reservation: TBD
- Firewall configuration: TBD

## Documentation Notes

This document is a retrospective record of the initial deployment. Original installation settings should be verified against the current system.