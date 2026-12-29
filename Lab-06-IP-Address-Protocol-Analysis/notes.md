# Lab 06 – IP Address & Protocol Analysis

## Objective
To analyse IP addresses, IPv4 packet details, ICMP and ARP protocols using Wireshark.

## Tools Used
- Wireshark
- Windows PowerShell

## Commands Used
```powershell
ping 8.8.8.8 -n 4
```

## Display Filters
- `icmp`
- `arp`
- `arp.opcode == 1`
- `arp.opcode == 2`

## 1. IPv4 and ICMP Analysis

### Echo Request
- Source IP: `10.118.98.138`
- Destination IP: `8.8.8.8`
- TTL: `128`
- Protocol: ICMP (1)

### Echo Reply
- Source IP: `8.8.8.8`
- Destination IP: `10.118.98.138`
- TTL: `117`

### IPv4 Packet Details
- Header Length: 20 bytes
- Total Length: 60 bytes
- ICMP Data Length: 32 bytes

## 2. ARP Analysis

### ARP Request (Opcode 1)
- Sender IP: `10.118.98.3`
- Sender MAC: `d6:29:c0:41:0b:1f`
- Target IP: `10.118.98.138`
- Target MAC: `00:00:00:00:00:00`

### ARP Reply (Opcode 2)
- Sender IP: `10.118.98.138`
- Sender MAC: `04:ec:d8:f8:9d:2d`
- Target IP: `10.118.98.3`
- Target MAC: `d6:29:c0:41:0b:1f`

## Key Learnings
- Analysed source and destination IP addresses.
- Understood IPv4 TTL and packet length.
- Identified ICMP protocol number.
- Understood ARP request and reply operations.
- Learned how ARP resolves IP addresses into MAC addresses.
- Analysed network packets using Wireshark.

## Conclusion
Successfully captured and analysed IPv4, ICMP and ARP traffic using Wireshark.
