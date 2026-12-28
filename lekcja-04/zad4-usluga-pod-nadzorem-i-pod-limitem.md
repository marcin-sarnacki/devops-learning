## Utworzyłem użytkownika systemowego kurs-service i usługę kurs-secure.

** Zabezpieczenie             | Ustawienie            | Weryfikacja **
`Limit pamięci`               | MemoryMax=100M        | systemctl show kurs-secure -p MemoryMax
`Limit CPU`                   | CPUQuota=20%          | systemctl show kurs-secure -p CPUQuotaPerSecUSec
`Prywatny katalog`            | /tmp | PrivateTmp=yes | sudo grep " /tmp " /proc/1193/mountinfo
`Zakaz podnoszenia uprawnień` | NoNewPrivileges=yes   | systemctl show kurs-secure -p NoNewPrivileges
