# 02 – Network Reconnaissance

## Overview

This module documents basic network reconnaissance activities performed in a controlled Ubuntu virtual machine using Nmap.

The objective is to identify open and closed ports, recognize network services, and understand the differences between TCP and UDP scanning.

## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Scanning Tool: Nmap 7.98
- Target: Localhost (`127.0.0.1`)
- Scope: Personal virtual lab

All scans were performed against the user's own virtual machine.

## Objectives

- Identify open TCP ports.
- Detect services running on specific ports.
- Understand basic TCP and UDP scanning.
- Interpret Nmap scan results.
- Document network reconnaissance findings.

## Tools and Commands

### 1. TCP Connect Scan

```bash
nmap -sT 127.0.0.1
```

This scan performs a TCP connection attempt to identify accessible ports.

### 2. Service Version Detection

```bash
nmap -sV -p 631,8080,9090 127.0.0.1
```

This command attempts to identify the services and versions associated with the specified ports.

### 3. UDP Scan

```bash
sudo nmap -sU -p 5353 127.0.0.1
```

This scan checks the UDP state of port 5353.

## Practical Results

### TCP Connect Scan

The scan identified the following open TCP ports:

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 631/tcp | Open | IPP |

Nmap also reported 998 closed TCP ports.

### Service Version Detection

The service detection scan returned:

| Port | State | Service / Version |
|---|---|---|
| 631/tcp | Open | IPP – CUPS 2.4 |
| 8080/tcp | Closed | HTTP Proxy (Nmap service label) |
| 9090/tcp | Closed | Zeus Admin (Nmap service label) |

The scan identified CUPS 2.4 on port 631.

Ports 8080 and 9090 were closed. The service names shown for these ports are Nmap database labels and do not confirm that those applications are installed.

### UDP Scan

The UDP scan returned:

| Port | State | Service |
|---|---|---|
| 5353/udp | Closed | Zeroconf |

Port 5353/UDP was reported as closed when scanning localhost.

## Analysis and Findings

The scans provided the following observations:

- SSH was accessible through TCP port 22.
- CUPS was identified on TCP port 631.
- TCP ports 8080 and 9090 were closed.
- UDP port 5353 was reported as closed on the loopback interface.
- Nmap can identify service information in addition to port states.

These results represent the state observed during the scans and may change depending on the system configuration and running services.

## Skills Practiced

- Basic network reconnaissance.
- TCP and UDP port scanning.
- Service identification with Nmap.
- Interpretation of port states.
- Technical documentation of security lab findings.

## Status

**Practical scans completed.**

Results documented using real output from the Ubuntu virtual lab.

## Evidence

The following screenshots document the Nmap scans performed in the Ubuntu virtual lab.

### TCP Connect Scan

![TCP Connect Scan](../evidence/nmap/01-tcp-connect-scan.png)

### Service Version Detection

![Service Version Detection](../evidence/nmap/02-service-version-detection.png)

### UDP Scan

![UDP Scan](../evidence/nmap/03-udp-scan.png)