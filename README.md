# 🅰️ ALLin Panel (unofficial)

Wskaźnik typu overlay dla TradingView, napisany w Pine Script v6. Łączy cel PSND,
lokalne Swing High/Low, separatory czasu, poziomy z poprzednich okresów oraz
monitor dziennego zakresu ATR/ADR.

Projekt powstał do użytku własnego w ramach uczestnictwie autora w mentoringu
ALLinTraders. Wskaźnik nie jest oficjalnym narzędziem ALLinTraders, chyba że zostanie
przez organizatora autoryzowany.

## Zakres funkcji

Wszystkie główne moduły można niezależnie włączać i wyłączać:

- **Cel PSND**
- **Swing High i Swing Low na H1**
- **Separatory czasu**
- **PDH/PDL, PWH/PWL i PMH/PML**
- **Fibonacci Clusters na podstawie PDH/PDL, PWH/PWL i PMH/PML**
- **ATR & ADR**

Wskaźnik nie składa zleceń, nie jest strategią i nie generuje alertów.

## Cel PSND

Cel jest liczony na początku nowego dnia handlowego na podstawie poprzedniego
zarejestrowanego dnia roboczego:

```text
cel = minimum poprzedniego dnia + (maksimum poprzedniego dnia - otwarcie poprzedniego dnia)
```

Moduł wyznacza granicę dnia według wspólnej strefy czasowej IANA. Na rynkach bez
notowań weekendowych pierwszy nowy dzień z danymi korzysta z ostatniego dostępnego
dnia handlowego. Etykieta pokazuje cenę celu z dokładnością ticka instrumentu.

Linia:

- zaczyna się o początku nowego dnia,
- pozostaje widoczna przez konfigurowaną liczbę dni,
- kończy się, gdy zakres świecy dotknie poziomu celu,
- po realizacji zmienia kolor i otrzymuje status `ZREALIZOWANY`.

Użytkownik może zmienić strefę czasową, kolor przed i po realizacji, grubość,
styl oraz czas widoczności linii, a także rozmiar i obecność etykiety. Realizacja
oznacza dotknięcie poziomu przez `high`/`low`; nie wymaga zamknięcia świecy ponad
celem.

## Swing High i Swing Low

Detekcja działa na interwałach intraday nie dłuższych niż `H1`. Dane wejściowe
pochodzą z zakończonych świec `H1`, dzięki czemu analiza historyczna nie opiera
się na bieżącej, niezakończonej świecy godzinowej.

- **Swing High**: starsza świeca H1 jest wzrostowa, nowsza spadkowa,
  a kolejna świeca potwierdzająca również jest spadkowa.
- **Swing Low**: starsza świeca H1 jest spadkowa, nowsza wzrostowa,
  a kolejna świeca potwierdzająca również jest wzrostowa.
- Zamknięcie starszej świecy jest porównywane z otwarciem nowszej.
- Różnica dopasowania może być ustawiona jako tolerancja w tickach.
- Dodatkowa świeca potwierdzająca nie podlega warunkowi dopasowania body.
- Cena swing to ekstremum świecy mającej dłuższy właściwy knot w parze.

Kolor, styl, grubość i długość linii można ustawiać oddzielnie dla Swing High
i Swing Low. Opcjonalna strefa **Reversal Line** odpowiada długości większego
górnego lub dolnego knota. Jej długość może wynikać z długości linii swing albo
być ustawiona niezależnie.

## Separatory czasu

Pionowe separatory zmieniają zakres podziału zależnie od interwału:

| Interwał wykresu      | Podział  |
| --------------------- | -------- |
| do `H1` włącznie      | dni      |
| intraday powyżej `H1` | tygodnie |
| `D1`, `W1`, `1M`      | miesiące |

Granice dni oraz tygodni są wyznaczane w tej samej strefie IANA co cel PSND
i moduł ATR/ADR. Kolor, styl i grubość separatorów są konfigurowalne.

## Poziomy z poprzednich okresów

Wskaźnik rysuje:

- **PDH / PDL** — maksimum i minimum poprzedniego dnia;
- **PWH / PWL** — maksimum i minimum poprzedniego tygodnia;
- **PMH / PML** — maksimum i minimum poprzedniego miesiąca.

Każda etykieta ma format `NAZWA • cena`, np. `PDH • 1.07448`, z dokładnością
instrumentu. Linia zaczyna się na świecy, na której ustalono ekstremum, i kończy
wraz z zamknięciem aktualnego okresu.

PDH/PDL są dostępne na interwałach intraday i dziennych, PWH/PWL także na
tygodniowych, a PMH/PML na interwałach do miesięcznego. Dzień, tydzień i miesiąc
można włączać osobno oraz konfigurować ich kolor, grubość i styl.

## Fibonacci Clusters

Moduł wyznacza siatki Fibonacciego na podstawie poprzedniego dnia, tygodnia i
miesiąca. Wartości Fibo są liczone z zakresów:

- **D**: PDH / PDL
- **W**: PWH / PWL
- **M**: PMH / PML

Poziomy siatki to:

- `0.0`, `0.382`, `0.618`, `1.0`;
- `1.382`, `1.618`, `2.618`.

Dla każdego zakresu można niezależnie włączyć lub wyłączyć:

- poziomy Fibo (linie)
- prostokąty Cluster (wypełnienie pomiędzy poziomami zbliżonymi do siebie)

Poziomy są rysowane od początku poprzedniego zakresu (dzień: 00:00-23:59:59,
tydzień: od poniedziałku 00:00 do niedzieli 23:59:59, miesiąc: od 1. dnia do
ostatniego dnia miesiąca) do końca bieżącego dnia. Prostokąty Cluster
pojawiają się, gdy odległość między dowolnymi dwiema liniami Fibo z aktywnych
zakresów D/W/M jest mniejsza lub równa progowi ustawionemu w pipsach (domyślnie
`5`). Wypełnienie jest niebieskie, bez obramowania, z przezroczystością
domyślnie `95%` i podpisem `CLUSTER D-W`, `CLUSTER D`, itp.

Domyślne ustawienia są rozdzielone:

- `Pokaż poziomy Fibo (D/W/M)` — domyślnie wyłączone
- `Pokaż Fibo clusters (D/W/M)` — domyślnie włączone

Linie i prostokąty mogą być wyświetlane niezależnie od siebie. Etykiety poziomów,
napisy `CLUSTER` i prostokąty są konfigurowalne pod względem koloru, rozmiaru,
przezroczystości i stylu czcionki.

## ATR & ADR

Moduł rozlicza dni kalendarzowe według wspólnej strefy czasowej IANA ustawionej
dla całego wskaźnika. Bieżący zakres resetuje się przy pierwszej świecy po
lokalnej 00:00, a nie według granicy sesyjnej świecy dziennej.

### ATR — Average True Range

Domyślnie używana jest średnia prosta z 14 poprzednich zakończonych dni:

```text
True Range = największa wartość z:
- High - Low
- |High - Close poprzedniego dnia|
- |Low - Close poprzedniego dnia|
```

ATR uwzględnia zatem luki otwarcia. Bieżąca wartość `ATR%` porównuje bieżący
True Range z tą średnią.

### ADR — Average Daily Range

Domyślnie używana jest średnia prosta z 20 poprzednich zakończonych dni:

```text
Daily Range = High - Low
```

ADR nie powiększa zakresu o lukę względem poprzedniego zamknięcia. Bieżąca
wartość `ADR%` porównuje bieżący `High - Low` z tą średnią.

### Tabela

Tabela pokazuje:

- **RUCH** — bieżący zakres dnia `High - Low`,
- **ATR** — średni True Range,
- **ADR** — średni dzienny zakres High-Low,
- **ATR%** — bieżący True Range jako procent średniego ATR,
- **ADR%** — bieżący High-Low jako procent średniego ADR.

Ostrzeżenie żółtym kolorem i znakiem `⚠️` pojawia się niezależnie dla `ATR%`
i `ADR%` od wartości `100%` w górę. Ostatnia wartość poniżej progu, np.
`99,99%`, pozostaje bez ostrzeżenia.

Okresy ATR i ADR można ustawiać osobno. Tabela może znajdować się w dowolnym
rogu wykresu; można również zmienić kolor i przezroczystość tekstu.

## Jednostki zakresu i dokładność

Wartości ATR i ADR są prezentowane jako pipsy:

- dla notowań Forex 3- lub 5-cyfrowych wskaźnik koryguje wartość tak, aby pip
  odpowiadał drugiej lub czwartej cyfrze po przecinku;
- dla standardowych kwotowań Forex pip jest równy odpowiedniemu kroczkowi
  cenowemu;
- dla pozostałych klas aktywów wartość odpowiada jednostce ceny instrumentu,
  np. punktom.

Przed wykorzystaniem do wyznaczania ryzyka lub wielkości pozycji należy sprawdzić,
czy konwencja pipsa jest zgodna z właściwościami danego instrumentu.

## Ustawienia

Wejścia są pogrupowane według zastosowania:

- **Moduły** — główne przełączniki funkcji;
- **Czas — strefa** — wspólna strefa IANA dla PSND, separatorów i ATR/ADR;
- **Cel PSND — linia / etykieta** — prezentacja celu;
- **Swingi H1** — tolerancja, linie oraz strefy Reversal;
- **Separatory czasu** — wygląd podziału czasu;
- **Cena — poprzedni dzień / tydzień / miesiąc** — konfiguracja poziomów;
- **Fibonacci Clusters** — poziomy Fibo, prostokąty Cluster, wielkość tekstu,
  styl czcionki, kolor i próg odległości w pipsach;
- **ATR & ADR** — okresy średnich, położenie tabeli i wygląd tekstu.

## Instalacja

1. Otwórz TradingView i Edytor Pine.
2. Wklej pełną zawartość pliku `ALLin Panel.pine`.
3. Kliknij **Dodaj do wykresu**.
4. W ustawieniach wskaźnika wybierz potrzebne moduły i parametry.

## Ograniczenia i kontrola danych

- Cel PSND, granice separatorów dziennych oraz reset ATR/ADR korzystają z jednej
  strefy IANA. Wskaźnik interpretuje dzień jako przedział rozpoczynający się o
  00:00 w tej strefie, niezależnie od granicy sesyjnej świecy `"D"`.
- Na interwałach intraday mających świece przechodzące przez 00:00 przypisanie
  całej świecy wynika z czasu jej otwarcia. Dla precyzyjnej granicy dobowej
  zalecany jest interwał nie dłuższy niż H1.
- Średnie ATR i ADR wykluczają bieżący dzień; jego wartości w tabeli mogą nadal
  zmieniać się wraz z ruchem ceny.
- Wyniki zależą od historii, typów sesji i jakości danych konkretnego symbolu.
- Swingi wymagają interwału nie dłuższego niż H1. Na interwałach wyższych nie są
  wykrywane.
- Cel PSND, zakres dnia i poziomy okresów są narzędziami analitycznymi, nie
  gwarancją osiągnięcia poziomu, kontynuacji ruchu ani odwrócenia rynku.
- Fibonacci Clusters korzystają z potwierdzonych PMH/PML i nie są wyznaczane,
  gdy zakres poprzedniego miesiąca ma zerową wysokość.

Wskaźnik służy wyłącznie do analizy wykresu i nie stanowi porady inwestycyjnej.
