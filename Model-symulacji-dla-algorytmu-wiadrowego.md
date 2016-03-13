# Diagram obrazujący model

[[images/model-alg-wiadr.png]]

# Opis modelu

### **G** - generator strumienia zgłoszeń o zadanym rozkładzie

W **wersji 1.** projektu (patrz: [[Terminarz]]), generator ma potrafić generować strumień zgłoszeń o rozkładzie Poissona z zadanym parametrem &lambda; (średnia intensywność zgłoszeń).

W **wersji 2.** należy dodać możliwość generowania strumienia o rozkładzie On-Off z zadanymi parametrami R<sub>ON</sub> i &lambda;, tj. strumienia, który w stanie ON ma rozkład Poissona z parametrem &lambda;, a w stanie OFF nie wysyła żadnych zgłoszeń. R<sub>ON</sub> określa stosunek czasu w stanie ON do całkowitego czasu trwania symulacji. Np. jeżeli R<sub>ON</sub> = 10%, a symulacja trwa 10 minut, to strumień powinien być w stanie ON przez 1 minutę w ramach trwania całej symulacji.


### Kolejka zgłoszeń FCFS (first-come, first-served)

Kolejka zgłoszeń wygenerowanych przez G. Ostatnio nadeszłe zgłoszenia lądują na końcu kolejki.


### Wiadro

Obiekt charakteryzujący się parametrem L (maksymalna liczba żetonów) oraz V<sub>Z</sub> (prędkość napływania żetonów). Oprócz tego wiadro pamięta aktualną liczbę żetonów.


### D - obiekt decyzyjny

Na podstawie stanu wiadra podejmuje decyzję, czy przyjąć zgłoszenie z przodu kolejki FCFS, czy je odrzucić. Jeżeli w wiadrze znajdują się żetony, zgłoszenie zostaje zaakceptowane, a z wiadra zostaje wyciągnięty jeden żeton. Wpp. zgłoszenie zostaje odrzucone.


### Kolejka zgłoszeń zaakceptowanych

Kolejka (również FCFS) przechowująca zgłoszenia zaakceptowane przez D, które oczekują na obsługę przez O.

**Uwaga:** Ten element systemu nie jest niezbędny do rozwiązania problemu kontroli dostępu, jednak jego wcześniejsze zaimplementowanie może ułatwić ewentualne rozszerzenia.

### O - obiekt obsługujący zgłoszenia

Obiekt obsługujący zgłoszenia z ustaloną prędkością V<sub>O</sub>. Jeżeli O aktualnie nie obsługuje zgłoszenia i kolejka zgłoszeń zaakceptowanych nie jest pusta, to O bierze pierwszy element kolejki i obsługuje go z prędkoscią V<sub>O</sub>.

**Uwaga:** Ten element systemu nie jest niezbędny do rozwiązania problemu kontroli dostępu, jednak jego wcześniejsze zaimplementowanie może ułatwić ewentualne rozszerzenia.