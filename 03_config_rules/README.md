# Snort 3 Network Intrusion Detection System

## Project Overview

This project implements a network intrusion detection system (IDS) using Snort 3 to monitor and detect network traffic within an isolated virtual network environment.

## System Environment

- Virtualisation platform: Oracle VirtualBox
- Monitoring machine: Ubuntu Server 22.04 LTS
- Testing machine: Kali Linux
- IDS software: Snort 3
- Network type: Host-only network
- Network subnet: 192.168.56.0/24
- Ubuntu IP address: 192.168.56.20
- Kali IP address: 192.168.56.10
- Monitoring interface: enp0s8

## Custom Detection Rules

| SID | Detection Rule |
|---|---|
| 1000001 | ICMP Traffic Detection |
| 1000002 | TCP SYN Traffic Detection |
| 1000003 | HTTP Test URI Detection |

## Project Structure

- snort.lua – Snort configuration file
- local.rules – Custom detection rules
- README.md – Configuration and implementation documentation
- testing_results.md – Testing results and evaluation
- screenshots/ – Testing evidence

## Configuration Validation

```bash
sudo snort -T -c /usr/local/etc/snort/snort.lua
```

## Running Snort

```bash
sudo snort -c /usr/local/etc/snort/snort.lua -i enp0s8 -A alert_fast --daq-batch-size 1 --lua 'alert_fast = { file = false }'
```

## Configuration Improvements

- Reduced the DAQ batch size from 64 to 1 to improve real-time alert responsiveness during testing.
- Explicitly bound TCP port 8080 to the HTTP inspector.
- Configured custom rules for ICMP, TCP SYN and HTTP URI detection.

## Testing Results

All three custom detection rules were successfully validated and tested in real time. All four baseline test cases also passed.

## Limitations

- ICMP and TCP SYN rules generate alerts for legitimate network traffic.
- Snort occasionally experiences delays during shutdown.
- Configuration paths and network interfaces may require adjustment on other machines.

## Conclusion

The project successfully demonstrates the implementation of a Snort-based intrusion detection system capable of monitoring network traffic and generating real-time alerts using custom detection rules within an isolated laboratory environment.
