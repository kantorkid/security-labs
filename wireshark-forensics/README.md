# Network forensics with Wireshark

**Goal:** read hostile and suspicious network traffic from packet captures and reconstruct what the actor was doing — working as the defender, not the attacker.

**Environment:** Kali Linux VM; a self-generated capture plus several instructor-provided `.pcapng` artifacts.

## Simulated SYN flood

Using `hping3` to generate a SYN flood with randomized source addresses, I captured the attack and confirmed its signature in Wireshark: a flood of SYN packets from constantly changing source IPs, with the internal host unable to keep up — the classic denial-of-service pattern.

![Wireshark capture during the simulated SYN flood](images/01-synflood-capture.jpg)

## Reading the artifacts (defender's role)

Across the provided captures I worked through what each one showed:

- **Reconnaissance scan.** An ARP + mDNS sweep of the subnet identified the one live host, followed by a TCP SYN probe of port 80 — which the host refused with RST/ACK. A host-discovery-then-port-probe sequence.
- **Stealth ACK scan.** An `nmap -sA` across hundreds of ports, deliberately avoiding SYN packets to slip past simple detection. Every port replied RST, revealing that none were firewalled — the attacker was mapping what a firewall *wasn't* protecting.
- **Data exfiltration over TFTP.** A file transfer over TFTP (UDP) leaving a host. I identified both endpoints by IP and MAC, recovered the filename from the first packet, and noted the whole file could be reassembled directly in Wireshark.
- **Cleartext credential capture over Telnet.** Because Telnet is unencrypted, following the TCP stream exposed the login and password in plaintext — the textbook reason Telnet was replaced by SSH.

## Takeaways

- Each capture tells a story if you read it in order: who spoke first, who answered, and what that exchange was trying to learn or move.
- The recurring lesson across the artifacts is **cleartext is fatal** — TFTP and Telnet handed up filenames and credentials with no effort. TLS/SSH/SFTP exist for exactly this.
- Being able to recognize a scan's fingerprint (ACK vs. SYN, ARP sweeps, RST patterns) is what lets a defender tell reconnaissance from normal traffic early, before the follow-on attack.
