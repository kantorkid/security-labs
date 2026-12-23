# EternalBlue on Windows Server 2008 R2

**Goal:** exploit a known SMB vulnerability (MS17-010) on an authorized Windows Server 2008 R2 lab VM, get a session, and confirm what level of access it gave.

**Environment:** isolated CCIA lab network. Kali Linux attacker and a Windows Server 2008 R2 target, both VMs I was authorized to test.

## Approach

1. **Recon.** A service scan of the target confirmed SMB (port 445) open and the host identifying as Windows Server 2008 R2 — a version in range for MS17-010.
2. **Confirm the weakness.** Metasploit's MS17-010 check reported the host as likely vulnerable before I attempted anything.
3. **Exploit.** Ran the MS17-010 module against the target.
4. **Confirm access.** Verified the session landed on the right host and what privileges it carried.

![Service scan confirming SMB open on Windows Server 2008 R2](images/01-service-scan.jpg)

![MS17-010 check reporting the host as likely vulnerable](images/02-vuln-check.jpg)

![Session opened on the target](images/03-session-opened.jpg)

![Host and OS details read from the session](images/04-sysinfo.jpg)

## What actually happened

The interesting part wasn't the exploit — it was that it failed twice first.

- **The target address in the assignment was wrong.** My first checks reported the host unreachable. Re-scanning showed SMB answering on a different address than the one I'd been given, so I corrected the target and the vulnerability check then succeeded.
- **The callback address was wrong too.** The first exploit attempt failed because the handler couldn't bind to the listener address I'd set. Correcting the local address to the attacker's actual interface fixed it, and the next run returned a session.

The session landed as `SYSTEM` on the Windows Server 2008 R2 host — full control.

## Takeaways

- MS17-010 gives an unauthenticated attacker `SYSTEM` on an unpatched host. It's the vulnerability behind WannaCry and NotPetya, and it's still found on forgotten machines.
- **Defensively:** patch or retire anything still exposing SMBv1; segment and firewall SMB so it never crosses trust boundaries; and watch for the exploit's noisy signature (the Snort/Splunk lab in this repo is the other half of that story).
- **Process:** don't trust a handed-you target blindly. Both failures here came from a wrong address, not a wrong technique — verifying each assumption against a fresh scan is what got it working.

## Note on reproduction

This write-up describes what I did and found at a case-study level, not a copy-paste runbook. The specific module names and parameters are standard and documented in Metasploit. Only run this against systems you own or are explicitly authorized to test.
