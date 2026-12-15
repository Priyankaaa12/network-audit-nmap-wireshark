# Network Traffic Inspection & Port Vulnerability Audit (Nmap & Wireshark)

## Overview
A hands-on defensive security lab demonstrating local network reconnaissance, firewall behavior analysis, service version enumeration, and live packet capture using **Nmap** and **Wireshark** in Kali Linux.

## Tools & Environment
- **Operating System:** Kali Linux
- **Security Tools:** Nmap, Wireshark, cURL, Python HTTP Server
- **Protocols Analyzed:** TCP/IP, DNS, HTTP, HTTPS (TLS)

---

## Lab Execution & Key Findings

### 1. Active Host Discovery (`nmap -sn`)
- **Objective:** Enumerate active devices on the local subnet (`192.168.1.0/24`) without intrusive port scanning.
- **Result:** Identified active hosts and verified low-latency local reachability.
- ##!<img width="541" height="355" alt="host_discovery" src="https://github.com/user-attachments/assets/22c68dce-e5a5-4d1a-ae2c-970a8a100c7a" />


### 2. Firewall & Port State Analysis (`nmap -sV -T4`)
- **Objective:** Inspect how a firewalled gateway (`192.168.1.1`) responds to TCP service probes.
- **Result:** All 1,000 scanned ports returned **`filtered (no-response)`**, demonstrating packet-filtering firewall rules dropping unsolicited probes without returning TCP `RST` packets.
- <img width="551" height="85" alt="firewall_scan" src="https://github.com/user-attachments/assets/9cacb56a-17cf-4c47-9208-e2c858fd837b" />


### 3. Open Service & Script Enumeration (`nmap -sC -sV`)
- **Objective:** Enumerate running services, software versions, and HTTP headers on a local test web server (`127.0.0.1:8080`).
- **Result:** Detected **`8080/tcp open http SimpleHTTPServer`** along with server version banners (`http-server-header`) and directory titles (`http-title`).
- <img width="566" height="116" alt="service_audit" src="https://github.com/user-attachments/assets/05d520e0-3bbd-44ac-b8c3-f898657e51bf" />


### 4. Packet Capture & Protocol Analysis (Wireshark)
- **Objective:** Capture and filter live traffic (`tcp`, `dns`, `http`, `tls`) to inspect packet headers and encryption behavior.
- **Result:** Verified TCP 3-way handshakes (`[SYN]`, `[SYN, ACK]`, `[ACK]`) and compared plaintext `HTTP` requests (`neverssl.com`) against encrypted `TLS` sessions (`google.com`), highlighting why HTTPS is critical to prevent credential sniffing.
- <img width="642" height="401" alt="traffic_capture" src="https://github.com/user-attachments/assets/95981821-8c87-4801-825c-2a6a78974335" />


---

## Remediation Recommendations
1. **Minimize Attack Surface:** Close unused ports and disable unnecessary network services on endpoints.
2. **Enforce Encryption:** Replace unencrypted HTTP services with HTTPS (TLS 1.2/1.3) to protect sensitive data in transit.
3. **Maintain Host Firewalls:** Keep strict inbound packet-filtering rules enabled so unauthorized scans receive no response (`filtered`).
