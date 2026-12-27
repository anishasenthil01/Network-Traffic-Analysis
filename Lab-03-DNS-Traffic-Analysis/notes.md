# Lab 03 – DNS Traffic Analysis

## Objective
To capture and analyse DNS queries and responses using Wireshark.

## Tools Used
- Wireshark
- Windows PowerShell

## Command Used
nslookup google.com

## Wireshark Display Filters
- dns
- dns.flags.response == 0
- dns.flags.response == 1

## Observations
- DNS Query: The client requests the IP address of a domain.
- DNS Response: The DNS server returns the requested DNS information.
- A Record: Used to obtain an IPv4 address.
- AAAA Record: Used to obtain an IPv6 address.

## Key Learnings
- Understood how DNS resolves domain names.
- Identified DNS queries and responses.
- Learned to inspect DNS records using Wireshark.
