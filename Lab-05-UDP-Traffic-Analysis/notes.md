# Lab 05 – UDP Traffic Analysis

## Objective
To capture and analyse UDP traffic using Wireshark.

## Tools Used
- Wireshark
- Windows PowerShell

## Command Used
`nslookup google.com`

## Display Filters
- `udp`
- `dns && udp`
- `udp.srcport == 53524 && udp.dstport == 53`
- `udp.srcport == 53 && udp.dstport == 53524`

## Observations
- DNS query used UDP source port 53524 and destination port 53.
- DNS response used source port 53 and destination port 53524.
- Both packets had Transaction ID `0x0001`.
- DNS commonly uses UDP for queries.

## Key Learnings
- Understood connectionless communication.
- Identified UDP source and destination ports.
- Matched DNS queries and responses using Transaction IDs.
- Learned the difference between TCP and UDP.
