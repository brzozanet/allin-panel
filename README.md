# 🅰️ ALLin Panel (unofficial)

Wskaźnik typu overlay dla TradingView, napisany w Pine Script v6. Łączy cel PSND,
lokalne Swing High/Low, separatory czasu, poziomy z poprzednich okresów oraz
monitor dziennego zakresu ATR/ADR.

Projekt powstał do użytku własnego w ramach uczestnictwa autora w mentoringu
ALLinTraders. Wskaźnik nie jest oficjalnym narzędziem ALLinTraders, chyba że zostanie
przez organizatora autoryzowany.

## 📋 Zakres funkcji

Wszystkie główne moduły można niezależnie włączać i wyłączać:

- **Cel PSND**
- **Swing High i Swing Low z dynamicznym interwałem źródłowym**
- **Separatory czasu**
- **PDH/PDL, PWH/PWL i PMH/PML**
- **Fibonacci Clusters na podstawie PDH/PDL, PWH/PWL i PMH/PML**
- **ATR & ADR**
- **kalendarz weekendowy**

Wskaźnik nie składa zleceń, nie jest strategią i nie generuje alertów.

## 🎯 Cel PSND

Cel jest liczony na początku każdego nowego analizowanego dnia na podstawie
poprzednio zarejestrowanego dnia:

```text
cel = minimum poprzedniego dnia + (maksimum poprzedniego dnia - otwarcie poprzedniego dnia)
```

Domyślnie soboty i niedziele nie są analizowane, więc po weekendzie podstawą jest
ostatni przeanalizowany dzień, zwykle piątek. Opcja analizy weekendów pozwala
uwzględniać także soboty i niedziele na rynkach, które działają przez cały tydzień.
Moduł wyznacza granicę dnia według wspólnej strefy czasowej IANA. Etykieta pokazuje
cenę celu z dokładnością ticka instrumentu.

Linia:

- zaczyna się o początku nowego dnia,
- ma konfigurowany koniec liczony w pełnych dniach od początku nowego dnia,
- kończy się, gdy zakres świecy dotknie poziomu celu,
- po realizacji zmienia kolor i otrzymuje status `ZREALIZOWANY`,
- jest zastępowana nową linią po rozpoczęciu kolejnego analizowanego dnia.

Użytkownik może zmienić strefę czasową, kolor przed i po realizacji, grubość,
styl oraz czas widoczności linii, a także rozmiar i obecność etykiety. Realizacja
oznacza dotknięcie poziomu przez `high`/`low`; nie wymaga zamknięcia świecy ponad
celem.

## ↔️ Swing High i Swing Low

Detekcja działa na zakończonych świecach źródłowych dobieranych automatycznie do
interwału wykresu:

- wykresy minutowe (`< H1`) → źródło `H1`;
- wykresy godzinowe od `H1` do `H3` → źródło `H4`;
- wykresy godzinowe od `H4` wzwyż (intraday) → źródło `D1`;
- wykresy dzienne (`D1` do `< W1`) → źródło `W1`.

Na interwałach sekundowych, `W1` i wyższych moduł swingów nie jest aktywny.
Dzięki pracy na zamkniętych świecach źródłowych analiza historyczna nie opiera
się na bieżącej, niezakończonej świecy źródłowej.

- **Swing High**: starsza świeca źródłowa jest wzrostowa, nowsza spadkowa,
  a kolejna świeca potwierdzająca również jest spadkowa.
- **Swing Low**: starsza świeca źródłowa jest spadkowa, nowsza wzrostowa,
  a kolejna świeca potwierdzająca również jest wzrostowa.
- Zamknięcie starszej świecy jest porównywane z otwarciem nowszej.
- Różnica dopasowania może być ustawiona jako tolerancja w tickach.
- Dodatkowa świeca potwierdzająca nie podlega warunkowi dopasowania body.
- Cena swing to ekstremum świecy mającej dłuższy właściwy knot w parze.
- Etykieta pokazuje także interwał źródłowy, np. `SWING HIGH • H1` i
  `SWING LOW • D1`.

Kolor, styl i grubość linii można ustawiać oddzielnie dla Swing High i Swing Low.
Długość obu linii jest wspólna i podawana w liczbie świec aktualnego interwału.
Opcjonalna strefa **Reversal Line** odpowiada długości większego górnego lub
dolnego knota. Jej kolor i przezroczystość można ustawiać oddzielnie dla obu
kierunków, a długość może wynikać z długości linii swing albo być ustawiona
niezależnie.

## ⏱️ Separatory czasu

Pionowe separatory zmieniają zakres podziału zależnie od interwału:

| Interwał wykresu      | Podział  |
| --------------------- | -------- |
| do `H1` włącznie      | dni      |
| intraday powyżej `H1` | tygodnie |
| `D1`, `W1`, `1M`      | miesiące |

Granice dni oraz tygodni są wyznaczane w tej samej strefie IANA co cel PSND
i moduł ATR/ADR. Kolor, styl i grubość separatorów są konfigurowalne.

## 📅 Kalendarz — weekendy

Ustawienie **Analizuj soboty i niedziele** jest domyślnie wyłączone. W tym trybie
soboty i niedziele nie aktualizują danych analizowanych dni, tygodni i miesięcy.
Poprzednie zakresy nadal obejmują wyłącznie przeanalizowane świece.

Przełącznik wpływa na:

- cel PSND;
- separatory czasu;
- Swing High i Swing Low;
- PDH/PDL, PWH/PWL i PMH/PML;
- Fibonacci Clusters;
- ATR i ADR.

Opcję należy włączyć dla rynków notowanych także w weekend, np. kryptowalut.
Wszystkie moduły stosują ten sam wybór i tę samą strefę czasową IANA.

## 📈 Poziomy z poprzednich okresów

Wskaźnik rysuje:

- **PDH / PDL** — maksimum i minimum poprzedniego dnia;
- **PWH / PWL** — maksimum i minimum poprzedniego tygodnia;
- **PMH / PML** — maksimum i minimum poprzedniego miesiąca.

Każda etykieta ma format `NAZWA • cena`, np. `PDH • 1.07448`, z dokładnością
instrumentu. Linia obejmuje cały poprzednio analizowany okres — od jego początku
do końca odpowiedniego okresu bieżącego.

PDH/PDL są dostępne na interwałach intraday i dziennych, PWH/PWL także na
tygodniowych, a PMH/PML na interwałach do miesięcznego. Dzień, tydzień i miesiąc
można włączać osobno oraz konfigurować ich kolor, grubość i styl.

## 🌀 Fibonacci Clusters

Moduł wyznacza siatki Fibonacciego na podstawie poprzedniego dnia, tygodnia i
miesiąca. Wartości Fibo są liczone z zakresów:

- **D**: PDH / PDL
- **W**: PWH / PWL
- **M**: PMH / PML

Poziomy siatki to:

- `0.0`, `0.382`, `0.618`, `1.0`;
- `1.382`, `1.618`, `2.618`.

Dla wszystkich zakresów D/W/M dostępne są dwa wspólne przełączniki:

- **Pokaż poziomy Fibo (D/W/M)** — linie i etykiety współczynników;
- **Pokaż Fibo clusters (D/W/M)** — prostokąty pomiędzy zbliżonymi poziomami.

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

Linie i prostokąty mogą być wyświetlane niezależnie od siebie. Użytkownik może
zmienić wspólny styl linii Fibo, kolor i przezroczystość prostokątów, kolor i
wielkość napisów `CLUSTER` oraz styl czcionki etykiet poziomów cenowych i Fibo
(`Zwykła` albo `Pogrubiona`). Kolory linii Fibo i ich etykiet wynikają z zakresu:
turkusowy dla D, pomarańczowy dla W i fioletowy dla M.

## 📊 ATR & ADR

Moduł rozlicza dni kalendarzowe według wspólnej strefy czasowej IANA ustawionej
dla całego wskaźnika. Bieżący zakres resetuje się przy pierwszej świecy po
lokalnej 00:00, a nie według granicy sesyjnej świecy dziennej.

### ATR — Average True Range

Domyślnie używana jest średnia prosta z 14 poprzednich zakończonych i
przeanalizowanych dni:

```text
True Range = największa wartość z:
- High - Low
- |High - Close poprzedniego dnia|
- |Low - Close poprzedniego dnia|
```

ATR uwzględnia zatem luki otwarcia. Bieżąca wartość `ATR%` porównuje bieżący
True Range z tą średnią.

### ADR — Average Daily Range

Domyślnie używana jest średnia prosta z 20 poprzednich zakończonych i
przeanalizowanych dni:

```text
Daily Range = High - Low
```

ADR nie powiększa zakresu o lukę względem poprzedniego zamknięcia. Bieżąca
wartość `ADR%` porównuje bieżący `High - Low` z tą średnią.

### Tabela

Tabela pokazuje:

- **RNG** — bieżący zakres dnia `High - Low`,
- **ATR** — średni True Range,
- **ADR** — średni dzienny zakres High-Low,
- **ATR%** — bieżący True Range jako procent średniego ATR,
- **ADR%** — bieżący High-Low jako procent średniego ADR.

Ostrzeżenie żółtym kolorem i znakiem `⚠️` pojawia się niezależnie dla `ATR%`
i `ADR%` od wartości `100%` w górę. Ostatnia wartość poniżej progu, np.
`99,99%`, pozostaje bez ostrzeżenia.

Okresy ATR i ADR można ustawiać osobno. Tabela może znajdować się w dowolnym
rogu wykresu; można również zmienić kolor i przezroczystość tekstu.

## 📏 Jednostki zakresu i dokładność

Wartości ATR i ADR są prezentowane jako pipsy:

- dla notowań Forex 3- lub 5-cyfrowych wskaźnik koryguje wartość tak, aby pip
  odpowiadał drugiej lub czwartej cyfrze po przecinku;
- dla standardowych kwotowań Forex pip jest równy odpowiedniemu kroczkowi
  cenowemu;
- dla pozostałych klas aktywów wartość odpowiada jednostce ceny instrumentu,
  np. punktom.

Przed wykorzystaniem do wyznaczania ryzyka lub wielkości pozycji należy sprawdzić,
czy konwencja pipsa jest zgodna z właściwościami danego instrumentu.

## ⚙️ Ustawienia

Wejścia są pogrupowane według zastosowania:

- **Moduły** — główne przełączniki funkcji;
- **Kalendarz — weekendy** — włączenie analizy sobót i niedziel;
- **Czas — strefa** — wspólna strefa IANA dla dni, tygodni i miesięcy;
- **Cel PSND — linia / etykieta** — prezentacja celu;
- **Swingi** — tolerancja, linie oraz strefy Reversal;
- **Separatory czasu** — wygląd podziału czasu;
- **Cena — poprzedni dzień / tydzień / miesiąc** — konfiguracja poziomów;
- **Fibonacci Clusters** — poziomy Fibo, prostokąty Cluster, wielkość tekstu,
  styl czcionki, kolor i próg odległości w pipsach;
- **ATR & ADR** — okresy średnich, położenie tabeli i wygląd tekstu.

## 🛡️ Ograniczenia i kontrola danych

- Cel PSND, granice separatorów dziennych oraz reset ATR/ADR korzystają z jednej
  strefy IANA; tej samej strefy używają poziomy okresów i Fibonacci Clusters.
  Wskaźnik interpretuje dzień jako przedział rozpoczynający się o 00:00 w tej
  strefie, niezależnie od granicy sesyjnej świecy `"D"`.
- Gdy analiza weekendów jest wyłączona, weekendowe świece nie zasilają żadnego
  modułu kalendarzowego ani detekcji swingów.
- Na interwałach intraday mających świece przechodzące przez 00:00 przypisanie
  całej świecy wynika z czasu jej otwarcia. Dla precyzyjnej granicy dobowej
  zalecany jest interwał nie dłuższy niż H1.
- Średnie ATR i ADR wykluczają bieżący dzień; jego wartości w tabeli mogą nadal
  zmieniać się wraz z ruchem ceny.
- Wyniki zależą od historii, typów sesji i jakości danych konkretnego symbolu.
- Swingi działają tylko na wykresach minutowych, godzinowych i dziennych poniżej
  `W1`; interwały sekundowe, `W1` i wyższe nie są obsługiwane.
- Źródło świec swingów jest dobierane automatycznie: `H1` dla minut,
  `H4` dla `H1-H3`, `D1` dla `H4+` intraday oraz `W1` dla wykresów dziennych.
- Poziomy Fibo korzystają z dostępnych, niezerowych zakresów poprzedniego dnia,
  tygodnia lub miesiąca. D/W są wyświetlane na interwałach odpowiednio
  intraday–D1 i intraday–W1, natomiast M tylko do `1M` włącznie.
- Cel PSND, zakres dnia i poziomy okresów są narzędziami analitycznymi, nie
  gwarancją osiągnięcia poziomu, kontynuacji ruchu ani odwrócenia rynku.
- Fibonacci Clusters wymagają dostępnego zakresu D, W lub M o dodatniej wysokości;
  zakresy zerowe oraz nieistniejące z powodu zbyt krótkiej historii nie są
  rysowane. Do czasu zebrania wymaganej liczby zakończonych dni tabela ATR/ADR
  pokazuje `n/d`.

Wskaźnik służy wyłącznie do analizy wykresu i nie stanowi porady inwestycyjnej.
