# 🛡️ SOC Automated Home Lab — MITRE ATT&CK Mapped Detection & Response

A fully automated Security Operations Center (SOC) pipeline built on top of a home lab environment. This project takes raw endpoint alerts and turns them into enriched, MITRE ATT&CK-mapped cases with zero manual triage — Wazuh detects, Shuffle (SOAR) enriches and orchestrates, TheHive manages the case, and the SOC analyst gets notified by email with everything needed to make a decision.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Simulated Attack Path (MITRE ATT&CK)](#simulated-attack-path-mitre-attck)
- [Automation Workflow (Shuffle)](#automation-workflow-shuffle)
- [Environment / Machines](#environment--machines)
- [How It Works — Step by Step](#how-it-works--step-by-step)
- [Tools & Technologies](#tools--technologies)
- [Screenshots](#screenshots)

---

## Overview

Most home SOC labs stop at "Wazuh fires an alert." This project goes a step further and closes the loop with automation:

- **Detect** — Wazuh Manager collects telemetry from an endpoint agent and generates alerts based on custom and built-in rules.
- **Orchestrate** — Alerts are forwarded via webhook to Shuffle, a SOAR (Security Orchestration, Automation and Response) platform, which drives the rest of the workflow.
- **Enrich** — Shuffle extracts the IOCs (IPs, hashes, domains) from the alert and queries the VirusTotal API for threat intelligence context.
- **Map** — The alert stages are correlated against MITRE ATT&CK tactics and techniques so the analyst immediately knows *what stage of an attack* they're looking at.
- **Case Management** — Shuffle automatically creates a case in TheHive, populated with the alert details and VirusTotal enrichment findings.
- **Notify** — The SOC analyst receives an email with the full alert context, enrichment results, and ATT&CK mapping — no need to manually pivot between tools.
- **Respond** — The analyst can trigger a response action back to the affected endpoint directly from their workstation.

The goal was to simulate how a real SOC reduces alert fatigue and mean-time-to-respond (MTTR) by letting automation handle triage and enrichment, so the analyst only steps in to make the actual response decision.

---

## Lab Architecture

![Automation Architecture Diagram](architecture/automation-architecture-diagram.png)

The environment is split across two zones:

- **Home Lab** — the Windows 10 client running the Wazuh agent (the monitored endpoint) and the SOC Analyst Workstation, both sitting behind a home router.
- **Cloud Services / SaaS** — the Wazuh Manager, Shuffle (SOAR), and TheHive (case management), which handle alert processing, enrichment, and orchestration.

Numbered data flow:

1. **Send Events** — The Windows 10 client's Wazuh agent forwards endpoint telemetry through the router.
2. **Receive Events** — The Wazuh Manager receives and processes the events, applying detection rules.
3. **Send Alerts** — Matching alerts are pushed from Wazuh Manager to Shuffle via a webhook.
4. **Enrich IOCs** — Shuffle extracts indicators from the alert and queries VirusTotal for reputation/threat intel data.
5. **Send Alerts** — Shuffle creates a fully populated case/alert in TheHive.
6. **Send Email** — Shuffle emails the SOC analyst with the alert context and enrichment findings.
7. **Receive Email** — The SOC Analyst Workstation receives the notification.
8. **Send / Perform Response Action** — The analyst triggers a response action from their workstation, which is routed back to the Windows 10 client.

---

## Simulated Attack Path (MITRE ATT&CK)

![MITRE ATT&CK Attack Path](attack-chain/mitre-attack-path.png)

To generate realistic alerts for the pipeline to detect and enrich, a full attack chain was simulated against the monitored endpoint, moving through the following MITRE ATT&CK tactics:

| Stage | Tactic |
|---|---|
| 1 | **Reconnaissance** — Initial information gathering against the target |
| 2 | **Initial Access** — Gaining a foothold on the endpoint |
| 3 | **Lateral Movement** — Pivoting to other reachable systems |
| 4 | **Privilege Escalation** — Elevating from standard user to higher privileges |
| 5 | **Data Exfiltration** — Simulated staging/exfil of files |
| 6 | **Persistence** — Establishing a way to maintain access |
| 7 | **Defense Evasion** — Attempting to blind or disable detection |

Each stage generates telemetry that Wazuh picks up, which is what feeds alerts #1–8 of the automation workflow above. Mapping alerts back to these tactics is what lets the analyst immediately understand where in the kill chain a given alert sits, instead of just seeing a raw log line.

---

## Automation Workflow (Shuffle)

![Shuffle Workflow Builder](shuffle-automation/shuffle-workflow-builder.png)

The core orchestration logic lives in Shuffle, built as a three-stage workflow:

1. **Wazuh Webhook** — Trigger node that receives the incoming alert payload from the Wazuh Manager.
2. **VirusTotal Enrichment** — Queries the VirusTotal API to enrich the IOC(s) extracted from the Wazuh alert.
3. **Create TheHive Alert** — Creates an alert/case in TheHive, populated with the original Wazuh alert details plus the VirusTotal enrichment results, and sends the email notification to the SOC analyst.

**External setup required for this workflow to run:**

1. In Wazuh Manager, add an `<integration>` block in `/var/ossec/etc/ossec.conf` specifying the Shuffle webhook URL, alert level, and rule filters to forward alerts to Shuffle.
2. Generate an API key in VirusTotal for threat intelligence enrichment.
3. Create an API key and user profile in TheHive with permissions to create alerts/cases.
4. Configure SMTP credentials (or an email service API) so Shuffle can send alert notification emails to the SOC analyst.

---

## Environment / Machines

| Machine | Role | OS | Location | IP Address |
|---|---|---|---|---|
| soc-win10-endpoint | Monitored Endpoint (Wazuh Agent) | Windows 10 | Home Lab | 192.168.1.50 |
| soc-analyst-workstation | SOC Analyst Workstation | Windows 10 | Home Lab | 192.168.1.60 |
| home-router | Home Lab Gateway / NAT | — | Home Lab | 192.168.1.1 |
| wazuh-manager | Wazuh Manager (SIEM) | Ubuntu 22.04 LTS | Cloud VPS | 203.0.113.10 |
| thehive-server | TheHive Case Management | Ubuntu 22.04 LTS | Cloud VPS | 203.0.113.20 |
| shuffle-soar | Shuffle SOAR (Cloud) | SaaS | Shuffle Cloud | shuffle.cloud (SaaS, no fixed IP) |

> Wazuh Manager and TheHive are hosted on cloud VPS instances so they're reachable from the endpoint agent regardless of the home network's dynamic public IP, while Shuffle runs on Shuffle's managed cloud offering. The Windows 10 endpoint and analyst workstation sit on the home lab's private subnet behind the router.

---

## How It Works — Step by Step

1. The attack chain above is executed against the Windows 10 endpoint, generating Sysmon/Windows event telemetry.
2. The Wazuh agent ships that telemetry to the Wazuh Manager, which evaluates it against detection rules.
3. A matching alert triggers Wazuh's integration block, which POSTs the alert to Shuffle's webhook trigger.
4. Shuffle's workflow parses the alert, pulls out any IOCs (file hashes, IPs, domains), and queries VirusTotal for reputation data.
5. Shuffle uses the enriched data (plus the original alert) to create a populated case in TheHive for tracking and investigation.
6. Shuffle sends an email to the SOC analyst summarizing the alert, the ATT&CK stage it maps to, and the VirusTotal findings.
7. The analyst reviews the case in TheHive and, if needed, triggers a response action (e.g. isolate host, kill process) which is routed back down to the Windows 10 endpoint.

---

## Tools & Technologies

| Category | Tool |
|---|---|
| SIEM / Detection | Wazuh |
| SOAR / Orchestration | Shuffle (Cloud) |
| Threat Intelligence | VirusTotal API |
| Case Management | TheHive |
| Notification | SMTP / Email |
| Detection Framework | MITRE ATT&CK |
| Endpoint OS | Windows 10 |
| Server OS | Ubuntu 22.04 LTS |

---

## Screenshots

| Screenshot | Description |
|---|---|
| [Automation Architecture Diagram](architecture/automation-architecture-diagram.png) | End-to-end data flow across the home lab and cloud services |
| [MITRE ATT&CK Attack Path](attack-chain/mitre-attack-path.png) | The simulated attack chain used to generate alerts, mapped to ATT&CK tactics |
| [Shuffle Workflow Builder](shuffle-automation/shuffle-workflow-builder.png) | The three-stage Shuffle workflow: Wazuh webhook → VirusTotal enrichment → TheHive alert creation |
