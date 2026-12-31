# Network SOC Lab — pfSense, Snort and Splunk

The lab integrates a pfSense firewall with the Snort IDS package running on the LAN interface, Splunk Enterprise SIEM and Windows endpoint monitoring with Sysmon.

**[Network SOC Lab — pfSense, Snort and Splunk](https://github.com/BarBie367/network-soc-lab-pfsense-snort-splunk)**
  Virtual SOC lab with pfSense firewall, Snort IDS, Windows 10 endpoint and Splunk SIEM on a dedicated Ubuntu VM. End-to-end detection pipeline working:
  Snort alerts forwarded via syslog to Splunk, with a triage dashboard (alerts over time, recent alerts, top signatures) and MITRE ATT&CK mapping.

# Project Overview
This project builds a virtual Security Operations Center (SOC) environment
for network security monitoring, threat detection and incident investigation.
The lab integrates a pfSense firewall, Snort Intrusion Detection System (IDS), Splunk Enterprise SIEM and Windows endpoint monitoring with Sysmon.
Kali Linux generates controlled security testing scenarios.
The main goal is to simulate the work of a Junior SOC Analyst: collecting security telemetry, detecting suspicious activity, investigating alerts and mapping findings to the MITRE ATT&CK framework.

# Objectives
- Build a virtual network infrastructure with pfSense.
- Configure firewall rules and network segmentation.
- Deploy Snort as a Network Intrusion Detection System.
- Monitor Windows endpoint activity with Sysmon.
- Collect and centralize security logs in Splunk.
- Develop detection queries in Splunk Search Processing Language (SPL).
- Detect and investigate suspicious network and endpoint activity.
- Correlate alerts from multiple security sources.
- Map detected activity to MITRE ATT&CK.
- Document incidents and investigation findings.

# Technologies and Tools
pfSense                    - Firewall, routing and network segmentation
Snort (pfSense package)    - Network Intrusion Detection System
Splunk Enterprise          - SIEM, log analysis and dashboards
Windows 10                 - Monitored endpoint
Sysmon                     - Endpoint telemetry and process monitoring
Kali Linux                 - Controlled attack simulation
VirtualBox                 - Virtualization platform
MITRE ATT&CK               - Attack technique classification

# Lab Architecture
- Kali Linux generates controlled security testing traffic.
- pfSense + Snort package monitors LAN traffic and generates intrusion alerts.
- Windows 10 + Sysmon provides endpoint security telemetry.
- Splunk Enterprise collects, searches and analyzes security events.

Security logs from the lab components are forwarded to Splunk for
centralized monitoring and investigation.

# Detection Scenarios
Scenario       Detection Source     MITRE ATT&CK

Network port scanning               Snort                  T1046 - Network Service Discovery
Failed authentication attempts      Windows Event Logs     T1110 — Brute Force
Suspicious PowerShell execution     Sysmon                 T1059.001 — PowerShell
Suspicious network connections      Snort / Sysmon         Mapped after observation
Firewall activity                   pfSense                Mapped after observation

All scenarios will be performed in an isolated virtual environment.


# Splunk SIEM

Planned functionality:
- Centralized log collection done for pfSense/Snort syslog.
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


### Progress update — 17–19 December 2026

- Installed pfSense CE 2.9.2 in VirtualBox. WAN uses DHCP through
  VirtualBox NAT (`10.0.2.15/24`); LAN is `192.168.1.1/24` on the
  VirtualBox internal network `soc-lab-lan`, with a DHCP pool of
  `192.168.1.100–199`.
- Created and installed the Windows 10 endpoint
  `Windows-Endpoint-SOC-Lab` (4 GB RAM, 2 CPU, 50 GB disk) with a
  single network adapter on `soc-lab-lan`, so all endpoint traffic
  passes through pfSense.
- Completed the pfSense initial setup wizard from the Windows endpoint
  at `https://192.168.1.1`, including the `Europe/Warsaw` time zone.
  "Block RFC1918 Private Networks" is disabled on WAN because the
  pfSense WAN sits behind VirtualBox NAT with a private address.
- Verified connectivity: Windows received `192.168.1.100` from pfSense
  DHCP with gateway `192.168.1.1`, ping to the gateway returned 4/4
  replies with 0% loss, and the lease is visible under
  Status → DHCP Leases.
- Troubleshooting note: the endpoint initially had its adapter set to
  NAT instead of the internal network, so it could not reach the lab
  LAN. Switching Adapter 1 to Internal Network `soc-lab-lan` and
  renewing the DHCP lease (`ipconfig /release`, `ipconfig /renew`)
  fixed it.
- Snapshots taken before the next phase: `pfSense-clean-install`,
  `pfSense-configured-2026-12-19` and `windows-clean-install`.
- Next step: Snort IDS on the LAN segment.

### Progress update — 21 and 29 December 2026

- Installed the Snort package (4.1.11) on pfSense and enabled the free GPLv2 Community and ET Open rule sets.
- Configured Snort on the LAN interface (`SOC Lab LAN IDS`) in IDS mode — alerting only, blocking disabled — with alerts sent to the system log.
- Added a custom ICMP test rule (`sid:1000001`) and validated detection with a controlled ping from the Windows endpoint (`192.168.1.100`): the `SOC LAB ICMP test` alert appeared in the Snort Alerts tab.
- Next step: forward pfSense/Snort logs via syslog to Splunk and build an alert triage dashboard.

### Progress update — 30 December 2026

- Built a dedicated Splunk VM (Ubuntu Server, `192.168.1.10`) on the internal `soc-lab-lan` network and installed Splunk Enterprise.
- Forwarded pfSense system logs (including Snort IDS alerts) via remote syslog (UDP 1514) to Splunk.
- Validated end-to-end detection: a controlled ping from the Windows endpoint (`192.168.1.100`) generated the `SOC LAB ICMP test` alert (SID 1000001), visible in both pfSense and Splunk.
- Next step: alert triage dashboard (alerts over time, top signatures, source/destination).

### Progress update — 31 December 2026

- Built the first Splunk triage dashboard (`SOC Lab Triage`) with two panels: alerts over time (column chart) and recent alerts (table with time, host, source and raw event).
- Validated the dashboard with fresh controlled pings from the Windows endpoint; Snort alerts are visible as peaks on the chart and as individual events for triage.
- Next step: field extraction for signature and source/destination addresses, then a top-signatures panel.
- Added regex field extraction (`sid`, `signature`, `src_ip`, `dst_ip`) and a Top signatures panel to the dashboard.

# Disclaimer
This project is intended for educational purposes and authorized security
testing only. All attack simulations will be performed within an isolated
virtual lab environment. No unauthorized systems or networks will be
targeted.
