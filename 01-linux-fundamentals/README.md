# 01 - Linux Fundamentals

## Overview

This section documents practical Linux fundamentals exercises performed in an Ubuntu virtual machine.

The exercises focus on basic command-line operations, system identification, user information, filesystem navigation, and service inspection.

## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash

## Exercises

### 1. User Identification

**Command:**

```bash
whoami
```

**Purpose:**

Displays the username of the currently logged-in user.

**Observation:**

The command was executed successfully in the Ubuntu terminal.

### 2. System Identification

**Command:**

```bash
hostname
```

**Purpose:**

Displays the hostname assigned to the system.

### 3. Filesystem Navigation

**Command:**

```bash
pwd
```

**Purpose:**

Displays the absolute path of the current working directory.

### 4. Network Interface Inspection

**Command:**

```bash
ip addr
```

**Purpose:**

Displays network interfaces and their assigned IP addresses.

### 5. Process and Service Inspection

**Commands:**

```bash
ps aux
```

```bash
systemctl --type=service --state=running
```

**Purpose:**

Inspect running processes and active system services.

## Evidence

Screenshots and command outputs will be stored in:

```text
../evidence/linux/
```

## Key Learning Outcomes

- Basic Linux terminal navigation.
- User and system identification.
- Network interface inspection.
- Process and service inspection.
- Familiarity with the Bash command-line environment.

## Status

In progress.

## Evidence and Screenshots

The following screenshots document the practical exercises performed in the Ubuntu Linux virtual machine.

### 1. User Identification
![whoami](../evidence/linux/01-whoami.png)

### 2. System Identification
![hostname](../evidence/linux/02-hostname.png)

### 3. Filesystem Navigation
![pwd](../evidence/linux/03-pwd.png)

### 4. Network Interface Inspection
![ip addr](../evidence/linux/04-ip-addr.png)

### 5. Process Inspection
![processes](../evidence/linux/05-processes.png)

### 6. Running Services
![running services](../evidence/linux/06-running-services.png)
