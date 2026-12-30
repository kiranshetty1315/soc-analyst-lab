# Kali Linux Basics (2026-12-30)

VM: Kali in VirtualBox, hostname GhostShell, user kali.
- eth0 10.0.2.15/24 NAT, gateway 10.0.2.2, internet OK (ping 8.8.8.8)
- eth1 192.168.56.101/24 host-only
- ss -tuln: no listening ports

## Logs
- No /var/log/auth.log; systemd journal is used (journalctl)
- wtmp / last: successful logins
- btmp: failed logins (lastb not installed)
- journalctl shows sudo use, cron sessions, kernel messages

## Failed sudo test (2026-12-30)
Generated 1 incorrect sudo password attempt and found it in journalctl:
- unix_chkpwd: password check failed for user (kali)
- pam_unix(sudo:auth): authentication failure
- sudo: 1 incorrect password attempt, COMMAND=/usr/bin/whoami
