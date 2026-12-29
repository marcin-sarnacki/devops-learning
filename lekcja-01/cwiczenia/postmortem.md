```
Jest piątek, 17:40. Programiści sklepu internetowego kończą nową wersję aplikacji: na ich laptopach wszystko działa. O 22:00 dwuosobowy dział utrzymania (ang. operations) 
wgrywa ją na serwer produkcyjny — w nocy, bo wtedy jest najmniej klientów. O 22:35 aplikacja nie startuje, w logach widać komunikat o brakującej bibliotece. 
O 23:10 programiści odpisują: „u mnie działa”.
To zdanie jest prawdziwe — na laptopie programisty od dwóch lat leży ręcznie doinstalowana biblioteka, o której nikt nie pamięta. Problem polega na tym, że wiedza o środowisku, 
w którym kod naprawdę działa, nigdzie nie została zapisana. Sklep wraca o 2:00 po ręcznej poprawce na serwerze, której nikt nie zapisał. 
W poniedziałek zaczyna się szukanie winnego, a następne wdrożenie zespół odkłada o trzy tygodnie. Zbierze się w nim pięćdziesiąt zmian zamiast pięciu, 
więc będzie jeszcze bardziej ryzykowne.
```

# Postmortem.

** 1. Podsumowanie ** 
	Aplikacja sklepu internetowego przestała działać po wdrożeniu produkcyjnym. U progamistów aplikacja działała - na serwerze - nie.
** 2. Wpływ ** 
	Problem dotknął klientów sklepu, nie mogli zalogować się do sklepu.
** 3. Oś czasu ** 
	17:40 - koniec pracy nad nową wersją sklepu.
	22:00 - wgranie na serwer produkcyjny
	22:35 - aplikacja nie startuje, w logach widać komunikat o brakującej bibliotece
	23:10 - programiści odpisują: „u mnie działa”
	 2:00 - Sklep wraca po ręcznej poprawce na serwerze
** 4. Przyczyny **
	Brakująca biblioteka na serwerze.
** 5. Co zadziałało **
	Przejrzenie logów błędów pozwoliło na zdiagnozowanie problemu	
** 6. Działania naprawcze **
	Ręczne doinstalowanie biblioteki na serwerze
** 7. Czego się nauczyliśmy **
	Podczas wdrożeń warto zapisywać wcześniejsze działania na środowisku testowym oraz wypisywać biblioteki które podpieliśmy pod aplikację.
