```
Zespół sklepu internetowego w marcu wykonał 12 wdrożeń. Trzy z nich spowodowały awarię, przywrócenie trwało kolejno 2 h, 30 min i 4 h. 
Zmiana czekała od commitu do produkcji średnio 3 dni. Policz cztery metryki DORA, zapisz je w lekcja-01/dora.md i napisz, którą metrykę zespół powinien poprawiać najpierw i dlaczego.
```

** Deployment Frequency — częstotliwość wdrożeń **
12 wdrożeń/msc
** Lead Time for Changes — czas realizacji zmiany **
Średnio 3 dni
** Change Failure Rate — odsetek nieudanych zmian **
3/12 = 0.25 -> 25%
** Failed Deployment Recovery Time — czas przywrócenia **
2h, 0.5h, 4h -> 390 minut -> 390 / 3 = 130 minut -> średni czas: 2h 10min
