##192.168.50.77/26 
01001101
`01`000000 -> 192.168.50.64 - Adres sieci
192.168.50.65 - pierwszy host
`01`111111 -> 192.168.50.127 - Broadcast
192.168.50.126 - ostatni host
128-64-2=62 - liczba hostów

##10.10.10.200/25
11001000
`1`0000000 -> 10.10.10.128 - Adres sieci
10.10.10.129 - pierwszy host
`1`1111111 -> 10.10.10.255 - Broadcast
10.10.10.254 - ostatni host
256-128-2=126 - liczba hostów

##172.16.5.130/23
00000101.10000010
`0000010`0.00000000 -> 172.16.4.0 - Adres sieci
172.16.4.1 - pierwszy host
`0000010`1.11111111 -> 172.16.5.255 - Broadcast 
172.16.5.254 - ostatni host
2 * 256 - 2 = 510 - liczba hostów

##192.0.2.9/30
00001001
`000010`00 -> 192.0.2.8 - Adres sieci
192.0.2.9 - pierwszy host
`000010`11 -> 192.0.2.11 - Broadcast
192.0.2.10 - ostatni host
2 - liczba hostów

** Podział na podsieci **
## podział 192.168.200.0/24 na 8 podsieci
2^n = 8 -> 2^3 = 8

24 + 3 = 27 - nowy prefix

192.168.200.0/27
`000`0000 -> 11100000 = 224 -> 256 - 224 = 32

32 - wielkość bloku w 4 oktecie

## Adres sieci		| Pierwszy host	  | Ostatni host    | Broadcast
192.162.200.0/27		.1		.30		.31
.0
.32
.64
.96
.128
.160
.190
.192
.224				.225		.254		.255	
	  
32 * 8 = 256

## podział 10.50.0.0/16 na 4 podsieci
2^n = 4 -> n=2

16 + 2 = 18 - nowy prefix

`00`000000.00000000 -> 11000000.00000000 = 192 -> 256 - 192 = 64
64 - wielkość bloku w 3 oktecie

10.50.../18
.0.0
.64.0
.128.0
.192.0

## Adres sieci          | Pierwszy host   | Ostatni host    | Broadcast
10.50.0.0			.0.1		63.254		63.255
10.50.64.0			.64.1		127.254		127.255
10.50.128.0			.128.1		191.254		191.255
10.50.192.0			.192.1		255.254		255.255
64 * 4 = 256
