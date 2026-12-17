# Chinook Music Store – analiza danych sprzedażowych SQL

## Opis projektu

Projekt przedstawia analizę danych sprzedażowych sklepu muzycznego Chinook z wykorzystaniem języka SQL i bazy danych SQLite. Analiza została wykonana w środowisku Jupyter Notebook. Jej celem jest poznanie wyników sprzedaży, zachowań klientów, popularności produktów oraz różnic między rynkami i pracownikami.

Notebook zawiera zapytania SQL wraz z opisem wyników i krótkimi wnioskami biznesowymi. Projekt pokazuje, jak wykorzystać relacyjną bazę danych do odpowiadania na praktyczne pytania analityczne.

## Cele analizy

- wskazanie krajów i miast generujących najwyższą wartość sprzedaży;
- określenie najpopularniejszych gatunków muzycznych w USA i poszczególnych stanach;
- porównanie sprzedaży artystów oraz formatów audio;
- analiza wyników pracowników obsługujących klientów;
- identyfikacja klientów o najwyższej łącznej wartości zakupów;
- analiza miesięcznych wyników sprzedaży;
- wskazanie utworów, które nie zostały zakupione.

## Zakres analizy

W notebooku przygotowano zapytania dotyczące następujących zagadnień:

1. **Sprzedaż według krajów** – suma wartości faktur w podziale na kraj rozliczeniowy.
2. **Popularność gatunków w USA** – liczba sprzedanych utworów i wartość sprzedaży według gatunku.
3. **Wyniki pracowników** – liczba obsłużonych faktur i łączna wartość sprzedaży przypisana do klientów danego pracownika.
4. **Najbardziej wartościowi klienci** – liczba zamówień i łączna kwota zakupów.
5. **Formaty audio** – liczba sprzedanych utworów i wartość sprzedaży według formatu.
6. **Sprzedaż artystów** – liczba sprzedanych utworów i wartość sprzedaży w podziale na artystów.
7. **Najpopularniejsze gatunki w stanach USA** – wykorzystanie funkcji okienkowej `ROW_NUMBER()`.
8. **Najpopularniejsi artyści w stanach USA** – wykorzystanie funkcji okienkowej `RANK()`, która pozwala uwzględnić remisy.
9. **Porównanie pracowników nr 3 i 5** – analiza sprzedaży, liczby klientów, gatunków i obsługiwanych lokalizacji.
10. **Sprzedaż w ujęciu miesięcznym** – liczba zamówień, łączna sprzedaż i średnia wartość zamówienia.
11. **Utwory bez sprzedaży** – identyfikacja pozycji katalogu, które nie pojawiły się na fakturach.
12. **Sprzedaż według miast** – ranking miast na podstawie wartości faktur.
13. **Klient z najwyższą wartością zakupów** – identyfikacja klienta generującego najwyższy łączny przychód.

## Najważniejsze obserwacje

Na podstawie wyników i komentarzy zawartych w notebooku:

- **Praga** uzyskała najwyższą łączną wartość sprzedaży spośród analizowanych miast.
- **Helena Holy** jest klientką o najwyższej łącznej wartości zakupów.
- **Styczeń 2010** był najlepszym miesiącem pod względem całkowitej sprzedaży: 7 zamówień o łącznej wartości **52,62 USD**.
- **1519 utworów**, czyli **43,36% katalogu**, nie zostało zakupionych.
- **IRON MAIDEN** znalazł się na pierwszym miejscu w rankingu popularności artystów w trzech stanach USA.
- W porównaniu pracowników nr 3 i 5 **Steve Johnson** osiągnął wyższe wyniki sprzedażowe niż **Jane Peacock**; wśród analizowanych gatunków dominował Rock.

Wyniki te odnoszą się do danych i sposobu agregacji zastosowanego w notebooku.

## Stack technologiczny

| Technologia / narzędzie | Zastosowanie |
|---|---|
| **Python** | środowisko uruchomieniowe notebooka i obsługa narzędzi analitycznych |
| **Jupyter Notebook / JupyterLab** | interaktywne środowisko pracy z kodem, zapytaniami i opisem wyników |
| **SQL** | filtrowanie, łączenie, grupowanie i agregowanie danych |
| **SQLite** | relacyjna baza danych Chinook |
| **JupySQL** | wykonywanie zapytań SQL bezpośrednio w komórkach notebooka |
| **SQLAlchemy** | warstwa połączenia z bazą danych |
| **pandas** | biblioteka analityczna zainstalowana w środowisku projektu |

## Baza danych

Projekt wykorzystuje przykładową bazę **Chinook**, przedstawiającą działalność cyfrowego sklepu muzycznego. Zawiera ona m.in. informacje o klientach, pracownikach, fakturach, pozycjach faktur, utworach, albumach, artystach, gatunkach i formatach multimedialnych.

W analizie wykorzystywane są m.in. tabele:

- `customers`
- `employees`
- `invoices`
- `invoice_items`
- `tracks`
- `albums`
- `artists`
- `genres`
- `media_types`

## Uruchomienie projektu

1. Sklonuj repozytorium lub pobierz pliki projektu.
2. Zainstaluj wymagane pakiety:

   ```bash
   pip install jupyter jupysql sqlalchemy pandas
   ```

3. Umieść plik bazy danych Chinook (`chinook.db`) w wybranej lokalizacji.
4. Otwórz notebook `Chinook project.ipynb` w Jupyter Notebook lub JupyterLab.
5. W pierwszych komórkach notebooka załaduj rozszerzenie SQL i ustaw połączenie z bazą danych. Dostosuj ścieżkę do własnej lokalizacji pliku:

   ```python
   %load_ext sql
   %sql sqlite:///sciezka/do/chinook.db
   ```

6. Uruchamiaj komórki kolejno, od góry do dołu.

> **Ważne:** ścieżka do bazy danych zapisana w notebooku może być lokalną ścieżką z komputera autora. Przed udostępnieniem projektu należy zastąpić ją ścieżką względną lub instrukcją konfiguracji odpowiednią dla użytkownika repozytorium. Sam plik bazy danych nie musi być dołączany do repozytorium — jeśli go nie udostępniasz, opisz, skąd go pobrać.

## Struktura repozytorium

Przykładowa struktura:

```text
chinook-sql-analysis/
│
├── Chinook project.ipynb
├── README.md
└── data/
    └── chinook.db        # opcjonalnie, jeśli możesz udostępnić bazę
```

## Umiejętności zaprezentowane w projekcie

- pisanie zapytań SQL do analizy danych;
- łączenie tabel z użyciem `JOIN`;
- agregowanie danych przy użyciu `GROUP BY` i funkcji takich jak `SUM()`, `COUNT()` oraz `AVG()`;
- filtrowanie danych z użyciem `WHERE`;
- sortowanie i ograniczanie wyników;
- korzystanie z podzapytań i wyrażeń CTE (`WITH`);
- stosowanie funkcji okienkowych `ROW_NUMBER()` i `RANK()`;
- formułowanie wniosków biznesowych na podstawie wyników zapytań;
- dokumentowanie analizy w Jupyter Notebook.

## Ograniczenia i uwagi interpretacyjne

- Wskaźniki sprzedaży pracowników opisują wartość faktur i liczbę transakcji przypisanych do klientów, a nie pełną efektywność pracy.
- Ranking artystów oparty na liczbie sprzedanych utworów nie jest tym samym co ranking według przychodu.
- `ROW_NUMBER()` wybiera jeden rekord na pozycję rankingu, natomiast `RANK()` może przypisać tę samą pozycję kilku rekordom w przypadku remisu.
- Sprzedaż według miasta i kraju opiera się na danych rozliczeniowych z faktur (`BillingCity`, `BillingCountry`).
- Wnioski dotyczą konkretnego zbioru danych Chinook i nie powinny być traktowane jako opis rzeczywistego rynku muzycznego.

## Status projektu

Projekt analityczny / portfolio – eksploracja danych sprzedażowych z wykorzystaniem SQL i SQLite.
