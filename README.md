 OpenVAS Vulnerability Scan Report
 Scan Type:
Full and Fast Scan

 Summary of Findings
- Critical: 0
- High: 0
- Medium: 1
- Low: 1


 Medium Vulnerability

Name: DCE/RPC and MSRPC Services Enumeration
Port: 135/tcp
CVSS: 5.0

about:
The system exposes DCE/RPC services over port 135, allowing enumeration of services such as LSASS and Spooler.

Risk:
An attacker could gather intelligence about running services and plan further attacks.

Mitigation:
Restrict access to port 135 via firewall rules and disable unnecessary RPC services.

Low Vulnerability

Name: TCP Timestamps Information Disclosure
CVSS: 2.6

about:
The host implements TCP timestamps, allowing estimation of system uptime.

Mitigation:
Disable TCP timestamps in OS configuration if not required.

The scan identified one medium and one low-risk issue were found, both related to information exposure.
Proper firewall configuration can mitigate the medium risk finding.
