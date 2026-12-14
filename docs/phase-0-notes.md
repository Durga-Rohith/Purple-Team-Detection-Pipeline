# Phase 0: Environment Setup (Linux Target)

## Host machine
- Windows 11 host (ASUS)
- VirtualBox Manager installed
- Splunk Enterprise will run on this Windows host
- Host-only network: vboxnet0 (192.168.56.0/24)

## Target VM
- Name: SOC-Target-Linux
- OS: Ubuntu Server 24.04 LTS (or 22.04 LTS)
- Firmware: BIOS (EFI disabled, no TPM required)
- RAM: 2048 MB (adjust to 4096 MB if host RAM allows)
- CPUs: 2
- Disk: 25 GB VDI, dynamically allocated

## Network
- Adapter 1: NAT (for installer downloads and updates)
- Adapter 2: Host-only Adapter (vboxnet0)
- VM host-only IP: 192.168.56.xxx (filled in after `ip a`)

## Snapshots
- Clean-Install-Ubuntu: after OS install and updates
- Instrumented-Baseline: after auditd + Splunk UF configured (Phase 1)

## Pivot reason
Windows 11 VM hit VirtualBox UEFI/Secure Boot black-screen boot loops.
Replaced target endpoint with Ubuntu Server LTS for stability and native
auditd telemetry.
