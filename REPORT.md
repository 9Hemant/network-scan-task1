# Network Port Scan Report - Task 1

## Executive Summary

This report documents the completion of Task 1 for the Cybersecurity Internship, which involved scanning a local network (192.168.1.0/24) using Nmap to identify open ports and assess potential security risks. The scan was conducted on September 22, 2025, and discovered 16 active hosts with various open services across the network.

## Task Overview

**Objective**: Learn to discover open ports on devices in the local network to understand network exposure and develop basic network reconnaissance skills.

**Tools Used**: 
- Nmap 7.98 (Network Mapper)
- Command: `nmap -sS 192.168.1.0/24` (TCP SYN scan)

**Scan Duration**: 30.48 seconds  
**Total IPs Scanned**: 256  
**Active Hosts Discovered**: 16

## Detailed Scan Results

### Network Summary
| Total Devices | Active Hosts | Scanned Ports per Host | Scan Method |
|---------------|--------------|------------------------|-------------|
| 256           | 16           | 1000                   | TCP SYN Scan |

### Discovered Hosts and Open Ports

#### 1. Router/Gateway (192.168.1.1)
- **Vendor**: ZTE
- **MAC Address**: A4:F3:3B:45:B2:92
- **Open Ports**:
  - 23/tcp (filtered) - Telnet
  - 53/tcp (open) - Domain/DNS
  - 80/tcp (open) - HTTP
  - 443/tcp (open) - HTTPS
- **Security Risk**: HIGH - Telnet port filtered but present, potential gateway vulnerability

#### 2. Windows Workstations (192.168.1.6, 192.168.1.12, 192.168.1.15, 192.168.1.27)
- **Vendor**: EliteGroup Computer Systems / ASUSTek Computer
- **Common Open Ports**:
  - 135/tcp - MSRPC (Microsoft Remote Procedure Call)
  - 139/tcp - NetBIOS Session Service
  - 445/tcp - Microsoft Directory Services (SMB)
  - 5357/tcp - Web Services Discovery API
  - 7070/tcp - Real Server
- **Security Risk**: HIGH - SMB and NetBIOS services exposed

#### 3. Network Printer (192.168.1.11)
- **Vendor**: AzureWave Technology
- **MAC Address**: 00:E9:3A:AD:D5:1A
- **Open Ports**:
  - 80/tcp - HTTP (Web interface)
  - 443/tcp - HTTPS
  - 515/tcp - Line Printer Daemon
  - 631/tcp - Internet Printing Protocol
  - 9100/tcp - JetDirect
- **Security Risk**: MEDIUM - Standard printer services

#### 4. Security/IoT Device (192.168.1.38)
- **Vendor**: Hangzhou Hikvision Digital Technology
- **Open Ports**:
  - 80/tcp - HTTP
  - 554/tcp - Real Time Streaming Protocol (RTSP)
  - 8000/tcp - HTTP Alternate
  - 9010/tcp - Secure Data Replicator
- **Security Risk**: MEDIUM - IoT camera/security device

#### 5. High-Risk Host (192.168.1.101)
- **Vendor**: Matrix Comsec Private Limited
- **Multiple Exposed Services**:
  - 21/tcp - FTP
  - 23/tcp - Telnet
  - 53/tcp - DNS
  - 79/tcp - Finger
  - 80/tcp - HTTP
  - 113/tcp - Ident
  - 513/tcp - Login (rlogin)
  - 514/tcp - Shell (rsh)
  - 5060/tcp - SIP (VoIP)
  - 5061/tcp - SIP-TLS
- **Security Risk**: CRITICAL - Multiple legacy and insecure protocols

#### 6. Complex System (192.168.1.160)
- **Vendor**: EliteGroup Computer Systems
- **Extensive Port Exposure**:
  - Standard Windows services (80, 135, 139, 445, 5357, 7070)
  - 9050/tcp - Tor SOCKS proxy
  - 9111/tcp - DragonIDS Console
  - 9999/tcp - Abyss web server
  - 10000/tcp - Network sensor management
  - 10001/tcp - Secure copy configuration
- **Security Risk**: CRITICAL - Tor proxy and multiple management interfaces

## Security Risk Analysis

### Critical Vulnerabilities Identified

1. **Telnet (Port 23)** - Present on multiple devices
   - **Risk**: Unencrypted remote access protocol
   - **Impact**: Credential theft, unauthorized access
   - **Recommendation**: Disable and replace with SSH

2. **SMB/NetBIOS (Ports 139, 445)** - Windows file sharing
   - **Risk**: EternalBlue vulnerability, ransomware propagation
   - **Impact**: Lateral movement, data theft
   - **Recommendation**: Restrict to internal network only

3. **Legacy Services (Ports 513, 514)** - rlogin/rsh
   - **Risk**: Unencrypted remote shell access
   - **Impact**: Complete system compromise
   - **Recommendation**: Disable immediately

4. **FTP (Port 21)** - File Transfer Protocol
   - **Risk**: Unencrypted file transfers, credential exposure
   - **Impact**: Data interception, unauthorized access
   - **Recommendation**: Replace with SFTP/FTPS

### Medium Risk Services

1. **HTTP Services (Port 80)** - Web interfaces
2. **Printer Services (Ports 515, 631, 9100)**
3. **IoT/Camera Services (Port 554 RTSP)**

## Interview Questions and Answers

### 1. What is an open port?
An open port is a TCP or UDP port that actively accepts incoming network connections, indicating that a service or application is listening and available for communication on that specific port number.

### 2. How does Nmap perform a TCP SYN scan?
Nmap performs a TCP SYN scan by sending TCP SYN packets to target ports and analyzing responses:
- **Open port**: Receives SYN/ACK response
- **Closed port**: Receives RST response  
- **Filtered port**: No response or ICMP unreachable message
The scan is "stealthy" because it doesn't complete the TCP three-way handshake.

### 3. What risks are associated with open ports?
Open ports expose services that can be exploited if vulnerable:
- **Unauthorized access** through weak authentication
- **Malware injection** via vulnerable services
- **Data theft** through unencrypted protocols
- **Lateral movement** after initial compromise
- **DoS attacks** by overwhelming services

### 4. Explain the difference between TCP and UDP scanning
- **TCP Scanning**: Uses connection-oriented protocol with handshake, more reliable results, faster scanning
- **UDP Scanning**: Uses connectionless protocol, slower and less reliable due to lack of responses, requires different interpretation techniques

### 5. How can open ports be secured?
- **Close unnecessary ports** and disable unused services
- **Implement access controls** using firewalls and IP restrictions
- **Use encryption** for sensitive communications (HTTPS vs HTTP)
- **Regular patching** of services and applications
- **Network segmentation** to isolate critical systems
- **Monitoring and logging** for unusual activity

### 6. What is a firewall's role regarding ports?
A firewall acts as a network security barrier that:
- **Filters traffic** based on port numbers and protocols
- **Blocks unauthorized access** to specific services
- **Allows legitimate traffic** while denying malicious connections
- **Logs connection attempts** for security monitoring

### 7. What is a port scan and why do attackers perform it?
Port scanning is a reconnaissance technique to discover:
- **Available services** on target systems
- **Potential attack vectors** through vulnerable services
- **Network topology** and device types
- **Security weaknesses** in network configuration
Attackers use this information to plan targeted attacks.

### 8. How does Wireshark complement port scanning?
Wireshark provides packet-level analysis that:
- **Captures network traffic** during scanning operations
- **Reveals detailed protocol information** not visible in port scan results
- **Identifies network behavior** and response patterns
- **Helps troubleshoot** scanning issues and false positives

## Security Recommendations

### Immediate Actions (Critical Priority)
1. **Disable Telnet** on all devices (ports 23)
2. **Remove legacy services** (rlogin/rsh ports 513, 514)
3. **Secure SMB/NetBIOS** - restrict to internal network only
4. **Replace FTP** with secure alternatives (SFTP/FTPS)
5. **Investigate Tor proxy** on 192.168.1.160

### Medium Priority Actions
1. **Implement network segmentation** to isolate device types
2. **Configure firewalls** to restrict inter-device communication
3. **Enable HTTPS** for all web-based management interfaces
4. **Regular vulnerability scanning** and patch management
5. **Monitor network traffic** for suspicious activities

### Long-term Security Measures
1. **Network access control** (NAC) implementation
2. **Regular security audits** and penetration testing
3. **Employee security awareness** training
4. **Incident response plan** development
5. **Zero-trust network architecture** consideration

## Conclusion

The network scan revealed significant security vulnerabilities, particularly the presence of legacy and insecure protocols like Telnet, FTP, and rlogin/rsh services. The discovery of 16 active hosts with various exposed services indicates a need for comprehensive security hardening. Priority should be given to removing critical vulnerabilities while implementing proper network segmentation and access controls.

This exercise successfully demonstrated basic network reconnaissance skills and highlighted the importance of regular security assessments in maintaining network security posture.

---

**Scan Details:**
- Date: September 22, 2025, 14:32 +0530
- Tool: Nmap 7.98
- Command: `nmap -sS 192.168.1.0/24`
- Duration: 30.48 seconds
- Results: 256 IPs scanned, 16 hosts discovered