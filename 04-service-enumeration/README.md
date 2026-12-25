# 04 – Service Enumeration

## Overview

This module documents service enumeration activities performed in an Ubuntu virtual machine.

The objective is to identify running system services, inspect individual service status, and determine which network ports are listening and which processes are associated with them.

## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Service Manager: systemd
- Network Inspection Tool: ss
- Environment: Personal virtual lab

## Objectives

- Identify running system services.
- Inspect the status of individual services.
- Identify listening TCP and UDP ports.
- Associate network ports with running processes.
- Understand local and network listening addresses.

## Tools and Commands

### 1. List Running Services

```bash
systemctl --type=service --state=running
```

Lists system services that are currently running.

### 2. Inspect CUPS Service

```bash
systemctl status cups --no-pager
```

Displays the status, process information, and startup configuration of the CUPS service.

### 3. Identify Listening Ports and Processes

```bash
sudo ss -tulpn
```

Displays listening TCP and UDP sockets, local addresses, ports, and associated processes.

## Practical Results

### Running Services

The system reported 28 running services.

Some relevant services identified include:

| Service | Description |
|---|---|
| ssh.service | OpenSSH server |
| cups.service | Printing service |
| cron.service | Scheduled task management |
| rsyslog.service | System logging |
| NetworkManager.service | Network connection management |
| systemd-resolved.service | DNS resolution |
| unattended-upgrades.service | Automatic security updates |

### CUPS Service Status

The inspection of CUPS returned the following results:

- Service: `cups.service`
- State: `active (running)`
- Startup configuration: `enabled`
- Main process: `cupsd`
- Process ID: `1593`

The service was running successfully during the inspection.

### Listening Ports and Processes

The `ss` command identified the following listening ports:

| Port | Protocol | Process | Listening Address |
|---|---|---|---|
| 22 | TCP | sshd | 0.0.0.0 and :: |
| 631 | TCP | cupsd | 127.0.0.1 and ::1 |
| 53 | TCP/UDP | systemd-resolved | 127.0.0.53 and 127.0.0.54 |
| 323 | UDP | chronyd | 127.0.0.1 and ::1 |

### Analysis and Findings

- Multiple system services were active during the inspection.
- SSH was listening on all IPv4 and IPv6 interfaces.
- CUPS was listening only on loopback addresses.
- The DNS resolver was listening on local addresses.
- Chrony was using UDP port 323 on local addresses.
- The `ss` command helped associate listening ports with their corresponding processes.

These findings represent the system configuration observed during the lab session.

## Skills Practiced

- Linux service enumeration.
- systemd service inspection.
- TCP and UDP socket inspection.
- Process identification.
- Network listening address analysis.
- Technical documentation.

## Evidence

The following screenshots document the service enumeration activities performed in the Ubuntu virtual lab.

### 1. Running Services

![Running Services](../evidence/services/01-running-services.png)

### 2. CUPS Service Status

![CUPS Service Status](../evidence/services/02-cups-service-status.png)

### 3. Listening Ports and Processes

![Listening Ports and Processes](../evidence/services/03-listening-ports-and-processes.png)

## Status

**Service enumeration completed.**

All documented commands were executed in the Ubuntu virtual lab, and the findings are based on the actual command output.
