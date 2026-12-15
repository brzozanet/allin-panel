# 🅰️ ALLin Panel (unofficial)

Wskaźnik typu overlay dla TradingView napisany w Pine Script v6. Zestawia w jednym narzędziu cel PSND, lokalne swingi H1, separatory czasu oraz poziomy cenowe z poprzednich okresów.

Jest to wskaźnik zbudowany dla wykorzystania na własny użytek, powstały jako konsekwencja uczestnictwa autora wskaźnika w mentoring ALLinTraders i nie może być traktowany jako oficjalne narzędzie ALLinTraders, chyba że zostanie do tego autoryzowany.

## Funkcjonalności

### Cel PSND

Wskaźnik wyznacza cel na podstawie poprzedniego dnia handlowego:

```text
Cel = Minimum poprzedniego dnia + (Maksimum poprzedniego dnia - Otwarcie poprzedniego dnia)
```

Linia celu:

- jest rysowana od początku nowego dnia handlowego,
- może pozostać widoczna przez określoną liczbę dni,
- zmienia kolor po dotknięciu przez cenę,
- kończy się w momencie realizacji celu,
- może mieć etykietę z ceną i statusem `ZREALIZOWANY`.

Dla celu można skonfigurować kolor, grubość, styl i długość linii,
wielkość etykiety oraz strefę czasową IANA.

### Swing High i Swing Low

Wskaźnik wykrywa swingi na interwałach intraday do `H1`, korzystając z
zakończonych świec godzinowych:

- **Swing High** — świeca wzrostowa, po której występuje świeca spadkowa,
- **Swing Low** — świeca spadkowa, po której występuje świeca wzrostowa.

Zamknięcie starszej świecy jest porównywane z otwarciem nowszej świecy.
Dostępna tolerancja dopasowania jest wyrażana w tickach instrumentu. Poziom
swingu jest wyznaczany na podstawie świecy z dłuższym odpowiadającym jej
knotem.

Dla każdego swing można niezależnie ustawić kolor, grubość i styl linii.
Opcjonalna strefa **Reversal Line** pokazuje obszar dłuższego knota pary świec.
Jej długość może być taka sama jak długość linii swing albo niezależna.

### Separatory czasu

Pionowe linie dzielą wykres zależnie od wybranego interwału:

- od najniższych interwałów do `H1` — granice dni,
- interwały intraday dłuższe niż `H1` — granice tygodni,
- `D1`, `W1` i `1M` — granice miesięcy.

Kolor, grubość i styl separatorów można zmieniać w ustawieniach. Dla granic
dat używana jest wybrana strefa czasowa.

### Poziomy z poprzednich okresów

Wskaźnik prezentuje poziomy cenowe z zakończonych okresów:

- **PDH / PDL** — maksimum i minimum poprzedniego dnia,
- **PWH / PWL** — maksimum i minimum poprzedniego tygodnia,
- **PMH / PML** — maksimum i minimum poprzedniego miesiąca.

Poziomy posiadają podpisy, rozpoczynają się przy świecy, na której ustalono
ekstremum, i kończą wraz z aktualnym okresem. Każdy typ poziomu można włączyć
osobno oraz skonfigurować jego kolor, grubość i styl.

## Ustawienia

Ustawienia są pogrupowane według modułów:

- `Moduły` — włączanie i wyłączanie głównych funkcji,
- `Cel PSND` — strefa czasowa, wygląd linii i etykiety,
- `Swingi H1` — tolerancja dopasowania oraz wygląd poziomów i stref Reversal,
- `Separatory czasu` — wygląd linii podziału czasu,
- `Cena — poprzedni dzień / tydzień / miesiąc` — konfiguracja PDH, PDL, PWH,
  PWL, PMH i PML.

## Instalacja i użycie

1. Otwórz TradingView.
2. Przejdź do Edytora Pine.
3. Wklej pełną zawartość pliku `ALLin Panel unofficial.pine`.
4. Kliknij **Dodaj do wykresu**.
5. Otwórz ustawienia wskaźnika i włącz wybrane moduły.

## Ograniczenia

- Detekcja Swing High i Swing Low działa tylko na interwałach intraday do H1.
- Wskaźnik nie generuje zleceń, nie jest strategią i nie zawiera alertów.
- Dostępność oraz dokładność poziomów zależy od historii symbolu dostarczanej
  przez TradingView.
- Dzień handlowy w module celu jest określany według wybranej strefy czasowej
  i obejmuje dni od poniedziałku do piątku.

Wskaźnik służy wyłącznie do analizy wykresu i nie stanowi porady inwestycyjnej.
