# Lab 22 — Splunk Setup & Log Ingestion

## Executive Summary

This lab documents the installation and configuration of Splunk Enterprise 10.2.2 on Kali Linux as a secondary SIEM platform alongside the existing Elastic SIEM deployment. Splunk was configured to monitor `/var/log/auth.log`, ingest 180 authentication events, and successfully indexed 76 SSH brute force events generated during previous labs. This establishes the foundation for Splunk-based detection rules, alerting, and threat hunting in Labs 23–25.

---

## Incident Ticket (ServiceNow Simulation)

| Field | Details |
|---|---|
| **Incident ID** | INC-0022 |
| **Date/Time** | April 27, 2026 |
| **Performed By** | SOC Analyst — RouteToRoot |
| **Severity** | Informational |
| **Category** | SIEM Configuration |
| **Subcategory** | Log Ingestion |
| **Short Description** | Splunk Enterprise installed and configured on Kali Linux |
| **Detailed Description** | Splunk Enterprise 10.2.2 was downloaded, installed via .deb package, and started on Kali Linux. A file monitor input was configured to continuously ingest `/var/log/auth.log`. 180 events were indexed including 76 SSH brute force events from previous lab simulations. |
| **Status** | Closed |

---

## Lab Objectives

- Install Splunk Enterprise 10.2.2 on Kali Linux
- Configure Splunk to monitor `/var/log/auth.log`
- Verify log ingestion with a baseline search
- Confirm SSH brute force events are present in the index

---

## Environment Overview

| Component | Details |
|---|---|
| Host OS | Windows |
| VM | Kali Linux (VMware Workstation) |
| Splunk Version | Enterprise 10.2.2 |
| Splunk URL | http://localhost:8000 |
| Log Source | /var/log/auth.log |
| Source Type | linux_auth |
| Index | default |
| Host | kali |

---

## Setup Workflow

### Step 1 — Download Splunk Enterprise

Downloaded Splunk Enterprise 10.2.2 .deb package from splunk.com using wget:

```bash
wget -O splunk-10.2.2-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/10.2.2/linux/splunk-10.2.2-80b90d638de6-linux-amd64.deb"
```

### Step 2 — Install Splunk

```bash
sudo dpkg -i splunk-10.2.2-80b90d638de6-linux-amd64.deb
```

### Step 3 — Start Splunk and create admin account

```bash
sudo /opt/splunk/bin/splunk start --accept-license --run-as-root
```

- Admin username: kali
- Password: set during first launch

### Step 4 — Access Splunk web interface

Navigated to `http://localhost:8000` in browser on Kali VM.

### Step 5 — Configure log ingestion

- Settings → Add Data → Monitor → Files & Directories
- Source: `/var/log/auth.log`
- Source Type: `linux_auth` (custom)
- Host: `kali`
- Index: `default`
- Continuously Monitor: Yes

### Step 6 — Verify ingestion

Ran baseline search:

Result: **180 events** indexed

### Step 7 — Confirm SSH brute force events

Result: **76 events** — all SSH brute force attempts from Labs 13 and 21 confirmed present

---

## Evidence

| File | Description |
|---|---|
| `splunk-setup-complete.png` | Splunk Enterprise dashboard after successful login |
| `splunk-auth-log-ingestion.png` | Search results showing 180 events from /var/log/auth.log |
| `splunk-ssh-events.png` | Search results showing 76 invalid_user SSH events |

![Splunk Setup Complete](splunk-setup-complete.png)
![Auth Log Ingestion](splunk-auth-log-ingestion.png)
![SSH Events](splunk-ssh-events.png)

---

## Detection Engineering Insights

- Splunk requires a file-based log source — the rsyslog fix from Lab 21 was a prerequisite for this lab
- The `linux_auth` source type was created to properly categorize auth log events
- Continuously Monitor mode ensures new events are ingested in real time
- 76 SSH brute force events from prior labs were immediately available for analysis, demonstrating the value of persistent log files

---

## Conclusions

Splunk Enterprise 10.2.2 is installed, running, and actively ingesting authentication logs from Kali Linux. SSH brute force events are confirmed present in the index. The environment is ready for detection rule creation in Lab 23.

---

## Next Steps

- Lab 23 — Create Splunk detection rules for SSH brute force
- Lab 24 — Simulate an attack and trigger Splunk alerts
- Lab 25 — Threat hunting in Splunk
