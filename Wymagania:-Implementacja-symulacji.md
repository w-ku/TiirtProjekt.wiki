#### 01: Implementacja pierwszej wersji symulacji algorytmu wiadrowego

Na podstawie [[modelu symulacji|Model symulacji dla algorytmu wiadrowego]] należy zaimplementować następujące moduły:
* G (generator strumienia zgłoszeń o zadanym rozkładzie) - na razie wymagany jest tylko strumień Poissona o zadanym parametrze &lambda;,
* Kolejka zgłoszeń FCFS,
* Wiadro,
* O (Obiekt decyzyjny).

Symulacja ma umożliwiać:
* uruchomienie jej z zadanym parametrami:
  * czas trwania symulacji
  * &lambda;
  * V<sub>Z</sub>
  * L
* otrzymanie wyniku symulacji w formacie ustalonym z grupą od pomiarów,
* bez względu na format ustalony z grupą od pomiarów, powinna być możliwość otrzymania wyniku na standardowe wyjście

**Zakres iteracji:** 0 - 1

---

# Uwagi, dyskusje
