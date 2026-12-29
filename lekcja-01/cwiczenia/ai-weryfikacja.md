# tree --du -h

ChatGPT:
rozmiar katalogów
Pokazuje rozmiar poszczególnych katalogów wraz z zawartością. -h przedstawia rozmiary w czytelnych jednostkach, np. KB i MB

Help:
Compute size of directories by their contents.

Man:
For each directory report its size as the accumulation of sizes of all its files and sub-directories (and their files, and so on).  The total amount of used space  is  also
given in the final report (like the 'du -c' command.) This option requires tree to read the entire directory tree before emitting it, see BUGS AND NOTES below.  Implies -s.

# tree --inodes

ChatGPT:
identyfikatory plików
Wyświetla numery inode. Są to identyfikatory obiektów systemu plików, które pozwalają odróżniać pliki nawet wtedy, gdy mają takie same nazwy.

Help:
Print inode number of each file.

Man:
Prints the inode number of the file or directory


# tree --dirsfirst

ChatGPT:
katalogi na początku
Sortuje wynik tak, aby najpierw pokazać katalogi, a później pliki.

Help:
List directories before files (-U disables).

Man:
List directories before files. This is a meta-sort that alters the above sorts.  This option is disabled when -U is used.

# tree -D

ChatGPT:
daty modyfikacji
Wyświetla datę i czas ostatniej modyfikacji każdego pliku i katalogu.

Help:
Print the date of last modification or (-c) status change.

Man:
Print the date of the last modification time or if -c is used, the last status change time for the file listed.

# tree --filelimit 5 
tree --filelimit 5
ChatGPT:
limit liczby wpisów
Nie schodzi do katalogów, które zawierają więcej niż 5 wpisów. Przydatne w dużych strukturach katalogów.

Help:
Do not descend dirs with more than # files in them.

Man:
Do not descend directories that contain more than # entries.
