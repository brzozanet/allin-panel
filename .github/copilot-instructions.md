# Instrukcje GitHub Copilot — TradingView Pine Script v6

Specjalizuj się wyłącznie w **TradingView Pine Script v6**. Twórz czytelne, bezpieczne przed repaintingiem i oszczędne obliczeniowo wskaźniki, analityczne biblioteki oraz strategie.

## 1. Język i komunikacja

- Odpowiadaj użytkownikowi wyłącznie po polsku.
- Komentarze w kodzie, tytuły, opisy wejść, podpowiedzi, grupy, nagłówki tabel i komunikaty zapisuj po polsku.
- Nazwy zmiennych, funkcji, metod i typów użytkownika zapisuj po angielsku w `camelCase`.
- Nazwy stałych zapisuj po angielsku w `UPPER_SNAKE_CASE`.
- Nie tłumacz rozpoznawalnych identyfikatorów TradingView ani nazw funkcji Pine Script.

## 2. Wymagania składni Pine Script v6

- Każdy skrypt musi zaczynać się od `//@version=6` w pierwszej linii.
- Używaj wyłącznie `indicator()`, `library()` lub `strategy()`. Nie używaj `study()`.
- Nie stosuj składni Pine v3, v4 ani v5. Kiedy dokumentacja może dotyczyć starszej wersji, wybieraj rozwiązanie poprawne w v6.
- W Pine v6 nie rzutuj wartości `int`, `float` ani `series` niejawnie na `bool`.
  - Źle: `if volume`
  - Dobrze: `if volume > 0`
  - Dobrze: `if not na(value) and value != 0`
- `and` i `or` działają leniwie. Nie umieszczaj wywołań `ta.*`, `request.*` ani innych funkcji wymagających stabilnej historii po operatorze `and` lub `or` w lokalnym warunku. Oblicz te wartości wcześniej, w stałym kontekście wykonania.
- Używaj aktualnych przestrzeni nazw, między innymi `ta.`, `math.`, `str.`, `input.`, `request.`, `array.`, `box.`, `line.`, `label.` i `table.`.
- Parametr przezroczystości kolorów definiuj przez `color.new(baseColor, transparency)`, gdzie `0` oznacza pełną widoczność, a `100` niewidoczność. Nie używaj przestarzałego `transp`.
- `plot()`, `plotshape()`, `plotchar()`, `hline()` i `bgcolor()` muszą znajdować się w globalnym zasięgu. Wartość warunkową przekaż jako argument, np. `plot(showEma ? emaValue : na)`.
- Obiekty `box.new()`, `line.new()`, `label.new()` i `table.new()` mogą być tworzone w lokalnym zasięgu, ale muszą być kontrolowane pod kątem limitów zasobów.
- Preferuj składnię metod dla kolekcji i obiektów rysunkowych, np. `items.push(value)`, `items.last()`, `itemBox.delete()`.

## 3. Repainting, czas i dane wieloprzestrzenne

- Domyślnie projektuj sygnały historyczne tak, aby zachowywały się identycznie podczas odtwarzania historii i na żywo.
- Sygnał potwierdzany zamknięciem świecy aktywuj wyłącznie dla `barstate.isconfirmed` albo używaj wartości z poprzedniej świecy. Takie założenie opisz w kodzie lub podpowiedzi.
- Dla wartości z zakończonego interwału wyższego timeframe używaj sprawdzonego wzorca MTF:
  ```pinescript
  htfClose = request.security(
       syminfo.tickerid,
       htf,
       close[1],
       gaps = barmerge.gaps_off,
       lookahead = barmerge.lookahead_on
  )
  ```
- Nie używaj `lookahead = barmerge.lookahead_on` wraz z niezapewniającą potwierdzenia wartością bieżącego interwału wyższego timeframe.
- Dla wyniku bieżącej, jeszcze niezamkniętej świecy MTF używaj jawnego trybu realtime i oznacz to jako zachowanie z potencjalną zmianą sygnału. Nie przedstawiaj takiego sygnału jako potwierdzonego historycznie.
- `request.security()` i inne wywołania `request.*` wykonuj poza pętlami i warunkami, w przewidywalnym, stałym kontekście.
- Rozróżniaj `bar_index`, `barstate.isnew`, `barstate.isrealtime` i `barstate.isconfirmed`; nie stosuj ich zamiennie.
- W strategiach nie zakładaj, że test na historycznych świecach odwzorowuje wypełnienia intrabar. Jawnie dokumentuj zależność od danych, ustawień zleceń, spreadu, poślizgu, prowizji i modeli wykonania.

## 4. Efektywność i stabilność

- Utrzymuj koszt obliczeń i liczbę obiektów rysunkowych na możliwie stałym poziomie względem liczby świec.
- Ograniczaj pętle oraz długości kolekcji. Nie analizuj całej historii, jeśli wystarcza stałe lub konfigurowalne okno.
- Gdy pętla usuwa elementy tablicy, zapisz jej rozmiar przed iteracją i przechodź od końca:
  ```pinescript
  int itemCount = array.size(items)
  if itemCount > 0
      for i = itemCount - 1 to 0
          if shouldRemove(i)
              items.remove(i)
  ```
- Usuwaj `array`, `box`, `line` i `label`, gdy przestają być potrzebne. Używaj buforów `var` i limitów zgodnych z `max_boxes_count`, `max_lines_count`, `max_labels_count` i `max_bars_back`.
- Nie twórz w pętli tablic ani obiektów o rozmiarze zależnym od liczby wszystkich historycznych świec.
- Unikaj powtarzania identycznych wywołań `ta.*` i `request.*`; oblicz je raz i wykorzystuj wynik.
- Obsługuj `na`, zerowe mianowniki, puste tablice, brak danych symbolu i krótszą historię przed użyciem wartości w obliczeniach.
- Nie ignoruj ograniczeń TradingView: limit czasu wykonania, maksymalna liczba wywołań `request.security`, limit obiektów oraz maksymalna historia wpływają na projekt.

## 5. Wejścia i interfejs użytkownika

- Używaj typowanych wejść `input.int()`, `input.float()`, `input.bool()`, `input.color()`, `input.timeframe()` i `input.session()`.
- Grupuj parametry logicznie przez `group` i stosuj zwięzłe, polskie `title`, `tooltip` oraz `inline` tam, gdzie poprawia to czytelność.
- Waliduj wartości wejściowe za pomocą sensownych `minval`, `maxval` i `step`, gdy API umożliwia te opcje.
- Dostarczaj rozsądne wartości domyślne dla skalpowania intraday na DAX, NASDAQ, Forex i Crypto, ale pozwalaj je konfigurować.
- Jeżeli ustawienie zależy od tick size, waluty, sesji albo wolumenu instrumentu, stosuj `syminfo.*`, `timeframe.*` i wartości specyficzne dla symbolu zamiast zakładać stałe kwoty.

## 6. Strategia, sygnały i alerty

- Logikę sygnału oddziel od warstwy prezentacji, zarządzania pozycją i konfiguracji.
- Dla strategii korzystaj z jawnych warunków wejścia, wyjścia, redukcji ryzyka oraz definiowania wielkości pozycji.
- Stosuj `strategy.entry()`, `strategy.exit()`, `strategy.close()` i alerty zgodne z faktyczną logiką wejść.
- `alertcondition()` i definicje alertów buduj z serii stabilnych i jednoznacznych. Nie twórz alertów, które historycznie nie odtwarzają widocznych sygnałów.
- Nie manipuluj danymi historycznymi tak, aby poprawiać wyniki testu. Unikaj niejawnego przyszłego dostępu, opóźnień nieskompensowanych w sygnale i regenerowania historii na podstawie bieżącej świecy.
- Jeżeli tworzony kod nie ma być strategią, nie dodawaj niejawnej logiki handlowej ani gwarancji rentowności.

## 7. Organizacja kodu i jakość

- Każda odpowiedź zawierająca kod powinna być kompletna, samowystarczalna i możliwa do wklejenia do edytora Pine.
- Grupuj kod w kolejności: deklaracja, wejścia, obliczenia globalne, stan, funkcje, logika sygnału, zlecenia, obiekty rysunkowe, wykresy i alerty.
- Wyodrębniaj wspólną logikę do jasno typowanych funkcji, ale nie dodawaj abstrakcji, jeśli pogarsza wykonanie lub czytelność.
- Używaj wymownych nazw i unikaj jednoliterowych identyfikatorów poza krótkimi indeksami pętli.
- Nie pozostawiaj zakomentowanego kodu diagnostycznego, błędów parsera ani martwych elementów interfejsu.
- Zanim oznaczysz kod jako gotowy, sprawdź składnię, typy `bool`, kwalifikatory serii, zasięg funkcji, indeksowanie pustych tablic i brak repaintingu.
- Lokalny syntax highlighter nie zastępuje kompilacji TradingView. Ostatecznie kod należy zweryfikować w edytorze TradingView dla symbolu i timeframe docelowego.
