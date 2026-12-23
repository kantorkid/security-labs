# WEP vs. WPA2: key recovery and traffic decryption

**Goal:** recover the keys from a WEP-protected and a WPA2-protected wireless capture, decrypt each in Wireshark, and compare how much the two protocols actually protect.

**Environment:** Kali Linux VM, working from two instructor-provided packet captures (`lab5wep-demo.cap` and `lab5wpa2-demo.cap`).

## WEP

WEP's weakness is statistical: with enough captured initialization vectors (IVs), the key falls out of the math. Aircrack-ng recovered the 40-bit key for the target network from ~19,700 IVs **in about two seconds**, testing 231 candidate keys.

![WEP key recovered by Aircrack-ng](images/01-wep-key-recovered.jpg)

Loading that key into Wireshark's 802.11 decryption settings transformed the capture. Before decryption, ~50% of packets were unreadable "data"; after, that dropped sharply and HTTP, FTP, DNS, TLS, SMB and more became visible — including readable content carried over the unencrypted application protocols.

## WPA2

WPA2 has no equivalent statistical break — AES-CCMP holds. The attack is instead against the **password**, offline, using the captured 4-way handshake.

![WPA2 capture before decryption — mostly opaque](images/02-wpa2-before-decrypt.jpg)

Against the RockYou wordlist, the passphrase (`password`) fell after **16 guesses**. That's not a weakness in WPA2 — it's a weak password. A long, random passphrase would have left the same dictionary attack running for years.

![WPA2 passphrase recovered from the handshake](images/03-wpa2-key-recovered.jpg)

With the passphrase set in Wireshark, undissected data dropped from 24.1% of packets to 0.9%, and thousands of TCP/HTTP/TLS packets resolved.

![WPA2 capture after decryption — protocols resolved](images/04-wpa2-after-decrypt.jpg)

## The comparison that matters

| | WEP | WPA2-Personal |
|---|---|---|
| What broke | The protocol itself (RC4 + weak IVs) | The password, not the crypto |
| Effort | ~2 seconds, no wordlist | 16 guesses here; unbounded against a strong passphrase |
| Fix | Can't be fixed — retire it | Use a long random passphrase; move to WPA3 |

Both captures ended up decrypted, but for opposite reasons. WEP is broken by design. WPA2 was only broken because the password was guessable — with a strong one, the same attack fails.

## Takeaways

- Disable WEP and TKIP entirely; they offer essentially no protection.
- WPA2-AES is sound, but its security rests entirely on passphrase strength. Enforce long, random passphrases and move to WPA3 where supported.
- Even after the wireless layer is broken, TLS stayed protected — a clean demonstration of why defense-in-depth and HTTPS matter regardless of the network.
