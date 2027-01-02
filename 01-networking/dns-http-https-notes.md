# DNS and HTTP/HTTPS Notes

Date: 2027-01-02
Domain tested: artjanta.com
Tool: Kali Linux (dig, curl)

## DNS A record
`dig artjanta.com`
- Answer: artjanta.com. 600 IN A 168.144.88.122
- Meaning: name -> IPv4 address. TTL 600 seconds (10 minutes cache).
- DNS server used: 192.168.1.1#53 (UDP) - home router/resolver, not the website server.
- Status: NOERROR

## DNS MX record
`dig artjanta.com MX`
- 10 mx1.improvmx.com.
- 20 mx2.improvmx.com.
- Meaning: mail servers for the domain. Lower number = tried first.
- TTL 3600 seconds.

## DNS TXT record
`dig artjanta.com TXT`
- SPF record present: allows amazonses.com, spf.brevo.com, spf.improvmx.com, ~all
- Site verification TXT records present (values not copied here).
- Meaning: TXT is used for SPF/DKIM/verification. SOC check: missing/weak SPF can help email spoofing.

## Nameservers
- ns01.domaincontrol.com.
- ns02.domaincontrol.com.

## HTTPS
`curl -I https://artjanta.com`
- HTTP/2 200 OK
- server: nginx
- strict-transport-security present (HSTS)
- x-frame-options: SAMEORIGIN
- x-content-type-options: nosniff
- content-security-policy present
- Meaning: site loads over TLS, security headers are set.

## HTTP
`curl -I http://artjanta.com`
- HTTP/1.1 301 Moved Permanently
- Location: https://artjanta.com/
- Meaning: plain HTTP redirects to HTTPS. Good - users are not left on unencrypted HTTP.

## SOC visibility
| Traffic | Analyst can see | Hidden |
|---|---|---|
| DNS | domain queried, record type, answer IP, TTL | - |
| HTTP | host, URL path, headers, status, content | - |
| HTTPS | destination IP, usually SNI hostname, TLS/cert info, timing/size | URL path, headers, page content |

Memory line: DNS finds, TCP connects, TLS locks, HTTP asks inside the lock.
