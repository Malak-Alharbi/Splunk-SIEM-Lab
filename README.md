# SOC Home Lab — Splunk SIEM Threat Detection

A hands-on Security Operations Center (SOC) lab built from scratch, demonstrating end-to-end threat detection using **Splunk Enterprise** as a SIEM, with real attack simulations executed against a Windows 10 target and detected via custom SPL queries, a live dashboard, and an automated alert.

-----

## Lab Architecture

Three virtual machines networked together on an isolated VirtualBox Host-Only network:

|Machine          |Role               |IP Address    |
|-----------------|-------------------|--------------|
|**Windows 10**   |Victim / Log Source|192.168.56.104|
|**Ubuntu Server**|Splunk SIEM        |192.168.56.102|
|**Kali Linux**   |Attacker           |192.168.56.105|

**Data pipeline:** Windows (Sysmon + Security Event Log) → Splunk Universal Forwarder → Splunk Enterprise (port 9997) → Indexed & searchable via SPL → Web UI (port 8000)

![VMs Running](screenshots/01-Vm-Run.png)

-----

##  Tools & Technologies

- **VirtualBox** — virtualization platform
- **Splunk Enterprise** — SIEM (ingest, search, detect)
- **Splunk Universal Forwarder** — log shipping agent
- **Sysmon** (Olaf Hartong config) — advanced Windows telemetry
- **Windows Audit Policy** — native event logging
- **Nmap** — reconnaissance / port scanning
- **Hydra** — credential brute-forcing (RDP)

![Sysmon Running](screenshots/02-Sysmon.png)
![Splunk Web UI](screenshots/03-splunk.png)

-----

## Attacks Simulated & Detected

### 1. Reconnaissance — Nmap Port Scan

Simulated an attacker mapping the target’s attack surface before exploitation.

```bash
nmap -sS -T4 -Pn --top-ports 1000 -sV 192.168.56.104
```

![Nmap Scan from Kali](screenshots/07-kali-Nmap.png)

**Detection query:**

```spl
index=sysmon EventCode=3 DestinationIp="192.168.56.104"
| table _time, DestinationIp, DestinationPort, Image
```

![Nmap Detection in Splunk](screenshots/04-SearchSplunk.png)

**Result:** Sysmon Event 3 (Network Connection) events captured, confirming visibility into inbound connection attempts from the attacker machine.

-----

### 2. Initial Access — RDP Brute Force (Hydra)

Simulated a credential-stuffing attack against the RDP service.

```bash
hydra -L users.txt -P pass.txt rdp://192.168.56.104 -t 1 -V
```

![Hydra Attack from Kali](screenshots/05-kali-RDP.png)

**Detection query:**

```spl
index=wineventlog EventCode=4625
| table _time, Source_Network_Address, Account_Name, Logon_Type
| sort - _time
```

![RDP Brute Force Detection](screenshots/06-rdp-bruteforce-Splunk.png)
![RDP Brute Force Detail](screenshots/09-RDP-BruteForce.png)

**Result:** Failed logon events (EventCode 4625, Logon Type 10 — RemoteInteractive) captured with correct source IP attribution to the attacker machine.

![Sysmon Event Correlation](screenshots/12-Sysmon-Event.png)

-----

## Detection Dashboard

Built a live Splunk dashboard consolidating detection signals into a single operational view:

|Panel                    |Type        |Purpose                                  |
|-------------------------|------------|-----------------------------------------|
|Port Scan Detection      |Single Value|Count of scan-related network connections|
|RDP Brute Force Attempts |Single Value|Count of failed logon events             |
|Attack Timeline          |Line Chart  |Time-series view of attack activity      |
|Suspicious Source IPs    |Table       |Attribution of failed logons to source IP|
|Sysmon Event Distribution|Pie Chart   |Breakdown of telemetry event types       |

![Port Scan Panel](screenshots/08-dashbord-portScan.png)
![Attack Timeline](screenshots/10-Attack-TimeLine.png)
![Suspicious Source IPs](screenshots/11-Suspicious-SourceIPs.png)
![Final Dashboard](screenshots/14-Final-Dashboard.png)
![Final Dashboard Full View](screenshots/15-Final-Dashborad.png)

-----

## Automated Alerting

Configured a scheduled Splunk alert to simulate real-time SOC monitoring:

- **Name:** RDP Brute Force Detected
- **Query:** `index=wineventlog EventCode=4625 | stats count by Source_Network_Address | where count > 3`
- **Schedule:** Every 5 minutes
- **Severity:** High
- **Action:** Add to Triggered Alerts

![Alert Configuration](screenshots/12-Alert.png)
![Alert Creation Process](screenshots/13-Create-Alert.png)

-----

## Key Engineering Challenges Solved

This lab wasn’t just following steps — real infrastructure problems were diagnosed and fixed along the way:

- **Disk space exhaustion** on Ubuntu blocking Splunk searches → resolved via LVM partition resize (`growpart`, `pvresize`, `lvextend`), recovering from 74% disk usage to a healthy 37%
- **Missing Splunk indexes** (`sysmon`, `wineventlog`) causing silent data drops → identified via Splunk’s internal messages (“Received event for unconfigured/disabled/deleted index”) and resolved by creating the correct indexes
- **Network isolation between VMs** (dual-adapter NAT + Host-Only configuration) to give attacker/victim machines internet access for tooling installation without breaking lab network isolation
- **RDP failed-logon visibility gap** — systematically diagnosed why brute-force attempts weren’t generating searchable EventCode 4625 results in Splunk despite being logged in Windows Event Viewer; ruled out NLA, Audit Policy, and Forwarder connectivity as root causes through methodical testing; traced the actual root cause to a missing `wineventlog` index, not a logging or network issue
- **Cross-referenced Windows Event Viewer directly against Splunk search results** to isolate whether data loss occurred at the source, the forwarder, or the indexer — a core SOC troubleshooting skill

-----

## Repository Structure

```
soc-home-lab/
├── README.md
└── screenshots/
    ├── 01-Vm-Run.png
    ├── 02-Sysmon.png
    ├── 03-splunk.png
    ├── 04-SearchSplunk.png
    ├── 05-kali-RDP.png
    ├── 06-rdp-bruteforce-Splunk.png
    ├── 07-kali-Nmap.png
    ├── 08-dashbord-portScan.png
    ├── 09-RDP-BruteForce.png
    ├── 10-Attack-TimeLine.png
    ├── 11-Suspicious-SourceIPs.png
    ├── 12-Alert.png
    ├── 12-Sysmon-Event.png
    ├── 13-Create-Alert.png
    ├── 14-Final-Dashboard.png
    └── 15-Final-Dashborad.png
```

-----

##  Skills Demonstrated

- Building and networking a multi-VM lab environment from scratch
- Deploying and configuring Splunk Enterprise as a SIEM
- Configuring Windows log sources (Sysmon, Audit Policy, Universal Forwarder)
- Writing SPL (Search Processing Language) detection queries
- Root-causing data pipeline issues across the full stack (indexing, forwarding, network connectivity)
- Building operational dashboards and automated alerting
- Mapping attacker techniques to detection opportunities (Cyber Kill Chain: Reconnaissance, Initial Access)
- Systematic troubleshooting methodology — isolating problems layer by layer (OS → Forwarder → Network → Indexer)

-----

## Author

Built as a self-directed, hands-on cybersecurity project to develop practical SOC analyst and detection engineering skills.

Malak Alharbi 
[LinkedIn](https://www.linkedin.com/in/malak-alharbi-is)
