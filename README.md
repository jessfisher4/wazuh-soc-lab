# Enterprise SOC Lab

## Project Overview

This project demonstrates the design, deployment, and operation of an enterprise-like security monitoring environment using Wazuh SIEM, Active Directory, and Microsoft Sysmon.

The objective for this project is to develop practical skills in security operations, endpoint monitoring, threat detection, incident investigation, and system administration.

## Technologies Used

| Technology | Purpose |
|---|---|
| Wazuh 4.14.8 | SIEM and endpoint security monitoring |
| Windows Server 2022 | Active Directory and DNS |
| Windows 10 | Monitored Endpoint |
| Ubuntu Server 24.04 LTS | Wazuh infrastructure |
| Microsoft Sysmon | Enhanced endpoint telemetry |
| Oracle VirtualBox | Virtualization |
| PowerShell | Windows administration |
| Bash | Linux administration |

## Lab Architecture

The environment consists of three VMs connected through a dedicated VirtualBox NAT network.

| Hostname | OS | IP Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2022 | 10.10.10.10 | Domain Controller
| WAZUH01 | Ubuntu Server 24.04 | 10.10.10.20 | SIEM Server |
| WIN10-01 | Windows 10 | DHCP | Monitored Endpoint |

- Network: 10.10.10.0/24
- Active Directory domain: falconlab.test
- Gateway: 10.10.10.1

## Implementation Progress

- [x] Configure virtual lab infrastructure
- [x] Deploy Active Directory Domain Services
- [x] Configure DNS and domain users
- [x] Join Windows workstation to the domain
- [x] Deploy Wazuh server, indexer, and dashboard
- [x] Enroll Windows endpoint in Wazuh
- [x] Validate Windows authentication failure detection
- [x] Install and verify Sysmon locally
- [x] Configure Wazuh to collect Sysmon events
- [ ] Validate Sysmon telemetry in Wazuh
- [ ] Develop custom detection rules
- [ ] Map detections to MITRE ATT&CK
- [ ] Conduct simulated incident investigations

## Validated Security Detections

### Windows Failed Authentication

- Windows Event ID: 4625
- Event Channel: Security
- Endpoint: WIN10-01
- Wazuh Alert Level: 5
- Result: Successfully detected

A controlled failed-login attempt was performed on the Windows
endpoint. The resulting security event was successfully collected,
analyzed, and displayed in the Wazuh dashboard.

## Technical Challenges and Solution

During deployment, several technical issues were identified
and resolved:

- Netplan YAML configuration and indentation errors
- Linux logical volume storage limitations
- Wazuh installation and package management failures
- Orphaned processes and network port conflicts
- System recovery using VirtualBox snapshots

These challenges provided practical experience in systematic
troubleshooting and infrastructure recovery.

## Skills Demonstrated

- Security Information and Event Management (SIEM)
- Endpoint security monitoring
- Active Directory administration
- Windows security event analysis
- Linux system administration
- Network configuration
- Infrastructure troubleshooting
- Security detection validation

## Project Status

In progress — expanding endpoint telemetry, detection engineering,
and simulated security incident investigations.

## Disclaimer

All activities are conducted within a controlled personal
laboratory environment for educational purposes.
