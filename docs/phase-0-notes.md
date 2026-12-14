# Phase 0: Environment Setup (Ubuntu Linux Target)

## Host Machine
- OS: Windows 11 (ASUS)
- Virtualization: Oracle VirtualBox
- Host-only adapter: vboxnet0 (`192.168.56.1/24`)
- SIEM host: Splunk Enterprise installed on Windows host (`http://localhost:8000`)
- GitHub repo: purple-team-detection-pipeline

## Target VM
- Name: SOC-Target-Linux
- OS: Ubuntu Server 26.04.1 LTS (kernel 7.0.0-48-generic x86_64)
- Hostname: `ubuntu`
- Firmware: BIOS (EFI disabled, no TPM)
- RAM: 2048 MB
- CPUs: 2
- Disk: 25 GB VDI, dynamically allocated
- Lab credentials: `ubuntu` / `ubuntu`

## Network
- Adapter 1 (NAT): `enp0s3` — `10.0.2.15/24` (internet access for installs/updates)
- Adapter 2 (Host-only): `enp0s8` — `192.168.56.102/24`
- Host-only gateway/host IP: `192.168.56.1`
- SSH access from host: `ssh ubuntu@192.168.56.102`

## Snapshots
- Clean-Install-Ubuntu: taken after OS install, apt updates, SSH enabled
- Instrumented-Baseline: to be taken after Phase 1 (auditd + Splunk UF confirmed)

## Topology
See `docs/topology.png`:
- [Ubuntu Server VM: SOC-Target-Linux] (auditd + Splunk Universal Forwarder)
- → TCP 9997 over host-only 192.168.56.0/24
- → [Windows 11 Host: Splunk Enterprise + Add-on for Unix and Linux]
- Note: Atomic Red Team Linux atomics run locally on the Ubuntu VM via atomic-operator

## Pivot Reason
Windows 11 target VM hit repeated VirtualBox UEFI/Secure Boot black-screen boot loops.
Replaced target endpoint with Ubuntu Server LTS for stability and native auditd telemetry.
