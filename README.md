

# Carnage – PCAP Investigation
## Summary

## Tools
Wireshark, Virustotal
## Timeline
- 2021-09-24 16:44:38 UTC – HTTP GET to <domain> downloading <file>.zip
- ... – DNS queries to suspicious domains
- ... – First C2 connection to <IP>
## Indicators of Compromise (IOCs)
| Type | Value | Notes |
|------|-------|-------|
| Domain | ... | zip download |
| File | ... | inside the zip |
| IP | ... | C2 server |
## Wireshark Filters I Used
timeframe,http and tls 
## Lessons Learned
that you can see the name of the zip file without downloding
it into your computer