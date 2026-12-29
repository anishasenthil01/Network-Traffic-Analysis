# Lab 08 – Suspicious Network Traffic Investigation

## Objective
To investigate network traffic using a sample PCAP file and identify unusual communication patterns through Wireshark.

## Tools Used
- Wireshark
- Unit 42 Sample PCAP
- Windows

## Investigation Findings

### 1. DNS Query and Response
- Domain queried: `savory.com.bd`
- Query Type: A (IPv4)
- Client IP: `192.168.1.27`
- DNS Server: `192.168.1.1`
- Resolved IP: `45.56.99.101`
- DNS Port: 53

### 2. IP Address Investigation
- Investigated IP: `45.56.99.101`
- TCP and HTTP traffic were observed.
- No TLS traffic was observed for this IP in the examined capture.

### 3. HTTP Request Analysis
- Request Method: GET
- Host: `savory.com.bd`
- Request URI: `/sav/Ztvfo.png`
- Protocol: HTTP/1.1
- Connection: Keep-Alive

### 4. HTTP Response Analysis
- Status Code: `200 OK`
- Content-Type: `image/png`
- Content-Length: `664576 bytes`
- The server successfully returned an image response.

### 5. TCP Stream Analysis
- Server Port: 80
- Client Port: 51952
- TCP Flag observed: ACK
- HTTP request and successful HTTP response were visible in the TCP stream.

## Wireshark Display Filters
- `dns`
- `dns.flags.response == 1`
- `ip.addr == 45.56.99.101`
- `ip.addr == 45.56.99.101 && http`
- `ip.addr == 45.56.99.101 && http.request`
- `ip.addr == 45.56.99.101 && http.response`
- `ip.addr == 45.56.99.101 && tcp`

## Key Learnings
- Analysed DNS queries and responses.
- Identified an IP address resolved through DNS.
- Inspected HTTP GET requests and response headers.
- Understood HTTP status codes and content types.
- Used Follow TCP Stream to inspect communication.
- Practised PCAP-based network traffic investigation.

## Conclusion
Successfully investigated DNS, IP, HTTP and TCP traffic using Wireshark. Observed a DNS resolution followed by an HTTP image request and successful server response.

**Note:** These observations alone do not establish that the domain or IP address is malicious. Further investigation and threat intelligence are required to determine malicious activity.
