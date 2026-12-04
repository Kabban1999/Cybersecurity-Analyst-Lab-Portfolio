# Cybersecurity Analyst Lab Portfolio

> **Authorized training only.** This portfolio summarizes CySA+-aligned work performed in isolated academic environments. It emphasizes detection, analysis, remediation, and reporting; it excludes credentials, exploit steps, malware, and unsafe commands.

## Portfolio Overview

This repository demonstrates cybersecurity analyst skills across host hardening, firewall policy, centralized logging, threat intelligence, network and packet analysis, vulnerability management, risk analysis, incident response, threat hunting, and digital forensics.

## Projects and Lab Breakdowns

| Module | Project | Analyst Outcome |
| --- | --- | --- |
| M01 | [ACLs and host-based firewalls](labs/01-acls-firewalls.md) | Applied least-privilege traffic rules and reviewed firewall state. |
| M02 | [Host hardening](labs/02-host-hardening.md) | Strengthened password policy, endpoint protection, and exposed-service controls. |
| M03 | [Log data](labs/03-log-data.md) | Configured rotation, forwarding, and analysis workflows. |
| M04 | [Threat intelligence](labs/04-threat-intelligence.md) | Researched education-sector threats, TTPs, and indicators. |
| M05 | [Network enumeration](labs/05-network-enumeration.md) | Identified authorized network services and documented exposure. |
| M06 | [Packet analysis](labs/06-packet-analysis.md) | Interpreted TCP sessions and packet-capture evidence. |
| M07 | [Web and vulnerability scanning](labs/07-vulnerability-scanning.md) | Assessed web and host findings, CVSS, and remediation priorities. |
| M08 | [Quantitative risk assessment](labs/08-risk-assessment.md) | Applied ALE, SLE, ARO, and cost-justification concepts. |
| M11 | [Incident response](labs/11-incident-response.md) | Collected evidence and planned response to a credential-access incident. |
| M12 | [Bash log analysis](labs/12-bash-log-analysis.md) | Used scripting concepts to identify abnormal web-log activity. |
| M13 | [Containment, eradication, recovery](labs/13-containment-recovery.md) | Built recovery approaches for multiple incident scenarios. |
| M14 | [Incident severity and reporting](labs/14-incident-reporting.md) | Classified an incident, communicated impact, and updated the IR report. |
| M15 | [Digital forensic analysis](labs/15-digital-forensics.md) | Recovered artifacts and analyzed disk-image evidence. |

## High-Level Analyst Workflow

1. Confirm authorization, scope, affected assets, and evidence-handling requirements.
2. Collect telemetry or artifacts using least-invasive, repeatable methods.
3. Analyze for indicators, anomalies, root cause, and business impact.
4. Prioritize remediation based on risk, validate recovery, and document outcomes.
5. Communicate findings in language appropriate for technical and business stakeholders.

## Detailed Case Studies

### Firewall and Host Hardening

I configured and reviewed host-based firewall controls, distinguishing stateful versus stateless behavior and applying a least-privilege approach to TCP, UDP, and ICMP traffic. I also reviewed password policies, operating-system updates, endpoint protection, and unnecessary service exposure. The key outcome was understanding how small control decisions combine to reduce attack surface.

### Logging and Threat Intelligence

I worked with log rotation, syslog forwarding, Windows Event Viewer, and command-line log analysis to make security events searchable and usable. I also researched education-sector threats using public intelligence sources, relating threat actors, TTPs, and indicators to practical controls such as patching, MFA, phishing awareness, and monitoring.

### Network and Web Analysis

I performed authorized service discovery and packet analysis, documenting open services and interpreting a TCP three-way handshake. I used web and vulnerability-scanning results to identify risk, understand CVSS severity, distinguish findings from false positives, and recommend remediation based on business impact.

### Incident Response and Forensics

I practiced evidence collection, incident classification, containment, eradication, recovery planning, and stakeholder communications. Forensic work included disk-image review, deleted-file recovery, timeline analysis, and examination of potential hidden data. The work reinforced preserving evidence, documenting actions, and validating remediation before returning systems to service.

### Threat Hunting and Automation

I used log-analysis and scripting concepts to hunt for suspicious execution, web-log patterns, persistence indicators, and cloud-configuration risks. I also developed dashboards and reporting approaches that turn recurring searches into repeatable detection and triage workflows.

## Public-Safe Sharing Standard

Original academic evidence, raw scan data, credentials, IP addresses, malware artifacts, and detailed attack instructions remain private. This public repository is designed to show my analysis process and outcomes without creating unnecessary risk.

## Author

Kwesi Abban
IT Support Specialist | Cybersecurity Analyst Learner
