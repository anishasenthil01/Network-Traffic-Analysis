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
