# Phase 0: Environment Setup

## Host machine
- Windows 11 (hostname: ASUS)
- VirtualBox: 7.2.22

## Target VM
- Name: SOC-Target-Win
- OS: Windows 11 Enterprise Evaluation (90-day trial, no product key)
- RAM: 4096 MB
- CPUs: 2
- Disk: 64 GB VDI, dynamically allocated
- Chipset: ICH9
- EFI: Enabled (Win11 requirement)
- TPM: v2.0 (Win11 requirement)

## Network
- Adapter 1: NAT (for installs and updates)
- Adapter 2: Host-only (vboxnet0, 192.168.56.0/24)
- VM host-only IP: 192.168.56.101

## Snapshots
- Clean-Install: taken after OS install + basic updates, before any instrumentation

## Errors encountered
- None
