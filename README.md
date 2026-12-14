# Endpoint Threat Monitoring & Host Containment Lab Using Wazuh SIEM

A hands-on virtualized Security Operations Center (SOC) lab covering Windows 11 endpoint enrollment, Wazuh SIEM telemetry collection, detection rule and raw log verification, query/FIM troubleshooting, and host-based firewall containment.

**Author:** Zain Ul Abidin  
**Institution:** SZABIST Islamabad  
**Full Report:** `SOC THREAT DETECTION & HOST CONTAINMENT LAB REPORT.pdf`

---

## Lab Architecture
 
  **SIEM Manager, Indexer & Dashboard:** Kali Linux (`192.168.195.129`)
  **Monitored Endpoint:** Windows 11 Pro (`window11` / Hostname: `DESKTOP-87QIN50`, Agent ID: `003`)
  **Containment Control:** Windows Defender Firewall (`New-NetFirewallRule`)

---

## Key Phases & Findings

1. **Network & Dashboard Baseline:** Verified Kali Linux interface configuration (`ip a`), baseline ICMP reachability (`0% packet loss`), and Wazuh Dashboard access (`192.168.195.129`).
2. **Windows Agent Deployment:** Restarted and verified the `WazuhSvc` Windows service (`Running`) and confirmed active endpoint reporting for `window11` (`Agent 003`, Wazuh `v4.14.11`) in the dashboard.
3. **Log Ingestion, Rule Analysis & Troubleshooting:**
   * Reviewed filtered Threat Hunting events for `DESKTOP-87QIN50` (`60642`, `60646`, `60724`, `60602`).
   * Inspected Rule `60724` (*Application faulted*, Level `5`, `0585-win-application_rules.xml`, Event IDs `100`, `1000`, `1001`, `1004`).
   * Verified raw ingestion of `Wazuh test event 2` in `/var/ossec/logs/alerts/alerts.log` and indexer activity in `wazuh-cluster.log`.
   * Documented practical troubleshooting around dashboard time windows (UTC awareness), exact field filters, and File Integrity Monitoring (`FIM` / `syscheck`) directory configuration.
4. **Host Containment & Verification:** Added inbound firewall block rule `SOC_Lab_Block_Kali` via PowerShell (`New-NetFirewallRule`) and confirmed containment with `100% packet loss` (`Destination Host Unreachable` from `192.168.100.177`).

---

## Repository Structure

```text
├── README.md
├── SOC THREAT DETECTION & HOST CONTAINMENT LAB REPORT.pdf
└── screenshots/
    ├── 01_Lab_Network_Baseline.png
    ├── 02_Wazuh_Dashboard_Overview.png
    ├── 03_Windows_Agent_Restart.png
    ├── 04_Windows_Agent_Service.png
    ├── 05_Active_Windows_Agent.png
    ├── 06_Dashboard_Filtered_Events.png
    ├── 07_Wazuh_Rule_60724_Detail.png
    ├── 08_Wazuh_Alerts_Log_Proof.png
    ├── 09_Windows_Firewall_Block_Rule.png
    └── 10_Containment_Verification_Ping.png
