# Network Reconnaissance & Port Scanning Audit

### Cybersecurity Internship – Task 3

A practical cybersecurity project focused on network reconnaissance, port scanning and network traffic analysis using Nmap and Wireshark.

## Project Overview

This project demonstrates basic network security auditing techniques in an authorized local environment.

Nmap was used to examine network ports, detect services and attempt operating system identification. Wireshark was used to capture and analyse network packets.

## Objectives

- Perform TCP SYN port scanning.
- Identify commonly used UDP ports.
- Detect running services and versions.
- Perform operating system detection.
- Capture and analyse network packets.
- Examine TCP, UDP, HTTP and TLS traffic.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Nmap 7.993 | Network scanning |
| Wireshark 5.0.0 | Packet analysis |
| Windows | Operating environment |

## Practical Implementation

### 1. TCP SYN Scan
Command:
`nmap -sS 127.0.0.1`

### 2. UDP Port Scan
Command:
`nmap -sU --top-ports 20 127.0.0.1`

### 3. Service Version Detection
Command:
`nmap -sV 127.0.0.1`

### 4. Operating System Detection
Command:
`nmap -O 127.0.0.1`

### 5. Wireshark Packet Analysis

The following display filters were used:

- TCP: `tcp`
- UDP: `udp`
- HTTP: `http`
- TLS: `tls`

## Key Observations

- Nmap was used to examine the local host.
- TCP and UDP port scanning techniques were performed.
- Service and operating system detection were attempted.
- Wireshark captured 180 packets with zero dropped packets.
- Protocol-based filtering helped examine network traffic.

## Security Recommendations

- Disable unnecessary open ports.
- Keep network services updated.
- Use encrypted communication.
- Monitor network traffic regularly.
- Maintain proper firewall configurations.

## Project Scope

All Nmap scans were performed against the local host (127.0.0.1). Wireshark was used to capture Wi-Fi network traffic.

This project is a basic practical audit and not a complete vulnerability assessment.

## Deliverable

The complete Network Reconnaissance and Port Scanning Audit report is available in this repository as a PDF document.

## Conclusion

This project provided hands-on experience in network reconnaissance, port scanning, service detection and packet analysis using Nmap and Wireshark.

---

**Domain:** Cybersecurity | Network Security

**Internship Task:** Task 3 – Network Reconnaissance & Port Scanning Audit

**Prepared by:** Dhanushsri T
