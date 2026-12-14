# Network SOC Lab — pfSense, Snort and Splunk

Network SOC lab with pfSense, Snort, Splunk and Windows/Sysmon for attack
detection, alert triage and MITRE ATT&CK mapping.

# Project Overview
This project builds a virtual Security Operations Center (SOC) environment
for network security monitoring, threat detection and incident investigation.
The lab integrates a pfSense firewall, Snort 3 Intrusion Detection System
(IDS), Splunk Enterprise SIEM and Windows endpoint monitoring with Sysmon.
Kali Linux generates controlled security testing scenarios, while Ubuntu
Server hosts the Snort IDS sensor.
The main goal is to simulate the work of a Junior SOC Analyst: collecting
security telemetry, detecting suspicious activity, investigating alerts and
mapping findings to the MITRE ATT&CK framework.

# Objectives
- Build a virtual network infrastructure with pfSense.
- Configure firewall rules and network segmentation.
- Deploy Snort 3 as a Network Intrusion Detection System.
- Monitor Windows endpoint activity with Sysmon.
- Collect and centralize security logs in Splunk.
- Develop detection queries in Splunk Search Processing Language (SPL).
- Detect and investigate suspicious network and endpoint activity.
- Correlate alerts from multiple security sources.
- Map detected activity to MITRE ATT&CK.
- Document incidents and investigation findings.

# Technologies and Tools
pfSense            - Firewall, routing and network segmentation
Snort 3            - Network Intrusion Detection System
Ubuntu Server      - Snort IDS sensor
Splunk Enterprise  - SIEM, log analysis and dashboards
Windows 10         - Monitored endpoint
Sysmon             - Endpoint telemetry and process monitoring
Kali Linux         - Controlled attack simulation
VirtualBox         - Virtualization platform
MITRE ATT&CK       - Attack technique classification

# Lab Architecture
- Kali Linux generates controlled security testing traffic.
- pfSense provides firewall functionality, routing and network segmentation.
- Ubuntu Server + Snort 3 monitors network traffic and generates intrusion alerts.
- Windows 10 + Sysmon provides endpoint security telemetry.
- Splunk Enterprise collects, searches and analyzes security events.

Security logs from the lab components will be forwarded to Splunk for
centralized monitoring and investigation.

# Detection Scenarios
Scenario       Detection Source     MITRE ATT&CK

Network port scanning               Snort 3                T1046 - Network Service Discovery
Failed authentication attempts      Windows Event Logs     T1110 — Brute Force
Suspicious PowerShell execution     Sysmon                 T1059.001 — PowerShell
Suspicious network connections      Snort / Sysmon         Mapped after observation
Firewall activity                   pfSense                Mapped after observation

All scenarios will be performed in an isolated virtual environment.


# Splunk SIEM

Planned functionality:
- Centralized log collection.
- Security event analysis.
- SPL detection queries.
- Alert investigation.
- Event correlation.
- Security dashboards.
  
Planned dashboards:
- SOC Overview Dashboard.
- Network Threat Monitoring Dashboard.
- Windows Endpoint Monitoring Dashboard.
- Security Alerts and MITRE ATT&CK Dashboard.

  
# SOC Investigation Workflow
Each scenario will follow a structured SOC investigation process:

1. Generate controlled security activity.
2. Collect network and endpoint logs.
3. Identify suspicious events in Splunk.
4. Analyze relevant security alerts.
5. Correlate events from different sources.
6. Determine potential impact and severity.
7. Map relevant activity to MITRE ATT&CK.
8. Document findings and remediation recommendations.

# Project Status
Status: In progress

Implementation will be completed in phases, starting with network
infrastructure and ending with security detection and incident
investigations. Sections marked as planned will be updated with evidence
(screenshots, queries and incident reports) as each phase is completed.

# Disclaimer
This project is intended for educational purposes and authorized security
testing only. All attack simulations will be performed within an isolated
virtual lab environment. No unauthorized systems or networks will be
targeted.
