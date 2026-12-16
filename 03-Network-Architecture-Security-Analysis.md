# Network Architecture & Security Analysis

**Module:** Connect and Protect: Networks and Network Security  
**Focus:** Network Traffic Analysis, DNS & ICMP Logs, Hardening, and Incident Reporting

---

## 📋 Case Study 1: DNS & ICMP Unreachable Traffic Analysis

### 📌 Incident Overview
- **Date & Time:** `13:24:32.192571` to `13:24:42.227590`
- **Affected Service:** Domain Name System (DNS) – UDP Port 53
- **Client IP:** `192.51.100.15`
- **Target DNS Server IP:** `203.0.113.2`
- **Tool Used:** `tcpdump`

### 🔍 Part 1: Summary of the Problem
- **Network Activity:** The user's device (`192.51.100.15`) sent a DNS query to the DNS server (`203.0.113.2`) requesting the IP address for `yummyrecipesforme.com`.
- **Log Analysis:** Network traffic analysis revealed that the ICMP echo reply returned the error message: `ICMP 203.0.113.2 udp port 53 unreachable` across three consecutive connection attempts.
- **Port Function:** UDP port 53 is used for Domain Name System (DNS) traffic, which resolves human-readable domain names into IP addresses.
- **Likely Issue:** A Distributed Denial of Service (DDoS) attack overwhelming the DNS server on port 53, rendering the DNS service unresponsive.

### 🛠️ Part 2: Investigation & Root Cause Analysis
- **How the Incident Was Detected:** The IT team became aware of the incident after receiving reports/alerts that users were unable to access the `yummyrecipesforme.com` website due to network connectivity issues.
- **Actions Taken to Investigate:** The IT department used the packet capture tool `tcpdump` to analyze network traffic and inspect communication between the client device and the DNS server, revealing consecutive errors on UDP port 53.
- **Key Findings:** The DNS server (`203.0.113.2`) was unresponsive on UDP port 53 (DNS), returning repeated `ICMP udp port 53 unreachable` error messages across three consecutive query attempts for `yummyrecipesforme.com`.
- **Likely Root Cause:** A Distributed Denial of Service (DDoS) attack overwhelming the DNS server with excessive traffic, preventing it from processing legitimate domain resolution requests.

📄 **[Download Full Incident Report (PDF)](./Cybersecurity%20incident%20report%20network%20traffic%20analysis.pdf)**

---

## 🚨 Case Study 2: Web Server Outage (TCP SYN Flood)

### 📌 Incident Overview
- **Affected Service:** Company Web Server (Sales & Promotions Webpage)
- **Protocol & Vector:** TCP Three-Way Handshake (`SYN` Packet Flood)
- **Tool Used:** Packet Sniffer
- **Attack Classification:** Denial of Service (DoS) / TCP SYN Flood

### 🔍 Part 1: Summary & Detection
- **Symptoms:** Monitoring alerts triggered due to web server unresponsiveness, causing `Connection Timeout` errors for employees trying to access the sales webpage.
- **Log & Packet Analysis:** Packet capture revealed an abnormally high volume of incomplete `TCP SYN` requests originating from a single, unfamiliar IP address.

### 🛠️ Part 2: Technical Mechanism & Impact
- **Handshake Exploitation:** Instead of completing the standard TCP Three-Way Handshake (`SYN` -> `SYN-ACK` -> `ACK`), the attacker floods the server with `SYN` packets and never sends the final `ACK`.
- **Resource Exhaustion:** Thousands of half-open connections fill the server's connection queue and memory, preventing legitimate users from connecting and disrupting sales operations.

### 🛡️ Mitigation & Next Steps
- **Immediate Containment:** Temporarily took the web server offline to clear half-open connections and blocked the offending IP address on the firewall.
- **Long-Term Defense (Against IP Spoofing):** Recommended implementing **SYN Cookies** (to avoid allocating memory before a valid `ACK` is received) and **Rate Limiting** via a Next-Generation Firewall (NGFW).

📄 **[Download Full Incident Report (PDF)](./Cybersecurity%20incident%20report.pdf)**

---

## 🛡️ Case Study 3: Website Compromise & Brute Force Analysis

### 📌 Overview
Investigation of a security breach on **yummyrecipesforme.com** involving an unauthorized administrative takeover, malicious script injection, and visitor redirection to a malware-hosting domain (`greatrecipesforme.com`).

### 🌐 Network Protocols Identified
- **HTTP (Hypertext Transfer Protocol):** Used to request web pages (`GET /`) and deliver the malicious executable (`GET /free_recipes_update.exe`) over port 80.
- **DNS (Domain Name System):** Resolved domain names (`yummyrecipesforme.com` and `greatrecipesforme.com`) into IP addresses (`203.0.113.22` and `198.51.100.45`).
- **TCP (Transmission Control Protocol):** Managed connection establishment (`SYN`, `SYN-ACK`, `ACK`) and reliable packet delivery (`PSH-ACK`).
- **IP (Internet Protocol):** Handled packet routing between the local sandbox machine, DNS servers, and external web hosts.

### 📋 Incident Summary & Findings
- **Attack Vector:** A former employee executed a successful **brute force attack** against the administrative login panel, exploiting an unchanged default password and the absence of login attempt restrictions.
- **Impact:** After changing the admin password, the attacker injected malicious JavaScript that prompted visitors to download `free_recipes_update.exe`, redirected browsers to `greatrecipesforme.com`, and degraded user system performance.
- **Detection & Verification:** Multiple customer helpdesk complaints triggered an investigation in an isolated sandbox environment, where `tcpdump` packet captures confirmed the DNS queries, malicious file download, and external redirection.

### 🛡️ Security Recommendation
- **Control:** Implement a strict **Account Lockout Policy (Limiting Failed Login Attempts)** paired with strong, non-default password requirements.
- **Justification:** Limiting consecutive failed login attempts blocks automated password-guessing scripts after a few tries, stopping brute force attacks before valid credentials can be compromised.

📄 **[Download Full Incident Report (PDF)](./Security%20incident%20report%20template.pdf)**

---

## 🔒 Case Study 4: Network Security Hardening & Risk Assessment

### 🔍 Scenario & Vulnerabilities Identified
Following a security breach involving unauthorized access to sensitive customer data, an assessment of the organization's network infrastructure revealed four critical vulnerabilities:
- **Password Sharing:** Employees actively share login credentials.
- **Default Credentials:** The database administrator account still uses the factory default password.
- **Unfiltered Traffic:** Firewalls lack rules to filter incoming and outgoing network traffic.
- **Lack of MFA:** Multifactor authentication is not implemented across the network.

### 🛠️ Selected Hardening Strategies & Recommendations
1. **Firewall Maintenance**
   - **Action:** Configure and maintain strict filtering rules on network firewalls.
   - **Security Impact:** Prevents unauthorized data packets from entering or leaving the network, securing the network perimeter.
2. **Network Access Privileges**
   - **Action:** Strictly permit, limit, or block access to network assets based on user roles and IP addresses.
   - **Security Impact:** Eliminates risks associated with credential sharing, restricts unauthorized lateral movement, and protects sensitive customer databases.
3. **Password Policies**
   - **Action:** Enforce strong password policies, immediately replace the default database admin password, and implement password salting and hashing.
   - **Security Impact:** Mitigates brute-force attacks and prevents attackers from easily guessing user or administrative credentials.

📄 **[Download Full Security Risk Assessment Report (PDF)](./Security%20risk%20assessment%20report.pdf)**
---

### 🛡️ Case Study 5: ICMP Flood DoS & NIST Incident Response Analysis

#### 📌 Incident Overview
* **Attack Type:** Denial-of-Service (DoS) via ICMP Ping Flood
* **Root Cause / Vulnerability:** Unconfigured firewall lacking rate-limiting and source validation
* **Affected Systems:** Internal network infrastructure and connected services
* **Framework Applied:** NIST Cybersecurity Framework (CSF)

#### 🔍 NIST CSF Incident Breakdown
* **Identify:** Audited the network infrastructure and identified an unconfigured firewall that allowed an attacker to flood the internal network with high-volume ICMP ping requests, disrupting connected services.
* **Protect:** Configured the firewall with strict security rules to enforce rate limiting on incoming ICMP packets and enabled source IP address verification to block spoofed traffic.
* **Detect:** Deployed network monitoring software alongside an Intrusion Detection/Prevention System (IDS/IPS) to continuously monitor traffic, flag abnormal spikes in ICMP requests, and alert the security team in real time.
* **Respond:** Immediately identified and blocked the malicious source IP addresses at the firewall and activated the IPS to filter and drop suspicious ICMP traffic, containing the attack.
* **Recover:** Restored normal network operations, verified and applied necessary system updates, and conducted penetration testing to confirm the new firewall and IPS configurations effectively mitigated the vulnerability.

[📄 Download Full Incident Report (PDF)](./Incident%20report%20analysis.pdf)
