# Carnage – PCAP Investigation
## Summary
This report analyzes a packet capture (PCAP) from the TryHackMe "Carnage" room, simulating a real-world malware infection on a corporate workstation.

The investigation shows that the victim host downloaded a ZIP archive documents.zip over HTTP from attirenepal.com. The archive contained a malicious document chart-1530076591.xls, which, once opened, triggered follow-up activity: DNS lookups to suspicious domains and outbound connections to command-and-control (C2) servers at 185.106.96.158 and 185.125.204.174.

Using Wireshark, I reconstructed the infection timeline, identified the initial download, extracted the name of the file inside the ZIP without downloading it (by reading the ZIP local file header in the HTTP stream), and collected Indicators of Compromise (IOCs) that a SOC team could use for detection and blocking. Suspicious artifacts were verified with VirusTotal.
## Tools
Wireshark, VirusTotal
## Timeline
- 2021-09-24 16:44:38 UTC – HTTP GET to attirenepal.com downloading documents.zip
- 16:45:11–16:45:30 – DNS queries to suspicious domains
- 16:45:30 – First C2 connection to 185.106.96.158
## Indicators of Compromise (IOCs)
| Type | Value | Notes |
|------|-------|-------|
| Domain | attirenepal.com | zip download |
| File | chart-1530076591.xls | inside the zip |
| IP | 185.106.96.158, 185.125.204.174 | C2 server |
## Wireshark Filters I Used
- `http.request` – find the initial ZIP download
- `frame.time >= "2021-09-24 16:45:11"` – focus on activity after the infection
- `dns` – identify suspicious domain lookups
- `tls.handshake.type == 1` – list TLS Client Hello packets to find contacted servers (SNI)
## Lessons Learned
- File names inside a ZIP archive are visible in plain text in network traffic, so analysts can identify payloads without downloading them.
- Combining HTTP, DNS and TLS filters helps rebuild an attack timeline quickly.
- IOCs (domains, IPs, file names) extracted from a PCAP can be used directly for blocking and detection rules.
