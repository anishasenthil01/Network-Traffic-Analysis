# Lab 07 – Network Troubleshooting

## Objective
To perform basic network troubleshooting and identify network communication issues using Wireshark.

## Tools Used
- Wireshark
- Windows PowerShell

## Commands Used
```powershell
ping 8.8.8.8 -n 4
nslookup google.com
curl.exe http://example.com
```

## Display Filters
- `icmp`
- `dns`
- `tcp`
- `tcp.analysis.retransmission`
- `tcp.flags.reset == 1`
- `dhcp`
- `dns.flags.rcode != 0`
- `arp`
- `arp.opcode == 1`
- `arp.opcode == 2`
- `arp.duplicate-address-detected`

## Observations

### 1. ICMP Connectivity
- ICMP Echo Request and Echo Reply packets were detected.
- Basic network connectivity was tested.

### 2. DNS Resolution
- DNS query and response packets were detected.
- No DNS error responses were detected.

### 3. TCP Connection
- TCP connection packets were captured.
- TCP three-way handshake was observed.

### 4. TCP Retransmission
- No TCP retransmission packets were detected during the capture.

### 5. TCP Reset
- No TCP Reset (RST) packets were detected during the capture.

### 6. DHCP Analysis
- No DHCP packets were detected during the capture.

### 7. ARP Analysis
- No ARP packets were detected in the troubleshooting capture.

## Key Learnings
- Tested basic network connectivity using ICMP.
- Analysed DNS queries and responses.
- Observed TCP connection establishment.
- Learned to identify TCP retransmissions and reset packets.
- Explored DHCP and ARP troubleshooting filters.
- Practised network troubleshooting using Wireshark.

## Conclusion
Successfully performed basic network troubleshooting tests and analysed network traffic using Wireshark.
