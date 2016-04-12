# Cele

Symulacja ma na celu umożliwienie przetestowania rozpatrywanej wersji algorytmu wiadra z żetonami dla następujących problemów kontroli dostępu:
* bez kolejki zgłoszeń oczekujących (L<sub>Q</sub> = 0),
* z nieskończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = &#x221e;),
* ze skończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = K).

Dla każdego problemu należy rozważyć dwa przypadki (podproblemy):
* równomierne przybywanie zgłoszeń: strumień zgłoszeń o rozkładzie Poissona z ustalonym parametrem &lambda;,
* "wybuchy" zgłoszeń: strumień zgłoszeń o rozkładzie On-Off z ustalonymi parametrami &lambda;<sub>ON</sub> (parametr określający średnią długość okresów czasu w stanie ON), &lambda;<sub>OFF</sub> (parametr określający średnią długość okresów czasu w stanie OFF) i &lambda; (intensywność przybywania zgłoszeń w stanie ON).

Zakładamy, że:
- wszystkie zgłoszenia należą do tej samej klasy i "kosztują" jeden żeton,
- kolejka zgłoszeń oczekujących jest kolejką typu FCFS (first-come, first-served).

# Wersja problemu: L<sub>Q</sub> = 0

[[images/sym-no-queue.png]]


# Wersja problemu: L<sub>Q</sub> = &#x221e;

[[images/sym-infinite-queue.png]]


# Wersja problemu: L<sub>Q</sub> = K

[[images/sym-finite-queue.png]]

# Opis modelu

Bez wgłębiania się w konkretną architekturę systemu symulacyjnego, w modelu symulacji można wyróżnić następujące składowe:

### Generator strumienia zgłoszeń o zadanym rozkładzie

Generator potrafi generować strumień zgłoszeń o zadanym rozkładzie.

#### Generator strumienia zgłoszeń o rozkładzie Poissona

Parametry:
* &lambda; - średnia intensywność zgłoszeń

&lambda; określa średnią liczbę zgłoszeń w ustalonym przedziale czasowym (sekundzie). Długość odstępów czasu pomiędzy kolejnymi zgłoszeniami jest zadana [rozkładem wykładniczym](https://en.wikipedia.org/wiki/Exponential_distribution) z parametrem &lambda; (średnia długość wynosi &lambda;<sup>-1</sup>).

Najlepiej, aby generator generował długości odstępów między kolejnymi zgłoszeniami.

#### Generator strumienia zgłoszeń o rozkładzie On-Off

Parametry:
* &lambda;<sub>OFF</sub> - średnia długość okresów czasu w stanie OFF
* &lambda;<sub>ON</sub> - średnia długość okresów czasu w stanie ON
* &lambda; - średnia intensywność zgłoszeń w stanie ON

Przyjmujemy następujące założenia:
* stanem początkowym jest OFF
* &lambda;<sub>ON</sub>, &lambda;<sub>OFF</sub> i &lambda; są niezależne od siebie

Generator strumienia o rozkładzie On-Off składa się z trzech generatorów:
* generator długości okresów czasu w stanie OFF (zadanych rozkładem wykładniczym z parametrem &lambda;<sub>OFF</sub>)
* generator długości okresów czasu w stanie ON (zadanych rozkładem wykładniczym z parametrem &lambda;<sub>ON</sub>)
* generator długości odstępów czasu pomiędzy kolejnymi zgłoszeniami wysyłanymi w stanie ON (zadanych rozkładem wykładniczym z parametrem &lambda;)

Sposób działania strumienia On-Off zaprezentowano na poniższym obrazku:

[[images/on-off-example.png]]

Proszę zauważyć, że:
* długości okresów (t<sub>0</sub>, t<sub>1</sub>), (t<sub>2</sub>, t<sub>3</sub>), (t<sub>4</sub>, t<sub>5</sub>), (t<sub>6</sub>, t<sub>7</sub>) są generowane przez generator rozkładu wykładniczego z parametrem &lambda;<sub>OFF</sub>
* długości okresów (t<sub>1</sub>, t<sub>2</sub>), (t<sub>3</sub>, t<sub>4</sub>), (t<sub>5</sub>, t<sub>6</sub>), (t<sub>7</sub>, t<sub>8</sub>) są generowane przez generator rozkładu wykładniczego z parametrem &lambda;<sub>ON</sub>
* długości odstępów czasu pomiędzy kolejnymi zgłoszeniami w ramach każdego osobnego okresu w stanie ON są generowane przez generator rozkładu wykładniczego z parametrem &lambda;


### Wiadro

Obiekt charakteryzujący się parametrem L<sub>Z</sub> (maksymalna liczba żetonów) oraz V<sub>Z</sub> (prędkość napływania żetonów). Oprócz tego wiadro pamięta aktualną liczbę żetonów.


### Moduł decydujący

Moduł symulacji podejmujący decyzję o zaakceptowaniu bądź odrzuceniu zgłoszenia na podstawie obecnego stanu wiadra. Otrzymuje zgłoszenia wygenerowane przez G.

Zachowanie modułu różni się w zależności od wersji problemu. Dla wersji:
* L<sub>Q</sub> = 0 - zgłoszenie zostaje zaakceptowane, jeżeli w wiadrze znajduje się żeton (żeton zostaje wyciągnięty z wiadra). Wpp. zgłoszenie zostaje odrzucone.
* L<sub>Q</sub> = &#x221e; - zgłoszenie trafia na koniec kolejki FCFS. Tak długo, jak w wiadrze znajduje się żeton, pierwsze zgłoszenie z kolejki jest akceptowane.
* L<sub>Q</sub> = K - zgłoszenie trafia na koniec kolejki, jeśli jest w niej miejsce (mniej niż K zgłoszeń). Wpp. zostaje odrzucone. Tak długo, jak w wiadrze znajduje się żeton, pierwsze zgłoszenie z kolejki jest akceptowane.


### Inne

Oprócz tych składowych konieczne jest zapewnienie mechanizmu zbierającego dane statystyczne (wykorzystywane do obliczania wyników) oraz mechanizm koordynujący pracę wymienionych składowych.

---

# Uwagi, dyskusje
