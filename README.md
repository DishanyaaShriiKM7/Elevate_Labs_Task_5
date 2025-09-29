# Task 5: Capture and Analyze Network Traffic Using Wireshark

**Name:** Dishanyaa Shrii K M  
**Date:** 29-09-2025  

---

## Objective
Capture live network packets and identify basic protocols and traffic types using Wireshark.

---

## Tools Used
- Wireshark (Network protocol analyzer, free and open-source)

---

## Methodology / Steps Performed
1. Installed Wireshark using `sudo apt install wireshark -y`.  
2. Launched Wireshark and selected the active network interface (`wlan0`) for packet capture.  
3. Generated network traffic by visiting `https://example.com` and running `ping -c 5 google.com`.  
4. Captured packets for approximately 1 minute.  
5. Stopped the capture in Wireshark using the stop button.  
6. Applied filters to analyze traffic by protocol: `http`, `dns`, `tcp`.  
7. Identified at least 3 different protocols in the capture.  
8. Exported the capture as `Task5_Capture.pcap`.  

---

## Packet Analysis and Protocol Identification

- **DNS:** Domain Name System – translates domain names to IP addresses.  
  *Example:* DNS queries for `example.com` and `google.com`.  

- **HTTP:** Hypertext Transfer Protocol – web traffic.  
  *Example:* HTTP GET requests to `example.com` and responses from server.  

- **TCP:** Transmission Control Protocol – connection-oriented traffic.  
  *Example:* TCP handshakes (SYN, SYN-ACK, ACK) observed for web browsing.  

- **ICMP:** Internet Control Message Protocol – used by ping.  
  *Example:* ICMP Echo requests and replies to `google.com`.  

> Other protocols observed included ARP (Address Resolution Protocol) for local network device mapping.

---

## Findings
- Total packets captured: ~150 (varies depending on activity).  
- Network traffic included **web browsing, DNS resolution, ping requests**, and **TCP connections**.  
- Wireshark allowed filtering by protocol to analyze traffic types effectively.  
- Observed multiple layers of the TCP/IP model in real traffic:  
  - **Application Layer:** HTTP, DNS  
  - **Transport Layer:** TCP, ICMP  
  - **Network Layer:** IP  

---

## Conclusion
Through this exercise, hands-on experience was gained in:  
- Capturing live network traffic  
- Identifying basic network protocols  
- Understanding packet flow between client and server  
- Filtering and analyzing traffic in Wireshark  

This task strengthened protocol awareness and provided practical insights into network packet analysis.

---

## Deliverables
1. **Packet Capture File:** `Task5_Capture.pcap`  
2. **Summary:** Markdown file containing protocols identified and observations and screenshots.
