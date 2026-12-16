# Ports and protocols I keep mixing up

The port number is the easy part. The exam usually asks what makes the protocol the secure one, so that is the column I actually study.

| Port | Protocol | What it does | What makes it the secure choice |
| --- | --- | --- | --- |
| 443 | HTTPS | web traffic over TLS | the whole HTTP conversation is encrypted and the certificate proves you are talking to the right server |
| 22 | SSH | encrypted remote shell and file copy | it replaces telnet on 23, which sent the password in clear text; keys instead of passwords |
| 53 | DNS | turns names into addresses | plain DNS is unencrypted and easy to spoof; DoH wraps it in HTTPS, DoT wraps it in TLS, and DNSSEC signs the answers |
| 3389 | RDP | remote desktop into Windows | the session is encrypted, but it is a favourite target, so it belongs behind a VPN or a gateway and never open to the internet |
| 445 | SMB | Windows file sharing | signing and encryption stop tampering and relay attacks; SMBv1 is the one to turn off, WannaCry spread through it |

Things I got wrong before:

- 53 is DNS for both TCP and UDP. DoH still uses 443. DoT has its own port, 853.
- HTTPS being secure only means the transport is. A bad app on 443 is still a bad app, which is why the WAF exists.
- RDP being encrypted does not make it safe to expose. Encryption does not stop someone guessing the password.
- SSH on 22 with password login is weaker than SSH on 22 with keys only. The port number is not the security control.

Quick way I remember the pairs: telnet 23 to ssh 22, http 80 to https 443, and anything for file sharing or remote desktop stays off the internet.
