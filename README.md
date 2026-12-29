## Lab 01 – ICMP Packet Capture

Captured and analysed ICMP traffic using Wireshark.

### Evidence

![ICMP Packet Capture](Lab-01-ICMP-Analysis/icmp-packet-capture.png)

### Key Learnings
- ICMP Echo Request and Echo Reply
- Source and Destination IP identification
- Network connectivity testing using ping
## Lab 02 – TCP Three-Way Handshake

Captured and analysed TCP three-way handshake using Wireshark.

### Evidence

![TCP Three-Way Handshake](Lab-02-TCP-Handshake/tcp-three-way-handshake.png)

### Key Learnings
- TCP SYN, SYN-ACK and ACK packets
- Client-server connection establishment
- TCP handshake before HTTP communication
## Lab 03 – DNS Traffic Analysis

Captured and analysed DNS queries and responses using Wireshark.

### Evidence

**DNS Query**

![DNS Query](Lab-03-DNS-Traffic-Analysis/dns-query.png)

**DNS Response**

![DNS Response](Lab-03-DNS-Traffic-Analysis/dns-response.png)
## Lab 04 – HTTP Traffic Analysis

Captured and analysed HTTP requests and responses using Wireshark.

### Evidence

**HTTP GET Request**

![HTTP GET Request](Lab-04-HTTP-Traffic-Analysis/http-get-request.png)

**HTTP Response**

![HTTP Response](Lab-04-HTTP-Traffic-Analysis/http-response.png)

### Key Learnings
- HTTP GET request analysis
- HTTP response status codes
- HTTP headers inspection
- Understanding HTTP 200 OK response
- ## Lab 05 – UDP Traffic Analysis

**Objective:** Capture and analyse UDP traffic using Wireshark.

**Tools:** Wireshark, Windows PowerShell

**Command:** `nslookup google.com`

**Key Observations:**
- DNS query: Source Port `53524` → Destination Port `53`
- DNS response: Source Port `53` → Destination Port `53524`
- Matching DNS Transaction ID: `0x0001`
- Observed UDP-based DNS communication.

**Key Learnings:**
- Understood connectionless communication.
- Analysed UDP source and destination ports.
- Identified matching DNS query and response packets.

### Evidence

![UDP DNS Query](./Lab-05-UDP-Traffic-Analysis/udp-dns-query.png)

![UDP DNS Response](./Lab-05-UDP-Traffic-Analysis/udp-dns-response.png)

[View Lab Notes](./Lab-05-UDP-Traffic-Analysis/notes.md)
### Key Learnings
- DNS domain name resolution
- DNS Query and DNS Response
- A and AAAA records
- DNS packet analysis using Wireshark
- ## Lab 06 – IP Address & Protocol Analysis

**Objective:** Analyse IPv4, ICMP and ARP traffic using Wireshark.

**Tools:** Wireshark, Windows PowerShell

**Command:** `ping 8.8.8.8 -n 4`

### Key Observations

- Source IP: `10.118.98.138`
- Destination IP: `8.8.8.8`
- ICMP Protocol Number: `1`
- Echo Request TTL: `128`
- Echo Reply TTL: `117`
- IPv4 Header Length: `20 bytes`
- IPv4 Total Length: `60 bytes`
- Analysed ARP Request (Opcode 1) and ARP Reply (Opcode 2).
- Observed IP-to-MAC address resolution.

### Key Learnings

- IPv4 packet structure and TTL.
- ICMP Echo Request and Echo Reply.
- ARP Request and Reply.
- IP address and MAC address mapping.
- Wireshark protocol analysis.

### Evidence

![ARP Request](./Lab-06-IP-Address-Protocol-Analysis/arp-request.png)

![ARP Response](./Lab-06-IP-Address-Protocol-Analysis/arp-response.png)

[View Lab Notes](./Lab-06-IP-Address-Protocol-Analysis/notes.md)
## Lab 07 – Network Troubleshooting

**Objective:** Perform basic network troubleshooting using Wireshark.

**Tools:** Wireshark, Windows PowerShell

**Commands:** `ping 8.8.8.8 -n 4`, `nslookup google.com`, `curl.exe http://example.com`

### Observations
- ICMP Echo Request and Echo Reply detected.
- DNS query and response detected.
- TCP three-way handshake observed.
- No TCP retransmission, TCP RST, DHCP, DNS error, or ARP packets were observed during this capture.

### Evidence

![ICMP Connectivity](./Lab-07-Network-Troubleshooting/icmp-connectivity.png)

![DNS Resolution](./Lab-07-Network-Troubleshooting/dns-resolution.png)

![TCP Connection](./Lab-07-Network-Troubleshooting/tcp-connection.png)

[View Lab Notes](./Lab-07-Network-Troubleshooting/notes.md)

