# SOC Lab Subnet Design

Parent network: 192.168.10.0/24, divided into four /26 subnets.

| Subnet | Network | Usable range | Broadcast | Gateway | Hosts |
|---|---|---|---|---|---|
| Users | 192.168.10.0/26 | .1 - .62 | .63 | .1 | 62 |
| SOC servers (Wazuh) | 192.168.10.64/26 | .65 - .126 | .127 | .65 | 62 |
| Endpoints | 192.168.10.128/26 | .129 - .190 | .191 | .129 | 62 |
| Management / guest | 192.168.10.192/26 | .193 - .254 | .255 | .193 | 62 |

## Why separate subnets?
Separate by trust level. Guest/test machines should not directly reach
the Wazuh server or users. Subnets separate, router connects,
firewall rules block or allow.

## Lab check (2026-12-30)
- Kali Linux VM in VirtualBox: eth0 10.0.2.15/24 (NAT, internet OK, ping 8.8.8.8 success)
- eth1 192.168.56.101/24 (host-only)
- Subnetting: 10 questions, about 9/10
