## Zadanie 3.3

** Oba strumienie na ekranie: **

ls test-cudzyslowy nieistniejacy-katalog
```Wynik: Lista z istniejącego katalogu i komunikat błędu na ekranie```

** Wyniki do pliku, błędy na ekranie: **

ls test-cudzyslowy nieistniejacy-katalog > wyniki.txt
```Wynik: Lista z istniejącego katalogu w pliku wyniki.txt i komunikat błędu na ekranie```

** Wyniki na ekranie, błędy do pliku: **

ls test-cudzyslowy nieistniejacy-katalog 2> bledy.txt
```Wynik: Lista z istniejącego katalogu na ekranie i komunikat błędu w pliku bledy.txt```

** Oba strumienie na ekranie: **

ls test-cudzyslowy nieistniejacy-katalog &> wszystko.txt
```Wynik: Wynik i błędy do pliku```


** Wnioski **
Wszystkie strumienie których nie przekierujemy do pliku wyświetlą się na ekranie terminala.
