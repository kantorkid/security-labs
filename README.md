# Security Labs

Hands-on offensive-security and network-defense exercises from my M.S. Cybersecurity coursework at Old Dominion University (CYSE 601, Ethical Hacking). Each lab is written up as a short case study: what I set out to do, how I did it, what I found, and what I'd take into a real engagement.

All work was done in an **isolated, instructor-provided lab network** (the CCIA environment) against **virtual machines I was authorized to test**. Nothing here was run against systems I don't own or wasn't given permission to assess. The target IPs are private, non-routable lab addresses.

## Labs

| Lab | Focus | Tools |
|---|---|---|
| [EternalBlue on Windows Server 2008 R2](eternalblue/) | Exploitation of a known SMB vulnerability (MS17-010) | Nmap, Metasploit |
| [pfSense firewall rules](pfsense/) | Block ICMP, allow FTP, and verify each rule from the attacker side | pfSense, Nmap (ACK scan) |
| [Snort → Splunk detection pipeline](snort-splunk/) | Intrusion detection and log forwarding | Snort, Splunk Universal Forwarder |
| [WEP vs. WPA2 analysis](wifi-cracking/) | Wireless key recovery and traffic decryption | Aircrack-ng, Wireshark |
| [Network forensics with Wireshark](wireshark-forensics/) | Reading hostile traffic from packet captures | Wireshark, hping3 |

## What these show

- I can move through the full loop on a target: reconnaissance, identifying a weakness, exploiting it, and confirming access.
- I troubleshoot when something fails rather than stopping at the first error — two of these labs only worked after I found and corrected a bad configuration.
- I work both sides: building and verifying defenses (pfSense rules, Snort/Splunk) as well as using the same tools offensively.

## Why these tools and targets are old

Windows Server 2008, WEP, and MS17-010 are long obsolete. They're used here deliberately: they're safe, legal teaching targets with well-understood behavior, which makes them good for demonstrating a technique end to end. The findings and defensive recommendations in each write-up are written for current systems.

---

*Jake Kantor — [jakekantor.io](https://www.jakekantor.io) · M.S. Cybersecurity (AI Security), Old Dominion University*
