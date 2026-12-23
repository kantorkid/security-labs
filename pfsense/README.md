# pfSense firewall: block ICMP, allow FTP, verify with an ACK scan

**Goal:** stand up pfSense between an external attacker and an internal host, write explicit allow/deny rules, and then *prove* each rule works from the attacker side — not just assume it from the config.

**Environment:** isolated CCIA lab network. pfSense firewall, an external Kali attacker on the WAN side, and a Windows Server 2008 host on the LAN (192.168.10.15). All VMs I was authorized to test.

## Rules configured

Two WAN rules, applied in order, over pfSense's default-deny baseline:

| # | Action | Protocol | Source | Destination | Port |
|---|---|---|---|---|---|
| 1 | Block | ICMP | Kali (external) | Windows Server (192.168.10.15) | — |
| 2 | Pass | TCP | Kali (external) | Windows Server (192.168.10.15) | 21 (FTP) |

Everything else stays denied by the default WAN policy — which is the behavior the HTTP test below confirms.

## Verifying from the attacker

The point of the lab is that a rule isn't done when it's saved — it's done when you've tested it from the other side. Each rule gets its own probe.

**ICMP is blocked** — ping gets nothing back:
```
# ping -c 4 192.168.10.15
PING 192.168.10.15 (192.168.10.15) 56(84) bytes of data.
--- 192.168.10.15 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss
```

**FTP is allowed through** — an ACK scan on port 21 reports `unfiltered`:
```
# nmap -sA -Pn -p 21 192.168.10.15
PORT   STATE       SERVICE
21/tcp unfiltered  ftp
```
The ACK scan is the right tool here, and the reason is the whole point: a SYN or connect scan only tells you open/closed/filtered. An **ACK scan distinguishes filtered from unfiltered** — `unfiltered` means the firewall is *not* dropping the packet, which is exactly the claim the pass rule makes. Port 21 coming back `unfiltered` while ICMP and HTTP are dropped is direct evidence the rules are doing what they say.

**Everything else is denied** — a browser to the host's HTTP service just times out, because no rule permits port 80:
```
The connection has timed out — 192.168.10.15 took too long to respond.
```

## Takeaways

- **Default-deny plus explicit allows is the whole model.** One pass rule opened exactly port 21; nothing else needed blocking because nothing else was ever allowed. The HTTP timeout is the default policy working, not a third rule.
- **Test rules from the untrusted side, per rule.** Config review tells you what you *intended*; a probe from the attacker tells you what's *true*. The three tests map one-to-one to the three outcomes (blocked / allowed / default-denied).
- **Pick the scan that answers the question.** To prove a firewall *isn't* filtering a port, an ACK scan's `unfiltered` result is more precise than a SYN scan, which can't separate "allowed but closed" from "filtered."
- **Note:** `unfiltered` proves the firewall passes the traffic, not that an FTP service is actually listening. Confirming the service (an `ftp` connection or `nc -zv`) would be the next step for an end-to-end check.

## Note on reproduction

Run against hosts you own or are authorized to test. The target here is a private, non-routable lab address inside an instructor-provided environment.
