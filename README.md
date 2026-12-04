# Szablon prezentacji pracy dyplomowej WEAiI

Szablon Beamera odwzorowuje identyfikację wizualną z prezentacji PowerPoint
WEAiI: format 16:9, trzy logotypy w górnym pasie, niebieską linię oraz stopkę
Politechniki Opolskiej i WEAiI. Struktura projektu i sposób konfiguracji są
zgodne z repozytorium
[EduKowol/SZABLON-Pracy-Dyplomowej](https://github.com/EduKowol/SZABLON-Pracy-Dyplomowej),
dzięki czemu oba szablony można wykorzystywać w podobny sposób.

## Spis treści

- [Szybki start](#szybki-start)
- [Kompilacja lokalna w Windows](#kompilacja-lokalna-w-windows)
  - [Bezpośrednio przez LuaLaTeX](#bezpośrednio-przez-lualatex)
  - [Automatycznie przez latexmk](#automatycznie-przez-latexmk)
- [Kompilacja online](#kompilacja-online)
  - [Przekroczenie czasu kompilacji w Overleaf](#przekroczenie-czasu-kompilacji-w-overleaf)
- [Najważniejsze elementy](#najważniejsze-elementy)
- [Język i typ pracy](#język-i-typ-pracy)
- [Ostatni slajd](#ostatni-slajd)
- [Rysunki, tabele i kod na slajdach](#rysunki-tabele-i-kod-na-slajdach)
- [Polskie znaki w listingach](#polskie-znaki-w-listingach)
- [Tworzenie nowej sekcji](#tworzenie-nowej-sekcji)
- [Czysta paczka startowa](#czysta-paczka-startowa)
- [Konfiguracja TeXstudio](#texstudio)
  - [Bibliografia w TeXstudio](#bibliografia-w-texstudio)
- [Dobre praktyki](#dobre-praktyki)

## Szybki start

Jeśli zaczynasz pracę z szablonem, wybierz [paczkę basic](dist/szablon-prezentacji-weaii-basic.zip).
Nadaje się do kompilacji lokalnej i online.

1. Rozpakuj paczkę na komputerze lub zaimportuj ZIP do Overleaf.
2. Uzupełnij dane w `config/metadata.tex`.
3. Zastąp treści demonstracyjne w katalogu `sections/`.
4. Skompiluj `main.tex` przez LuaLaTeX.

## Kompilacja lokalna w Windows

### Bezpośrednio przez LuaLaTeX

Zainstaluj MiKTeX. Do bezpośredniej kompilacji LuaLaTeX i uruchamiania Bibera
nie potrzebujesz Perla. Otwórz terminal w katalogu zawierającym `main.tex`
i uruchom:

```text
lualatex main.tex
lualatex main.tex
```

Drugi przebieg aktualizuje agendę i odwołania. Jeśli prezentacja korzysta z
bibliografii lub cytowań, wykonaj pełną sekwencję:

```text
lualatex main.tex
biber main
lualatex main.tex
lualatex main.tex
```

Gotowy plik `main.pdf` znajdziesz obok `main.tex`. W TeXstudio wybierz
LuaLaTeX jako kompilator. Dyrektywa w `main.tex` paczki `latexmk` oraz
pełnego repozytorium wskazuje automatyczne budowanie, dlatego dla tych
wariantów polecenia bezpośredniej kompilacji uruchamiaj w terminalu.

### Automatycznie przez latexmk

Pełne repozytorium i paczka `latexmk` zawierają `latexmkrc`, który wybiera
LuaLaTeX i katalog wynikowy. Na Windows `latexmk` wymaga interpretera Perl.
Możesz zainstalować [Strawberry Perl](https://strawberryperl.com/), a potem
ponownie otworzyć terminal i edytor LaTeX.

Przed pierwszą kompilacją sprawdź wymagane programy:

```text
perl --version
latexmk -v
lualatex --version
biber --version
```

Jeżeli `latexmk` zgłasza brak interpretera Perl albo polecenie `perl` nie jest
rozpoznawane, zainstaluj Perl (np. Strawberry Perl), zamknij i ponownie otwórz
terminal oraz edytor LaTeX, a potem powtórz sprawdzenie. Sam LuaLaTeX nie wymaga
Perla, a `latexmk` potrzebuje go do automatycznego
wykonywania wszystkich przebiegów LuaLaTeX i Bibera.

```text
latexmk main.tex       # kompilacja
latexmk -g main.tex    # wymuszenie pełnej ponownej kompilacji
latexmk -C main.tex    # usunięcie artefaktów kompilacji
```

Gotowa prezentacja po kompilacji znajduje się w `build/main.pdf`.

## Kompilacja online

Zaimportuj paczkę `basic` jako nowy projekt w Overleaf. Ustaw `main.tex` jako
dokument główny i wybierz **LuaLaTeX** w ustawieniach kompilatora. Platforma
obsługuje przebiegi kompilacji i bibliografię bez instalowania Perla na Twoim
komputerze.

### Przekroczenie czasu kompilacji w Overleaf

Komunikat **Compile Timeout** oznacza, że Overleaf przerwał kompilację
po upływie limitu czasu. Przyczyną może być błąd LaTeX lub czas potrzebny na
przetworzenie rozbudowanej prezentacji.

1. Sprawdź, czy dokument główny to `main.tex`, a kompilator to **LuaLaTeX**.
   W menu **Recompile** włącz **Stop on first error** i popraw pierwszy błąd
   wskazany w logu.
2. Jeśli projekt wcześniej się kompilował lub zmieniono silnik, użyj
   **Recompile from scratch**, aby odtworzyć pliki pomocnicze.
3. Zaimportuj paczkę `basic` jako osobny projekt i skompiluj ją przed
   dodaniem własnych materiałów. Jeśli działa, dodawaj slajdy i grafiki
   partiami, aby ustalić, kiedy problem wraca.
4. Jeśli prezentacja nadal przekracza limit, zmniejsz rozmiar dużych zdjęć
   lub użyj [kompilacji lokalnej](#kompilacja-lokalna-w-windows).

[Instrukcja Overleaf dotycząca limitu czasu kompilacji](https://docs.overleaf.com/troubleshooting-and-support/fixing-and-preventing-compile-timeouts)

## Najważniejsze elementy

- `main.tex` -- kolejność sekcji i slajdów;
- `config/metadata.tex` -- tytuł, autor, promotor, kierunek, język i logotypy;
- `config/presentation-style.sty` -- kompletna warstwa wizualna Beamera;
- `sections/` -- treść i materiały poszczególnych części prezentacji;
- `assets/branding/` -- oficjalne materiały identyfikacji wizualnej;
- `bibliografia.bib` -- baza źródeł obsługiwana przez `biblatex` i `biber`;
- `tools/` -- generatory paczki startowej i struktury nowej sekcji.

## Język i typ pracy

W `config/metadata.tex` ustaw:

```tex
\newcommand{\presentationlanguage}{polish} % polish albo english
\newcommand{\thesistype}{engineering}      % engineering, master albo doctoral
```

Logo KreativEU można ukryć przez ustawienie `\showkreativeulogo` na `false`.
Po ustawieniu `\presentationlanguage` na `english` szablon automatycznie używa
angielskiego logo Politechniki Opolskiej oraz angielskich nazw w stopce. Dwa
pozostałe logotypy pozostają bez zmian.

Plik `logo-en-cropped.pdf` jest pozbawioną pustych marginesów, nadal wektorową
wersją dostarczonego `logo en.pdf`, przygotowaną do użycia w nagłówku slajdu.

## Ostatni slajd

Polecenie `\lastslidetype` w `config/metadata.tex` przyjmuje jedną z wartości:

- `title` -- ponowne wyświetlenie strony tytułowej (ustawienie domyślne);
- `thanks` -- osobny slajd „Dziękuję za uwagę” albo jego wersja angielska;
- `none` -- brak dodatkowego slajdu końcowego.

## Rysunki, tabele i kod na slajdach

Przykłady wstawiania rysunków, tabel, wzorów i kodu znajdziesz w poradniku
do szablonu pracy dyplomowej. Dopasuj rozmiar i ilość treści do miejsca na
slajdzie. [Przykłady LaTeX-a w szablonie pracy dyplomowej](https://github.com/EduKowol/SZABLON-Pracy-Dyplomowej/blob/HEAD/docs/latex-przyklady.md)

Jeśli wklejasz kod do slajdu w środowisku `lstlisting`, dodaj opcję
**`[fragile]` do `\begin{frame}`**. Zapisz `\end{frame}` w osobnym wierszu.

```tex
\begin{frame}[fragile]{Przykład kodu}
\begin{lstlisting}[style=weaii,language=Python]
print("Zażółć gęślą jaźń")
\end{lstlisting}
\end{frame}
```

## Polskie znaki w listingach

Styl listingów rozszerza `\lst@DefEC` o polskie litery, dzięki czemu LuaLaTeX
zachowuje ich właściwą kolejność, odstępy i kolorowanie. Znacznik kończący listę
jest tworzony programowo, bez umieszczania w źródle znaku sterującego
odrzucanego przez nowszy TeX Live. Komentarze, napisy i identyfikatory
zawierające `ąćęłńóśźż` są poprawnie wyświetlane bez mapowania `literate`.

Jeżeli lista błędów zaczyna się od komunikatu „Ten szablon wymaga LuaLaTeX”,
projekt został uruchomiony przez niewłaściwy silnik. Błędy kodowania OT1 oraz
`Invalid UTF-8 byte sequence` w pliku `main.vrb` są wtedy skutkami użycia
pdfLaTeX, a nie błędami tekstu listingu. W Overleaf lub innym edytorze
online ustaw dokument główny `main.tex` i kompilator **LuaLaTeX**, a następnie
wykonaj pełną kompilację od początku (`Recompile from scratch`). Lokalnie
kompiluj projekt poleceniem `latexmk main.tex`.

## Tworzenie nowej sekcji

Nowy plik sekcji oraz katalogi na jej materiały tworzy polecenie:

```text
python tools/create_section.py 04-eksperymenty --title-pl "Eksperymenty" --title-en "Experiments"
```

Powstaną `sections/04-eksperymenty.tex` oraz katalogi `figures`, `data`, `code`,
`scripts` i `tables`. Program nie nadpisuje istniejących plików i na końcu
wyświetla polecenia, które należy dodać do `main.tex`.

## Czysta paczka startowa

Repozytorium zawiera gotowe paczki startowe w katalogu `dist/`:

- [Paczka basic](dist/szablon-prezentacji-weaii-basic.zip) — zalecana początkującym, do kompilacji przez LuaLaTeX lokalnie lub online.
- [Paczka latexmk](dist/szablon-prezentacji-weaii-latexmk.zip) — do automatycznej kompilacji z projektowym `latexmkrc`.

Minimalną paczkę dla nowej prezentacji można utworzyć interaktywnie:

```text
python tools/create_release.py
```

Albo wskazać wariant bez pytania:

```text
python tools/create_release.py --target basic
python tools/create_release.py --target latexmk
```

Domyślny wybór w menu to `basic`. Dotychczasowe argumenty `--target online`
i `--target local` działają jako aliasy odpowiednio `basic` i `latexmk`.

- `latexmk` zawiera `latexmkrc` i jest przeznaczony do kompilacji na komputerze;
  na Windows wymaga MiKTeX-u oraz interpretera Perl. Jego `main.tex` nie zawiera
  dyrektywy wymuszającej bezpośrednie uruchomienie LuaLaTeX, ponieważ kompilacją
  i katalogiem `build/` zarządza `latexmkrc`;
- `basic` zawiera dyrektywę wyboru LuaLaTeX w `main.tex`. Można go użyć lokalnie
  lub w Overleaf albo podobnym edytorze. Przy bezpośrednim uruchomieniu LuaLaTeX
  instalacja Perla nie jest potrzebna. Po wcześniejszej próbie z pdfLaTeX należy
  wyczyścić pliki pomocnicze lub użyć funkcji `Recompile from scratch`.

Archiwa trafiają do katalogu `dist/`. Zawierają jeden krótki przykład
sekcji, bez plików z katalogów `build`, `tmp` i bez rozbudowanej treści
demonstracyjnej. Ponowne uruchomienie generatora aktualizuje odpowiednie
archiwum w katalogu `dist/`.

### TeXstudio

Poniższe ustawienia dotyczą pełnego szablonu i paczki `latexmk`.

Poniższa konfiguracja powoduje, że TeXstudio uruchamia program `latexmk` w
katalogu projektu. Program automatycznie odczytuje znajdujący się tam plik
`latexmkrc`, który wybiera LuaLaTeX, uruchamia Biber w razie potrzeby i zapisuje
PDF oraz pliki pomocnicze w katalogu `build/`.

Przed konfiguracją należy zainstalować MiKTeX i Perl, ponownie uruchomić
TeXstudio, a następnie otworzyć w nim plik `main.tex`. Aby skonfigurować
budowanie projektu:

1. Otwórz **Opcje → Konfiguruj TeXstudio** i po lewej stronie wybierz
   **Zbuduj**.
2. Zaznacz znajdującą się na dole okna opcję **Pokaż opcje zaawansowane**.
3. W polu **Kompilator domyślny** wybierz `txs:///latexmk`.
4. W sekcji **Polecenia użytkownika** kliknij **+ Dodaj**.
5. W polu nazwy polecenia wpisz `user0:Latexmk LuaLaTeX`.
6. W polu polecenia wpisz dokładnie:

   ```text
   latexmk.exe -synctex=1 -interaction=nonstopmode -file-line-error %.tex
   ```

7. W sekcji **Opcje budowania → Dodatkowe ścieżki wyszukiwania**, w polu
   **Plik PDF**, wpisz:

   ```text
   build;
   ```

8. Zatwierdź konfigurację przyciskiem **OK**.

![Konfiguracja TeXstudio do kompilacji projektu przez LatexMk](docs/images/Ustawienia_TeXstudio.png)

Wartość `%.tex` oznacza aktualnie kompilowany dokument. Nie należy dopisywać do
polecenia opcji `-pdf` ani `-lualatex`: właściwy silnik i katalog wyjściowy są
ustawione centralnie w projektowym pliku `latexmkrc`. Wpis `build;` wskazuje
TeXstudio dodatkowe miejsce, w którym ma szukać utworzonego PDF-u. Średnik jest
separatorem ścieżek używanym w tym polu w systemie Windows.

Po zapisaniu ustawień otwórz `main.tex` i uruchom kompilację. Gotowy dokument
powinien pojawić się jako `build/main.pdf`. Jeśli TeXstudio przy pierwszym
otwarciu dokumentu poprosi o zgodę na zastosowanie projektowej dyrektywy
kompilacji, wybierz zgodę tylko dla tego dokumentu. Dyrektywa usuwa z
wbudowanego polecenia wyłącznie opcję `-pdf`, aby nie wymuszać pdfLaTeX;
pozostałe ustawienia przejmuje `latexmkrc`.

#### Bibliografia w TeXstudio

Przy pierwszym uruchomieniu polecenia **Bibliografia** TeXstudio może zapytać,
czy zezwolić plikowi `main.tex` na wybór `txs:///biber`. Jeśli okno wskazuje
`main.tex` z zaufanej kopii szablonu, wybierz **Tak**, aby zezwolić na użycie
Bibera dla tego dokumentu. Możesz też wybrać Biber jako domyślne narzędzie
bibliografii w ustawieniach TeXstudio.

Jeśli `bibliografia.bib` nie pojawia się w drzewku struktury, otwórz
**Opcje → Konfiguruj TeXstudio → Uzupełnianie**, zaznacz `biblatex.cwl`,
zatwierdź i otwórz ponownie `main.tex`. Polecenie **Bibliografia** uruchamiaj
z karty `main.tex`, po pierwszym przebiegu LuaLaTeX. Pełną kolejność przebiegów
podano w [instrukcji kompilacji](#bezpośrednio-przez-lualatex).

## Dobre praktyki

- Jeden slajd powinien przekazywać jedną główną myśl.
- Na wykresach podawaj jednostki, legendę i źródło danych.
- Nie zmniejszaj tekstu, aby zmieścić nadmiar treści -- skróć go lub podziel slajd.
- Bibliografię twórz przez `\cite{klucz}` i wpisy w `bibliografia.bib`.
- Po kompilacji obejrzyj cały PDF w trybie pełnoekranowym.
