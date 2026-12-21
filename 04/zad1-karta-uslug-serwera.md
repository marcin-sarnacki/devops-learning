## Usługa               | Autostart | Restart    | Pamięć    | Cel
` ssh                `  | true      | on-failure | 9261056   | multi-user.target
` cron               `  | true      | on-failure | 475136    | multi-user.target
` systemd-timesyncd  `  | true      | always     | 2334720   | sysinit.target
` systemd-journald   `  | static    | always     | 12079104  | sysinit.target, systemd-journal-flush.service, initrd-switch-root.target
` systemd-logind     `  | static    | always     | 2080768   | multi-user.target

*========================= OPISY USŁUG =========================*
** ssh - umożliwia zdalne logowanie do serwera i operacje na nim. **
** cron - uruchamia zaplanowane zadania automatycznie zgodnie z harmonogramem. **
** systemd-timesyncd - synchronizuje zegar systemowy z serwerami **
** systemd-journald - zabiera i zapisuje logi systemowe oraz komunikaty usług zarządzanych przez systemd. **
** systemd-logind - zarządza sesjami użytkowników, logowaniem i wylogowywaniem oraz obsługą miejsc logowania. **


## [Unit]
** systemctl cat ssh: **
	Description=OpenBSD Secure Shell server
	Documentation=man:sshd(8) man:sshd_config(5)
	After=network.target nss-user-lookup.target auditd.service
	ConditionPathExists=!/etc/ssh/sshd_not_to_be_run

** systemctl cat cron **
	Description=Regular background program processing daemon
	Documentation=man:cron(8)
	After=remote-fs.target nss-user-lookup.target
