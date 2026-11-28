# Windows Endpoint Security Auditor

**PowerShell-based endpoint security auditing and threat investigation toolkit**

Developed by Giuliano Bagni.

## Overview

Windows Endpoint Security Auditor is a PowerShell-based tool designed to collect and analyze security-related information from Windows computers.

The project aims to support system administrators, cybersecurity professionals and incident response teams in identifying suspicious activities, reviewing endpoint security configurations and collecting information for further investigation.

## Current Features

### Network Security Analysis

- Established TCP connection analysis
- Local and remote IP address identification
- Network port analysis
- Process identification and executable paths
- Listening port enumeration
- Suspicious network activity indicators

### Process Analysis

- Identification of potentially suspicious processes
- Living-off-the-land binary monitoring
- Process ID and executable path collection
- Process command-line inspection

### Microsoft Defender

- Antivirus protection status
- Configured antivirus exclusions
- Threat detection history
- Detection event collection
- Quick antivirus scan

### Endpoint Inventory

- Sysmon service detection
- Installed software inventory
- Software versions and publishers
- Installation dates

### Security Reporting

- Automated text-based security reports
- Hostname and execution timestamp
- Structured security information
- Local report generation

## Requirements

- Windows operating system
- PowerShell
- Administrator privileges
- Microsoft Defender Antivirus for Defender-related checks
- WinRM for optional remote execution

## Usage

Open PowerShell with administrator privileges, navigate to the script directory and execute:

```powershell
.\Check-SecuritySnapshot.ps1
```

The current prototype automatically requests a Microsoft Defender Quick Scan. Review the script before execution.

## Output

The script generates a text-based security report using the following naming convention:

```text
SecuritySnapshot_HOSTNAME_YYYYMMDD_HHMMSS.txt
```

Reports may contain sensitive system information, IP addresses, usernames, executable paths and command-line arguments. Store them securely and do not publish reports containing real endpoint data.

## Planned Features

- Configurable process and software exclusions
- Optional antivirus scanning
- Windows Firewall auditing
- Windows
