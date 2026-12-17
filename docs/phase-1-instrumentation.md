# Phase 1 — Instrument the Target

## Architecture
- Target: Ubuntu Server LTS VM at 192.168.56.102 (host-only network)
- SIEM: Splunk Enterprise on Windows 11 host, receiving port 9997
- Telemetry: auditd (execve, shadow changes) + auth.log + syslog
- Forwarder: Splunk Universal Forwarder 10.6.2.5 (amd64)

## Verified
- `index=main sourcetype=linux:audit` returns live events
- `ls -la /etc/shadow` generates `key=shadow_changes` events
- Forwarder log shows `Connected to idx=192.168.56.1:9997`

## Snapshots
- `Clean-Install` — fresh Ubuntu, no tools
- `Instrumented-Baseline` — auditd + forwarder configured, logs flowing
