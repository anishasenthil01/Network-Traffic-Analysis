# Lab 01 – ICMP Packet Capture and Analysis

## Objective
To capture and analyse ICMP network traffic using Wireshark.

## Tools Used
- Wireshark
- Windows PowerShell
- ICMP
- Ping command

## Practical Implementation

Executed the following command in PowerShell:

```powershell
ping 1.1.1.1 -n 4
```

Captured the network packets using Wireshark and applied the ICMP display filter.

## Observations

| Field | Result |
|---|---|
| Source IP | 192.168.31.233 |
| Destination IP | 1.1.1.1 |
| Protocol | ICMP |
| Request | Echo Request |
| Response | Echo Reply |

## Key Learnings
1. Understood ICMP packet communication.
2. Identified source and destination IP addresses.
3. Analysed Echo Request and Echo Reply.
4. Used ping to test network reachability.

## Conclusion
Successfully captured and analysed ICMP traffic using Wireshark and understood basic network connectivity testing.
