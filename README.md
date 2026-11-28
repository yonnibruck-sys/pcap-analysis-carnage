

# Carnage – PCAP Investigation
## Summary
This report analyzes a packet capture (PCAP) from the TryHackMe "Carnage" room, simulating a real-world malware infection on a corporate workstation.

The investigation shows that the victim host downloaded a ZIP archive documents.zip over HTTP from attirenepal.com. The archive contained a malicious document chart-1530076591.xls, which, once opened, triggered follow-up activity: DNS lookups to suspicious domains and outbound connections to command-and-control (C2) servers at 185.106.96.158 and 185.125.204.174.

Using Wireshark, I reconstructed the infection timeline, identified the initial download, extracted the name of the file inside the ZIP without downloading it (by reading the ZIP local file header in the HTTP stream), and collected Indicators of Compromise (IOCs) that a SOC team could use for detection and blocking. Suspicious artifacts were verified with VirusTotal.
## Tools
Wireshark, Virustotal
## Timeline
- 2021-09-24 16:44:38 UTC – HTTP GET to attirenepal.com downloading documents.zip
- 16:45:11–16:45:30 – DNS queries to suspicious domains
- ... – First C2 connection to 185.106.96.158
## Indicators of Compromise (IOCs)
| Type | Value | Notes |
|------|-------|-------|
| Domain | attirenepal.com | zip download |
| File | chart-1530076591.xls | inside the zip |
| IP | 185.106.96.158, 185.125.204.174 | C2 server |
## Wireshark Filters I Used
(frame.time >= 2021-09-24 16:45:11) ,http and tls.handshake.type == 1
## Lessons Learned
that you can see the name of the zip file without downloשding
it into your computer
