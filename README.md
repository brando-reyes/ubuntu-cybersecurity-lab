# Ubuntu Cybersecurity Lab

A hands-on cybersecurity learning project documenting practical exercises performed in an Ubuntu Linux virtual machine using Oracle VirtualBox.

This repository showcases foundational skills in Linux administration, network reconnaissance, firewall inspection, and service enumeration.

## About This Project

The purpose of this lab is to develop practical cybersecurity skills through controlled exercises in a personal virtual environment.

Each module documents the commands used, the results obtained, technical observations, and supporting screenshots.

## Lab Environment

| Component | Description |
|---|---|
| Operating System | Ubuntu Linux |
| Virtualization | Oracle VirtualBox |
| Host Environment | Windows |
| Network Scanning | Nmap |
| Firewall Management | UFW |
| Service Management | systemd |
| Network Inspection | ss |
| Shell | Bash |

## Modules

### 01 – Linux Fundamentals

Basic Linux system administration and command-line operations.

Topics covered:
- User identification.
- Hostname and working directory.
- Network interface inspection.
- Process management.
- Running system services.

[View Module 01](./01-linux-fundamentals/README.md)

### 02 – Network Reconnaissance

Basic network scanning and service identification using Nmap.

Topics covered:
- TCP connect scanning.
- Service version detection.
- UDP port scanning.
- Port state interpretation.

[View Module 02](./02-network-reconnaissance/README.md)

### 03 – Firewall Configuration

Firewall inspection and configuration analysis using UFW.

Topics covered:
- Firewall status verification.
- Default traffic policies.
- Firewall rule inspection.
- Incoming, outgoing, and routed traffic.

[View Module 03](./03-firewall-configuration/README.md)

### 04 – Service Enumeration

Identification and inspection of running services and listening network ports.

Topics covered:
- Running system services.
- Service status inspection.
- TCP and UDP listening sockets.
- Process and port identification.

[View Module 04](./04-service-enumeration/README.md)

## Repository Structure

```text
ubuntu-cybersecurity-lab/
│
├── 01-linux-fundamentals/
│   └── README.md
│
├── 02-network-reconnaissance/
│   └── README.md
│
├── 03-firewall-configuration/
│   └── README.md
│
├── 04-service-enumeration/
│   └── README.md
│
├── docs/
│
├── evidence/
│   ├── linux/
│   ├── nmap/
│   ├── firewall/
│   └── services/
│
└── README.md
```

## Skills Demonstrated

- Linux command-line fundamentals.
- Basic network reconnaissance.
- TCP and UDP port scanning.
- Nmap service detection.
- UFW firewall inspection.
- Linux service enumeration.
- Network socket and process inspection.
- Technical documentation.

## Project Scope

All exercises were performed in a personal virtual lab for educational purposes.

The findings documented in this repository reflect the system configuration observed during the practical exercises.

## Future Improvements

- Expand network reconnaissance exercises.
- Document firewall rule configuration and testing.
- Explore service hardening and security recommendations.
- Introduce basic log analysis.
- Practice additional security monitoring techniques.

## Author

**Brando Reyes Romero**

Computer Science Engineering Student  
Aspiring Junior Cybersecurity Analyst

- GitHub: [brando-reyes](https://github.com/brando-reyes)
- LinkedIn: [brando-reyes](https://www.linkedin.com/in/brando-reyes/)

---

*This project is part of my ongoing cybersecurity learning journey.*