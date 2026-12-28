** ================================= INTERFEJS SIECIOWY =================================== **

## Polecenie
ip addr

## Wynik
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:9d:a0:55 brd ff:ff:ff:ff:ff:ff
    altname enx0800279da055
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s3
       valid_lft 79963sec preferred_lft 69163sec
    inet6 fd17:625c:f037:2:a00:27ff:fe9d:a055/64 scope global dynamic mngtmpaddr proto kernel_ra
       valid_lft 86202sec preferred_lft 14202sec
    inet6 fd17:625c:f037:2:751b:f61c:c59f:26d3/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 86202sec preferred_lft 14202sec
    inet6 fe80::b18f:c6bc:22f3:a7f7/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 0e:0c:97:48:40:18 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever

lo: 127.0.0.1/8
    MAC: 00:00:00:00:00:00

enp0s3: 10.0.2.15/24
    MAC: 08:00:27:9d:a0:55

docker0: 172.17.0.1/16
    MAC: 0e:0c:97:48:40:18
    Stan: DOWN

## Komentarz

lo – interfejs komunikacji wewnętrznej maszyny.
enp0s3 – główny interfejs sieciowy Debiana.
docker0 – wirtualny interfejs Dockera, obecnie nieaktywny.

** ================================= TABLICA ROUTINGU =================================== **

## Polecenie
ip route

## Wynik
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 1002
10.0.2.0/24 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 1002
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
marcin@debian-devops:~/devops-learning/05$

## Komentarz
default via 10.0.2.2 – brama domyślna.
10.0.2.0/24 – lokalna sieć obsługiwana przez interfejs enp0s3.
172.17.0.0/16 – sieć Dockera, obecnie nieaktywna.

** ================================ PUBLICZNY ADRES IP ================================== **

## Polecenie
curl -4 https://ifconfig.me

## Wynik
87.199.156.177

## Komentarz
Publiczny adres to 87.199.156.177

** =============================== NASŁUCHUJĄCE GNIAZDA ================================= **

## Polecenie
sudo ss -tulpn

## Wynik
Netid                  State                   Recv-Q                  Send-Q                                                              Local Address:Port                                     Peer Address:Port                  Process
udp                    UNCONN                  0                       0                                                                       10.0.2.15:68                                            0.0.0.0:*                      users:(("dhcpcd",pid=1021,fd=3))
udp                    UNCONN                  0                       0                                           [fd17:625c:f037:2:a00:27ff:fe9d:a055]:546                                              [::]:*                      users:(("dhcpcd",pid=1074,fd=3))
udp                    UNCONN                  0                       0                                          [fd17:625c:f037:2:751b:f61c:c59f:26d3]:546                                              [::]:*                      users:(("dhcpcd",pid=987,fd=3))
udp                    UNCONN                  0                       0                                              [fe80::b18f:c6bc:22f3:a7f7]%enp0s3:546                                              [::]:*                      users:(("dhcpcd",pid=968,fd=3))
tcp                    LISTEN                  0                       128                                                                       0.0.0.0:22                                            0.0.0.0:*                      users:(("sshd",pid=726,fd=6))
tcp                    LISTEN                  0                       128                                                                          [::]:22                                               [::]:*                      users:(("sshd",pid=726,fd=7))


## Komentarz
SSH nasłuchuje na porcie tcp22 na IPv4 i IPv6
