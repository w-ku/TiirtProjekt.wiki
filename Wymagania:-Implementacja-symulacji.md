# Ogólne wymagania

Ogólnie nt. tego, co trzeba zrobić: [[Cele i ogólne założenia projektu]] (punkty 2, 3).

Model symulacji na wysokim poziomie abstrakcji oraz jego opis: [[Model symulacji dla algorytmu wiadrowego]].


# Argumenty wejściowe

Program powinien dostawać jako argumenty wejściowe:
* warunek zakończenia symulacji
  * czas trwania symulacji (najprawdopodobniej w podany w sekundach)
  * docelowa liczba zaakceptowanych zgłoszeń
* maksymalny rozmiar kolejki zgłoszeń oczekujących: L<sub>Q</sub> &isin; { 0, INF, K }
* maksymalna liczba żetonów w wiadrze: L<sub>Z</sub>
* prędkość napływania żetonów: V<sub>Z</sub>
* typ rozkładu strumienia zgłoszeń (np. "poisson" lub "onoff")
* intensywność zgłoszeń &lambda; (dla obu rozkładów - w rozkładzie On-Off reguluje intensywność zgłoszeń w stanie ON)
* dla strumienia On-Off również:
  * &lambda;<sub>ON</sub> (parametr określający średnią długość okresów czasu w stanie ON)
  * &lambda;<sub>OFF</sub> (parametr określający średnią długość okresów czasu w stanie OFF)
* rodzaj wyjścia (stdout, file) 

# Wyniki

Program powinien zwracać wyniki na standardowe wyjście lub w formie pliku tekstowego. Co od konkretnego formatu wyników, należy porozumieć się z grupą od badań.

Można rozważyć co najmniej dwie propozycje:
* "pełne" wyniki - ppb odrzucenia zgłoszenia i/lub średni czas opóźnienia + wszystkie parametry (L<sub>Q</sub>, L<sub>Z</sub> itd.)
* same ppb odrzucenia zgłoszenia i/lub średni czas opóźnienia

Drugą opcję będzie można w prostszy sposób wykorzystać w przypadku użycia skryptu do testowania programu dla różnych parametrów. Pierwsza opcja może być lepsza przy manualnym testowaniu.

`Tu znajdzie się ustalony format wyników`


# Model architektury symulacji

Poniżej znajduje się proponowany model architektury symulacji. Przez proponowany należy rozumieć, że zaimplementowana symulacja nie musi mu w 100% odpowiadać, w szczególności:
* może zawierać więcej lub mniej funkcji / modułów
* funkcje / moduły mogą się inaczej nazywać (proponowałbym używać jęz. angielskiego w całym kodzie)

Jednak należy pamiętać, że implementacja musi zawierać poprawnie działające: generator strumienia zgłoszeń (o obu rozkładach), wiadro, mechanizm decydujący o losie otrzymanych i oczekujących zgłoszeń oraz mechanizm zbierający dane konieczne do zwrócenia wyniku symulacji.

[[images/arch_impl.png]]

Historia wersji:
* [**1.1 (aktualna)**](https://raw.githubusercontent.com/wiki/w-ku/TiirtProjekt/images/arch_impl.png)
  * dodanie *docelowaLiczbaZgłoszeńZaakceptowanych* do klasy Symulacja
  * uaktualnienie strumienia On-Off
  * zmieniono typ lambd z Integer na Real
* [1.0](https://raw.githubusercontent.com/wiki/w-ku/TiirtProjekt/images/arch_impl-1.0.png)

## Opis

### Time (typ danych)

**Time** jest typem danych reprezentującym jednostkę czasową zegara symulacji (ważne, by typ ten mógł być przekonwertowany na sekundę).

1 s = X Time (sekundy w czasie symulacji)  
1 Time = Y s (sekundy w czasie rzeczywistym)

Uzasadnienie: [w sekcji Uwagi, dyskusje](https://github.com/w-ku/TiirtProjekt/wiki/Wymagania%3A-Implementacja-symulacji#kwestia-time-i-sekundmilisekund).

### Symulacja

Główny moduł programu. Odpowiada za koordynację działania innych modułów. Rozpoczyna i kończy symulację, zwraca wynik.

**czasTrwaniaSymulacji : Time**  
Czas trwania symulacji podawany jako argument całego programu, przechowywany w jednostkach **Time**. Wykorzystywany do wykrycia momentu zakończenia symulacji.

**docelowaLiczbaZgłoszeńZaakceptowanych : Integer**  
Alternatywny warunek stopu symulacji. Symulacja powinna zakończyć się po osiągnięciu docelowej liczby zaakceptowanych zgłoszeń.

**rozpocznijSymulację() : void**  
Inicjalizuje wszystkie składowe systemu (**Zegar**, **GeneratorStrumieniaZgłoszeń**, **ModułDecydujący**).

**zakończSymulację() : void**  
Wywoływana po osiągnięciu przez zegar czasu wynoszącego czasTrwaniaSymulacji. Wykorzystuje **ModułStatystyczny** do utworzenia **Wyniku**. Bezpośrednio po tym następuje zakończenie programu.


### Zegar

Obiekt posiadany przez **Symulację**. Jest wykorzystywany do kontrolowania czasu trwania symulacji i nadawania czasów wysłania/otrzymania/akceptacji zgłoszeniom.


### GeneratorStrumieniaZgłoszeń

Obiekt posiadany przez **Symulację**. **GSZPoisson** generuje strumień zgłoszeń o rozkładzie Poissona z parametrem &lambda;, **GSZOnOff** - o rozkładzie On-Off z parametrami &lambda;, &lambda;<sub>ON</sub> i &lambda;<sub>OFF</sub>.

**inicjalizujStrumień() : void**  
Zaczyna generować obiekty klasy **Zgłoszenie** i wysyła je do określonego obiektu klasy **ModułDecydujący** wedle ustalonego rozkładu.


### ModułDecydujący

Obiekt posiadany przez **Symulację**. Posiada obiekt **KolejkaZgłoszeń** i **Wiadro** oraz referencje do **ModułStatystyczny** i otrzymanych **Zgłoszenie**.

**inicjalizuj() : void**  
Inicjalizuje **KolejkaZgłoszeń**, **Wiadro**, **ModułStatystyczny**.

**podejmijDecyzję(z : Zgłoszenie) : void**  
Podejmuje decyzję odnośnie konkretnego zgłoszenia zależnie od jego stanu i L<sub>Q</sub>:
* Jeśli stan zgłoszenia to "otrzymane" i L<sub>Q</sub> = 0, podejmujemy decyzję czy zgłoszenie odrzucić czy zaakceptować na podstawie **wiadro.zabierzŻetony(1)**,
* Jeśli stan zgłoszenia to "otrzymane" i L<sub>Q</sub> = INF lub l<sub>Q</sub> < L<sub>Q</sub>, dodajemy zgłoszenie do kolejki zgłoszeń,
* Jeśli stan zgłoszenia to "otrzymane" i l<sub>Q</sub> = L<sub>Q</sub>, odrzucamy zgłoszenie,
* Jeśli stan zgłoszenia to "oczekujące" i znajduje się ono na przedzie kolejki, podejmujemy decyzję czy zgłoszenie zaakceptować na podstawie **wiadro.zabierzŻetony(1)**.

W każdym z przypadków należy odpowiednio aktualizować obiekty **KolejkaZgłoszeń** i **ModułStatystyczny**.

**UWAGA: Należy zaprojektować sposób wywoływania tej metody w odpowiednich momentach, czyli w momencie pojawienia się nowego żetonu w wiadrze (z poziomu Wiadra) oraz w momencie otrzymania zgłoszenia przez ModułDecydujący. Zostawiam to grupie implementującej symulację.**


### Wiadro

Obiekt powiązany z obiektem klasy **ModułDecydujący**.

**inicjalizuj() : void**  
Inicjalizuje wiadro, tj. rozpoczyna dodawać do niego żetony z określoną prędkością. Możemy przyjąć, że początkowo l<sub>Z</sub> = L<sub>Q</sub> (startujemy z pełnym wiadrem).

**UWAGA: Należy zaprojektować mechanizm dostarczania żetonów z określoną prędkością. Zostawiam to grupie implementującej symulację.**

**zabierzŻetony(k : Integer = 1) : Boolean**  
Sprawdza, czy w wiadrze jest k żetonów (domyślnie k = 1). Jeżeli są, to k żetonów zostaje zabranych z wiadra i funkcja zwraca *true*. Wpp. żadne żetony nie są zabierane z wiadra, a funkcja zwraca *false*.


### KolejkaZgłoszeń

Kolejka przechowująca co najwyżej L<sub>Q</sub> zgłoszeń w stanie oczekującym.

**front() : Zgłoszenie**  
Zwraca zgłoszenie z przodu kolejki.

**usuńFront() : void**  
Usuwa zgłoszenie z przodu kolejki.

**dodaj(z : Zgłoszenie) : void**  
Dodaje zgłoszenie na koniec kolejki. Tutaj też może być ustawiany stan zgłoszenia na "oczekujące".


### Zgłoszenie

Obiekty tej klasy są generowane przez **GeneratorStrumieniaZgłoszeń**. Charakteryzują się stanem i czasami wysłania, otrzymania (przez moduł decydujący) i akceptacji. Róznica między czasem akceptacji a czasem otrzymania może być wykorzystana do obliczenia średniego czasu oczekiwania zgłoszeń (w module statystycznym).


### ModułStatystyczny

Zawiera dane statystyczne takie jak liczba otrzymanych/zaakceptowanych/odrzuconych zgłoszeń i sumaryczny czas oczekiwania zgłoszeń, które zostały już zaakceptowane. Dane te muszą być uaktualniane w czasie działania symulacji. Na koniec wyliczane są na ich podstawie prawdopodobieństwo odrzucenia zgłoszenia i średni czas oczekiwania zgłoszenia.


### Wynik

Obiekt tworzony na koniec symulacji. Zawiera kompletne informacje na temat parametrów symulacji i wyników. Jego zawartość może być zapisana do pliku. Średni czas oczekiwania musi zostać przekonwertowany na s lub ms.


# Wymagania względem wersji projektu

## Wersja 1.

Plan minimum:
- [ ] stworzenie szkieletu programu (klasy z polami, bez zaimplementowanych funkcji)
- [ ] zaimplementowanie klasy Zegar (lub wykorzystać istniejące mechanizmy w danym języku)
- [ ] zaimplementowanie klasy Zgłoszenie
- [ ] zaimplementowanie klas GeneratorStrumieniaZgłoszeń i GSZPoisson
- [ ] zaimplementowanie klasy Symulacja (w zakresie Zegar i GeneratorStrumieniaZgłoszeń)

Docelowo (to co wyżej, plus):
- [ ] zaimplementowanie klasy ModułDecydujący z ograniczeniem zakresu do przypadku L<sub>Q</sub> = 0, a więc odpada logika związana z kolejką i zarządzaniem oczekującymi zgłoszeniami (otrzymane zgłoszenia od razu akceptujemy bądź odrzucamy)
- [ ] zaimplementowanie klasy Wiadro z ograniczeniem zakresu do przypadku L<sub>Q</sub> = 0 (odpada konieczność informowania modułu decydującego o nowych żetonach)
- [ ] zaimplementowanie klasy ModułStatystyczny z ograniczeniem zakresu do prawdopodobieństwa odrzucenia zgłoszenia
- [ ] zaimplementowanie klasy Wynik z ograniczeniem zakresu do prawdopodobieństwa odrzucenia zgłoszenia
- [ ] zaimplementowanie klasy Symulacja (w zakresie wystarczającym do działania wyżej wymienionych modułów)


## Wersja 2.

- [ ] zaimplementowanie klasy GSZOnOff
- [ ] zaimplementowanie klasy Symulacja w pełnym zakresie
- [ ] zaimplementowanie klasy KolejkaZgłoszeń
- [ ] zaimplementowanie klasy ModułDecydujący w pełnym zakresie
- [ ] zaimplementowanie klasy Wiadro w pełnym zakresie
- [ ] zaimplementowanie klasy ModułStatystyczny w pełnym zakresie
- [ ] zaimplementowanie klasy Wynik w pełnym zakresie
- [ ] dostarczenie grupie od raportu opisu implementacji (kilka paragrafów na temat sposobu implementacji i możliwości programu)

---

# Uwagi, dyskusje

## Kwestia Time i sekund/milisekund

Wykorzystanie jednostki Time może usprawnić badania. Przypuśćmy, że chcemy uruchomić symulację trwającą 600 sekund przy &lambda; = 10 (średnio 10 zgłoszeń na sekundę). Przyjmijmy przykładowo, że pojedyncza jednostka Time trwa 1 milisekundę czasu rzeczywistego. Zakładając, że 1 sekunda czasu symulacji odpowiada 100 jednostkom Time, potrzebujemy 600 * 100 * 0.001 = 60 sekund czasu rzeczywistego na przeprowadzenie symulacji, a więc 1 minutę zamiast 10.

## Kwestia synchronizacji

Należy zdecydować się na sposób synchronizacji działania poszczególnych składowych programu.

Propozycje:

#### Wątki

Klasa **Symulacja** jest głównym wątkiem, który uruchamia i kończy wątki: **Zegar**, **GeneratorStrumieniaZgłoszeń**, **ModułDecydujący**, **Wiadro**. Najlepiej, aby wątki sygnalizowały inne wątki w odpowiednich momentach, np. wiadro sygnalizuje modułDecydujący w momencie napłynięcia żetonu, generatorStrumieniaZgłoszeń sygnalizuje modułDecydujący w momencie wysłania zgłoszenia, zegar sygnalizuje symulacji, że czas trwania symulacji został osiągnięty. Mniej ładną alternatywą są pętle w wątkach, które bez przerwy sprawdzają wyżej wymienione rzeczy.

#### Sterowanie w klasie Symulacja

Rozwiązanie mniej eleganckie, lecz prostsze: zawarcie metody "tick()" w klasach **Symulacja**, **Zegar**, **GeneratorStrumieniaZgłoszeń**, **ModułDecydujący**, **Wiadro**. Metoda ta zawierałaby czynności wykonywane przez poszczególne moduły w jednostce czasu Time.
* symulacja.tick() wywołuje generatorStrumieniaZgłoszeń.tick(), wiadro.tick(), modułDecydujący.tick(), zegar.tick().
* generatorStrumieniaZgłoszeń.tick() losuje zgodnie z ustalonym rozkładem ppb, czy wysłać w danej chwili zgłoszenie, czy nie.
* wiadro.tick() sprawdza, czy w danej chwili należy dodać żeton do wiadra.
* modułDecydujący.tick() sprawdza, czy przybyło nowe zgłoszenie (jeśli tak, podejmuje decyzję dot. akceptacji/odrzucenia/dodania do kolejki). Następnie sprawdza, czy zgłoszenie z frontu kolejki może zostać zaakceptowane.
* zegar.tick() inkrementuje wartość czasu zegara.

Należy zauważyć, że w tym zadaniu klasa Zegar jest raczej zbędna, ponieważ aktualny czas symulacji możemy trzymać i uaktualniać w klasie Symulacja.
