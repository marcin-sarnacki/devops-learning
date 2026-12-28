## Sposób zatrzymania  |  Stan końcowy    |  Restart

`systemctl stop`       | inactive (dead)  | Nie

`SIGTERM`              | inactive (dead)  | Nie

`SIGKILL`              | active (running) | Tak

## Wnioski

Eksperyment potwierdził, że sposób zakończenia procesu ma wpływ na zachowanie systemd.
SIGTERM umożliwia prawidłowe zakończenie procesu. W przypadku systemctl stop systemd dodatkowo traktuje zatrzymanie jako zamierzone działanie administratora.
SIGKILL natychmiast kończy proces i systemd rozpoznaje to jako awarię (result 'signal'). Zgodnie z dyrektywą Restart=on-failure usługa zostaje ponownie uruchomiona po 5 sekundach.

