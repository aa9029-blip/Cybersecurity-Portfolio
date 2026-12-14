# Network Architecture & Security Analysis

**Module:** Connect and Protect: Networks and Network Security
**Focus:** Network Traffic Analysis, DNS & ICMP Logs, and Incident Reporting

---

## 📋 Incident Overview
* **Date & Time:** `13:24:32.192571` to `13:24:42.227590`
* **Affected Service:** Domain Name System (DNS) – UDP Port 53
* **Client IP:** `192.51.100.15`
* **Target DNS Server IP:** `203.0.113.2`
* **Tool Used:** `tcpdump`

---

## 🔍 Part 1: Summary of the Problem
* **Network Activity:** The user's device (`192.51.100.15`) sent a DNS query to the DNS server (`203.0.113.2`) requesting the IP address for `yummyrecipesforme.com`.
* **Log Analysis:** Network traffic analysis revealed that the ICMP echo reply returned the error message: `ICMP 203.0.113.2 udp port 53 unreachable` across three consecutive connection attempts.
* **Port Function:** UDP port 53 is used for Domain Name System (DNS) traffic, which resolves human-readable domain names into IP addresses.
* **Likely Issue:** A Distributed Denial of Service (DDoS) attack overwhelming the DNS server on port 53, rendering the DNS service unresponsive.

---

## 🛠️ Part 2: Investigation & Root Cause Analysis

### How the Incident Was Detected
The IT team became aware of the incident after receiving reports/alerts that users were unable to access the `yummyrecipesforme.com` website due to network connectivity issues.

### Actions Taken to Investigate
The IT department used the packet capture tool `tcpdump` to analyze network traffic and inspect communication between the client device and the DNS server, revealing consecutive errors on UDP port 53.

### Key Findings
* **Affected Port & Protocol:** UDP port 53 (DNS).
* **Target Server:** The DNS server (`203.0.113.2`) was unresponsive, returning repeated `ICMP udp port 53 unreachable` error messages across three consecutive query attempts for `yummyrecipesforme.com`.

### Likely Root Cause
A Distributed Denial of Service (DDoS) attack overwhelming the DNS server with excessive traffic, preventing it from processing legitimate domain resolution requests.
