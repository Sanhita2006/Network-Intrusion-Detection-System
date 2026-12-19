# Network Intrusion Detection System (NIDS)

## Project Overview
This project uses Suricata 8.0.9 on Windows to monitor network traffic and detect ICMP Echo Request packets.

## Tools
- Suricata 8.0.9
- Npcap
- Windows PowerShell

## Custom Detection Rule
alert icmp any any -> any any (msg:"LOCAL TEST - ICMP traffic detected"; itype:8; sid:1000001; rev:1;)

## Testing
Test command: ping -n 4 1.1.1.1
Suricata successfully generated four alerts for four ICMP Echo Request packets.

## Files
- local.rules: Custom ICMP detection rule.
- README.md: Project documentation.

## Disclaimer
For educational use and authorized network monitoring only.
