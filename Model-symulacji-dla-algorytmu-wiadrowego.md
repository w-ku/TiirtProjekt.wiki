# Cele

Symulacja ma na celu umożliwienie przetestowania rozpatrywanej wersji algorytmu wiadra z żetonami dla następujących problemów kontroli dostępu:
* bez kolejki zgłoszeń oczekujących (L<sub>Q</sub> = 0),
* z nieskończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = &#x221e;),
* ze skończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = K).

Dla każdego problemu należy rozważyć dwa przypadki (podproblemy):
* równomierne przybywanie zgłoszeń: strumień zgłoszeń o rozkładzie Poissona z ustalonym parametrem &lambda;,
* "wybuchy" zgłoszeń: strumień zgłoszeń o rozkładzie On-Off z ustalonymi parametrami R<sub>ON</sub> (stosunek czasu w stanie ON do sumarycznego czasu działania symulacji) i &lambda; (intensywność przybywania zgłoszeń w stanie ON).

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

Generator potrafi generować wybrany strumień zgłoszeń:
* o rozkładzie Poissona z zadanym parametrem &lambda; (średnia intensywność zgłoszeń),
* o rozkładzie On-Off z zadanymi parametrami R<sub>ON</sub> i &lambda;, tj. strumienia, który w stanie ON ma rozkład Poissona z parametrem &lambda;, a w stanie OFF nie wysyła żadnych zgłoszeń. R<sub>ON</sub> określa stosunek czasu w stanie ON do całkowitego czasu trwania symulacji. Np. jeżeli R<sub>ON</sub> = 10%, a symulacja trwa 10 minut, to strumień powinien być w stanie ON przez 1 minutę w ramach trwania całej symulacji.

Zgłoszenie zawiera w sobie czas jego wysłania.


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
