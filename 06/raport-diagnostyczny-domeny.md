## Rozwiązywanie nazwy DNS
>> example.com A

;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 40521
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;example.com.			IN	A

;; ANSWER SECTION:
example.com.		129	IN	A	104.20.23.154
example.com.		129	IN	A	172.66.147.243

;; Query time: 40 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sun Dec 27 12:51:58 CET 2026
;; MSG SIZE  rcvd: 72

** Wniosek **
Nazwa domeny rozwiązuje się poprawnie.


## Ślad DNS od korzenia
>> dig +trace example.com A

;; global options: +cmd
.			86062	IN	NS	l.root-servers.net.
.			86062	IN	NS	m.root-servers.net.
.			86062	IN	NS	e.root-servers.net.
.			86062	IN	NS	c.root-servers.net.
.			86062	IN	NS	d.root-servers.net.
.			86062	IN	NS	i.root-servers.net.
.			86062	IN	NS	j.root-servers.net.
.			86062	IN	NS	g.root-servers.net.
.			86062	IN	NS	h.root-servers.net.
.			86062	IN	NS	a.root-servers.net.
.			86062	IN	NS	k.root-servers.net.
.			86062	IN	NS	f.root-servers.net.
.			86062	IN	NS	b.root-servers.net.
.			86062	IN	RRSIG	NS 8 0 518400 20270109050000 20261227040000 8763 . Cv6qjpKHxSKHovg0YUGILgTI2As7gRQbfuJq7JcNiBqKBkXc41LZNuc3 k0Yjyo//b7RRxOeBExpZvxxLJejdhen+2HN2kkyWCF5QMCJvMRYjj+Qk +i29nKSZWdXbDMj5Y5iscUNUFpK78HefSuAAE91RL61zA2EbzWONZ4K9 hzFESproAfT4twOod3XHjBuyPsTJ5PVttKQhaQWGEHLDSmeuTDlrXHCQ Yd7uSMNMz+7ekcbRCbh4o0ze5nR8jjPEP7i4uOopgRjoVpTfJK5YcyPk Z0Rp7ZHmHFwuyU2yiL4Jiwq5Rq6i8w1rouJ6tp7hUmem8F0SFGqR4K3H WFBn9A==
;; Received 1097 bytes from 127.0.0.53#53(127.0.0.53) in 4 ms

example.com.		47	IN	A	104.20.23.154
example.com.		47	IN	A	172.66.147.243
;; Received 72 bytes from 2001:7fe::53#53(i.root-servers.net) in 24 ms

** Wniosek **
Ślad DNS jest niekompletny.


## Rekordy pocztowe MX
>> dig example.com MX

;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 47174
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;example.com.			IN	MX

;; ANSWER SECTION:
example.com.		300	IN	MX	0 .

;; Query time: 40 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sun Dec 27 12:55:59 CET 2026
;; MSG SIZE  rcvd: 55

** Wniosek **
Domena nie obsługuje poczty

## Dostępność HTTP
>> curl -I http://example.com

HTTP/1.1 200 OK
Date: Sun, 27 Dec 2026 11:57:21 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Thu, 24 Dec 2026 19:13:32 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 3
cf-cache-status: HIT
CF-RAY: a70825b0bb823452-WAW
alt-svc: h3=":443"; ma=86400

** Wniosek **
Serwer HTTP odpowiada poprawnie.

## Dostępność HTTPS
>> curl -I https://example.com

HTTP/2 200 
date: Sun, 27 Dec 2026 11:59:38 GMT
content-type: text/html; charset=utf-8
server: cloudflare
last-modified: Wed, 23 Dec 2026 16:49:07 GMT
allow: GET, HEAD
accept-ranges: bytes
age: 1
cf-cache-status: HIT
cf-ray: a70829097f9170dc-WAW
alt-svc: h3=":443"; ma=86400

** Wniosek **
Serwer HTTPS odpowiada poprawnie.

<< Wniosek końcowy >>
Podstawowe rozwiązywanie DNS i dostęp do strony działają poprawnie, ale ślad DNS jest niekompletny. Domena nie obsługuje poczty.
