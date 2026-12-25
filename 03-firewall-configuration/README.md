# 03 – Firewall Configuration

## Overview

This module documents firewall configuration and management using UFW (Uncomplicated Firewall) in an Ubuntu virtual machine.

The objective is to understand how firewall rules control incoming, outgoing, and routed network traffic.

## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Firewall: UFW
- Environment: Personal virtual lab

## Objectives

- Check the firewall status.
- Understand default firewall policies.
- Configure firewall rules.
- Verify firewall configuration.
- Understand basic network traffic filtering.

## Commands and Procedures

### 1. Check Firewall Status

```bash
sudo ufw status verbose
```

Displays the current firewall status and configured policies.

### 2. Inspect Default Policies

```bash
sudo ufw status verbose
```

The output displays the default incoming, outgoing, and routed traffic policies.

### 3. List Firewall Rules

```bash
sudo ufw status numbered
```

Displays configured firewall rules with their corresponding numbers.

## Practical Results

The firewall was verified as active.

The default policies observed in the lab were:

| Traffic Direction | Default Policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |
| Routed | Deny |

## Analysis and Findings

- UFW was active in the Ubuntu virtual machine.
- Incoming connections were denied by default.
- Outgoing connections were allowed.
- Routed traffic was denied by default.
- Firewall status and policies can be inspected using UFW commands.

## Skills Practiced

- Linux firewall management.
- UFW configuration inspection.
- Understanding default traffic policies.
- Basic network security.
- Technical documentation.

## Status

Firewall configuration inspection completed in a controlled virtual lab.

## Evidence

The following screenshots document the UFW firewall inspection performed in the Ubuntu virtual lab.

### 1. Firewall Status and Default Policies

![UFW Status and Policies](../evidence/firewall/01-ufw-status-and-policies.png)

### 2. Firewall Rules

![UFW Rules](../evidence/firewall/02-ufw-rules.png)