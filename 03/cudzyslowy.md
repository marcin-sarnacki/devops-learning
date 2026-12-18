## Cel zadania

Sprawdzenie różnic w działaniu poleceń Bash wykonywanych z cudzysłowami i bez nich. Eksperymenty przeprowadzono na katalogach zawierających spacje oraz zmiennej zawierającej znak `*`.

## 1. Katalog zawierający spację – cd

Utowrzyłem katalog `ls test`, wnioski:

Bez cudzysłowów Bash potraktował `ls` i `test` jako dwa osobne argumenty. Polecenie `cd` nie mogło wejść dokatalogu.

Z cudzysłowami cała nazwa została potraktowana jako jeden argument i zmiana katalogu zakończyła się powodzeniem.

## 2. Zmienna zawierająca znak gwiazdki – echo

Utworzyłem zmienną `NAZWA="jakisPlik*"`
W katalogu utworzyłem trzy pliki: `jakisPlik1.txt`, `jakisPlik2.txt`, `jakisPlik3.txt`.

Wnioski przy odczytaniu zmiennej:
** === Bez cudzysłowów ===**
**Polecenie:** `echo $NAZWA`
**Wynik:** `jakisPlik1.txt jakisPlik2.txt jakisPlik3.txt`

** === Z cudzysłowami: ===**
**Polecenie:** `echo "$NAZWA"`
**Wynik:** `jakisPlik*`

Bez cudzysłowów Bash rozwinął znak * do nazw pasujących plików. Z cudzysłowami gwiazdka pozostała zwykłym znakiem tekstu.

## 3. Usuwanie plików – rm

**Bez cudzysłowów:**
rm $NAZWA
Wynik: usunięto trzy pliki pasujące do wzorca `jakisPlik*`.

**Z cudzysłowami:**
rm "$NAZWA"
Wynik:
rm: cannot remove 'jakisPlik*': No such file or directory

Bez cudzysłowów Bash rozwinął gwiazdkę i przekazał do `rm` nazwy trzech plików. Z cudzysłowami przekazał dosłowną nazwę `jakisPlik*`, która nie istniała.

## 4. Tworzenie katalogów – mkdir

**Bez cudzysłowów:**
mkdir nowy katalog

Wynik: utworzono dwa katalogi: `nowy` oraz `katalog`.

**Z cudzysłowami:**
mkdir "nowy katalog"

Wynik: utworzono jeden katalog o nazwie `nowy katalog`.

Bez cudzysłowów Bash potraktował tekst rozdzielony spacją jako dwa argumenty. Polecenie wykonało się poprawnie, ale rezultat był inny od zamierzonego.

## 5. Tworzenie plików – touch

**Bez cudzysłowów:**
touch jakis plik.txt
Wynik: utworzono dwa pliki: `jakis` oraz `plik.txt`.

**Z cudzysłowami:**
touch "jakis plik.txt"
Wynik: utworzono jeden plik o nazwie `raport końcowy.txt`.

Cudzysłowy sprawiły, że cała nazwa została potraktowana jako jeden argument.

## Wnioski końcowe

Cudzysłowy w Bash chronią tekst przed niepożądanym podziałem na argumenty oraz rozwijaniem znaków specjalnych, takich jak `*`.

Szczególnie groźna może być sytuacja przy użyciu polecenia rm - możemy nieświadomie usunąć pliki, których usunąć nie chcieliśmy.
