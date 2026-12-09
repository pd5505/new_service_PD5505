# Opis usługi medycznej i działań w GIT

## Zoptymalizowana usługa sekwencjonowania diagnostycznego

Celem usługi jest zwiększenie dostęności, skrócenie czasu oczekiwania, obniżenie kosztów i etapów
diagnostyki poprzez stworzenie zintegrowanej platformy zajmującej się diagnostyką w oparciu o sekwencjonowanie.
W ramach tej usługi należy znaleźć inwestorów i firmy zajmujące się sekwencjonowaniem.
Zbudować platformę dla klientów, przekonać lekarzy i rozbudować ofertę o diagnostykę jak największej
liczby chorób rzadkich.

W tym projekcie znajdziemy kilka ważnych plików opisujących szczegóły wdrażania projektu: 

1. opis_usługi.txt - szczegółowy opis usługi
2. plan_wdrożenia.txt - harmonogram i etapy wdrażania projektu
3. ryzyka.txt - analiza ryzyka projektu
4. ankieta_pacjentów.txt - ankieta badająca nastawienie pacjentów do nowej platformy diagnostyki medycznej
5. kampania_marketingowa.txt - opis działań reklamowych projektu
6. w folderze **images** znajduje się plik **logo_ZUSD.png**, który prezentuje logo firmy

## Jak poruszać się po repozytorium

Repozytorium zawiera łącznie 10 plików, ale tylko te wymienione powyżej zawierają treść dotyczącą
usługi medycznej. *Ważne! Nie usuwaj i nie zmieniaj reszty plików, gdyż są to pliki techniczne umożliwiające
prawidłowe działanie repozytorium*

Aby pobrać to repozytorium na swój komputer wpisz 
`git clone https://github.com/pd5505/new_service_PD5505.git`

W tym projekcie znajdują się dwie gałęzie: **main** i **marketing**. Gałąź main zawiera wszystkie pliki i jest gałęzią główną.
Gałąź marketing była używana do wstawienia plików dotyczących kampanii reklamowej, ale została scalona z gałęzią main.
Jeśli chcesz jednak przełączyć się na gałąź marketing upewnij się, że znajdujesz się na gałęzi main i wpisz 
`git switch marketing`

Aby zobaczyć opis zmian w repozytorium w skróconej formie wpisz
`git log --oneline`.
Jeśli uznasz, że chcesz przywrócić stan repozytorium z danego commita nie usuwając całkowicie zmian
wpisz:
`git revert <hasz commita, który cię interesuje>`
a jeżeli chcesz twardo przywrócić stan repozytorium i usunąć wszystko co powstało po danym commicie wpisz:
`git reset <hasz commita>`

## Polecenia użyte w projekcie

Do stworzenia repozytorium wykorzystano kilka poleceń.

* Aby dodać pliki do poczekalni użyto `git add`
- Aby commitować pliki użyto `git commit`
- Aby stworzyć nową gałąź `git branch <nazwa gałęzi>`
- Aby przełączyć się na nową gałąź `git switch`
- Aby scalić gałęzie ze sobą będąc na gałęzi main użyto `git merge <nazwa galęzi>`
- Aby połączyć się z repozytorium na GitHub użyto poleceń
```
git remote add origin git@github.com:pd5505/new_service_PD5505.git
git branch -M main
git push -u origin main
```

## Opis napotkanych problemów i ich rozwiązania

Choć jak wiadomo powszechnie:
>Nie popełnia błędów ten kto nic nie robi

to w trakcie przygotowywania nie napotkano na problemy, gdyż wszystkie kroki były dobrze wytłumaczone w podręczniku :)

## Opis trybu scalania gałęzi marketing

GIT scalił gałęzie main i marketing w trybie szybkim *fast-forward*, gdyż na gałęzi marketing dodano tylko dwa nowe pliki
i nie przełączano się wówczas na gałąź main. GIT wybrał najprostszą opcję - dodał dwa pliki do main w trybie szybkim.

W przypadku scalania z ćwiczenia **GIT_7** modyfikowaliśmy na gałęzi **test** plik z gałęzi **main*** powodując konflikt. Z tego powodu
GIT wybrał tryb trójstronny *three-way merge*, doradził co zmienić aby pozbyć się konfliktu a po wprowadzeniu odpowiednich
zmian ponownie przeprowadził *three-way merge*.

