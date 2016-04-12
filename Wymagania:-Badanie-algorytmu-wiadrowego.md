# Ogólne wymagania

Ogólnie nt. tego, co trzeba zrobić: [[Cele i ogólne założenia projektu]] (punkty 4, 5, 6).

Punkt 6. (*"skonfrontowanie wyników z obecnym stanem wiedzy poznanym w ramach studiów literaturowych"*) należy skonsultować z grupą od teorii.


## Badania

Należy ustalić ten sam warunek stopu dla przypadków testowych. Warunkiem stopu będzie najprawdopodobniej docelowa liczba zaakceptowanych zgłoszeń (podawana programowi jako argument).

### Badania dla strumienia o rozkładzie Poissona

Parametry:

1. Rozmiar kolejki zgłoszeń oczekujących: L<sub>Q</sub> &isin; { 0, &#x221e;, L<sub>Q<sub>1</sub></sub>, L<sub>Q<sub>2</sub></sub>, L<sub>Q<sub>3</sub></sub>, ... }
2. Maksymalna liczba żetonów w wiadrze: L<sub>Z</sub> &isin; { L<sub>Z<sub>1</sub></sub>, L<sub>Z<sub>2</sub></sub>, L<sub>Z<sub>3</sub></sub>, ... }
3. Prędkość napływania żetonów: V<sub>Z</sub> &isin; { V<sub>Z<sub>1</sub></sub>, V<sub>Z<sub>2</sub></sub>, V<sub>Z<sub>3</sub></sub>, ... }
4. Intensywność zgłoszeń: &lambda; &isin; { &lambda;<sub>1</sub>, &lambda;<sub>2</sub>, ..., &lambda;<sub>max</sub> }

Ustalone wartości parametrów:

| L<sub>Q</sub>             | Wartość |
|---------------------------|---------|
| L<sub>Q<sub>1</sub></sub> |   10    |
| L<sub>Q<sub>2</sub></sub> |   25    |
| L<sub>Q<sub>3</sub></sub> |   50    |
| L<sub>Q<sub>4</sub></sub> |   75    |

| L<sub>Z</sub>             | Wartość |
|---------------------------|---------|
| L<sub>Z<sub>1</sub></sub> |    25   |
| L<sub>Z<sub>2</sub></sub> |    50   |
| L<sub>Z<sub>3</sub></sub> |   100   |
| L<sub>Z<sub>4</sub></sub> |   200   |

| V<sub>Z</sub>             | Wartość |
|---------------------------|---------|
| V<sub>Z<sub>1</sub></sub> |    4    |
| V<sub>Z<sub>2</sub></sub> |    8    |
| V<sub>Z<sub>3</sub></sub> |   16    |
| V<sub>Z<sub>4</sub></sub> |   32    |

| &lambda;                         | Wartość |
|----------------------------------|---------|
| ile wartości &lambda;            |   25    |
| odstęp między kolejnymi &lambda; |    2    |


### Badania dla strumienia o rozkładzie On-Off

Parametry:

1. Rozmiar kolejki zgłoszeń oczekujących: L<sub>Q</sub> &isin; { 0, &#x221e;, L<sub>Q<sub>1</sub></sub>, L<sub>Q<sub>2</sub></sub>, L<sub>Q<sub>3</sub></sub>, ... }
2. Maksymalna liczba żetonów w wiadrze: L<sub>Z</sub> &isin; { L<sub>Z<sub>1</sub></sub>, L<sub>Z<sub>2</sub></sub>, L<sub>Z<sub>3</sub></sub>, ... }
3. Prędkość napływania żetonów: V<sub>Z</sub> &isin; { V<sub>Z<sub>1</sub></sub>, V<sub>Z<sub>2</sub></sub>, V<sub>Z<sub>3</sub></sub>, ... }
4. Średnia długość okresów czasu w stanie ON: &lambda;<sub>ON</sub> &isin; { &lambda;<sub>ON<sub>1</sub></sub>, &lambda;<sub>ON<sub>2</sub></sub>, &lambda;<sub>ON<sub>3</sub></sub>, ... }
5. Średnia długość okresów czasu w stanie OFF: &lambda;<sub>OFF</sub> &isin; { &lambda;<sub>OFF<sub>1</sub></sub>, &lambda;<sub>OFF<sub>2</sub></sub>, &lambda;<sub>OFF<sub>3</sub></sub>, ... }
6. Intensywność zgłoszeń: &lambda; &isin; { &lambda;<sub>1</sub>, &lambda;<sub>2</sub>, ..., &lambda;<sub>max</sub> }

Ustalone wartości parametrów:

| L<sub>Q</sub>             | Wartość |
|---------------------------|---------|
| L<sub>Q<sub>1</sub></sub> |         |
| L<sub>Q<sub>2</sub></sub> |         |
| L<sub>Q<sub>3</sub></sub> |         |
| ...                       |         |

| L<sub>Z</sub>             | Wartość |
|---------------------------|---------|
| L<sub>Z<sub>1</sub></sub> |         |
| L<sub>Z<sub>2</sub></sub> |         |
| L<sub>Z<sub>3</sub></sub> |         |
| ...                       |         |

| V<sub>Z</sub>             | Wartość |
|---------------------------|---------|
| V<sub>Z<sub>1</sub></sub> |         |
| V<sub>Z<sub>2</sub></sub> |         |
| V<sub>Z<sub>3</sub></sub> |         |
| ...                       |         |

| &lambda;<sub>ON</sub>             | Wartość |
|-----------------------------------|---------|
| &lambda;<sub>ON<sub>1</sub></sub> |         |
| &lambda;<sub>ON<sub>2</sub></sub> |         |
| &lambda;<sub>ON<sub>3</sub></sub> |         |
| ...                               |         |

| &lambda;<sub>OFF</sub>             | Wartość |
|------------------------------------|---------|
| &lambda;<sub>OFF<sub>1</sub></sub> |         |
| &lambda;<sub>OFF<sub>2</sub></sub> |         |
| &lambda;<sub>OFF<sub>3</sub></sub> |         |
| ...                                |         |

| &lambda;                         | Wartość |
|----------------------------------|---------|
| ile wartości &lambda;            |         |
| odstęp między kolejnymi &lambda; |         |


## Wizualizacja

Wizualizacja wyników polega na przedstawieniu ich w formie obrazków zawierających odpowiednio pogrupowane i opisane wykresy.

### Badania dla strumienia o rozkładzie Poissona

Należy wykonać dwa typy wykresów:
* Prawdopodobieństwo odrzucenia zgłoszenia (przypadki L<sub>Q</sub> = 0 oraz L<sub>Q</sub> = K)
  * OX - &lambda; rosnąca od 0 do ustalonego &lambda;<sub>max</sub>
  * OY - prawdopodobieństwo odrzucenia zgłoszenia (wartości z przedziału [0, 1])
* Średnie opóźnienie złoszenia (przypadki L<sub>Q</sub> = &#x221e; oraz L<sub>Q</sub> = K)
  * OX - &lambda; rosnąca od 0 do ustalonego &lambda;<sub>max</sub>
  * OY - średnie opóźnienie złoszenia

Na jednym obrazku powinno znaleźć się kilka wykresów pogrupowanych względem L<sub>Q</sub> oraz jednego z ustalonych parametrów wiadra, tj.:
* dla ustalonych L<sub>Q</sub> i L<sub>Z</sub> na obrazku powinny się znaleźć wykresy odpowiadające rozważanym wartościom V<sub>Z<sub>1</sub></sub>, V<sub>Z<sub>2</sub></sub>, ... 
* dla ustalonych L<sub>Q</sub> i V<sub>Z</sub> na obrazku powinny się znaleźć wykresy odpowiadające rozważanym wartościom L<sub>Z<sub>1</sub></sub>, L<sub>Z<sub>2</sub></sub>, ... 

### Badania dla strumienia o rozkładzie On-Off

Typy wykresów takie same jak w przypadku strumienia o rozkładzie Poissona.

Na jednym obrazku powinno znaleźć się kilka wykresów pogrupowanych względem L<sub>Q</sub>, ustalonych &lambda;<sub>ON</sub>, &lambda;<sub>OFF</sub> oraz jednego z ustalonych parametrów wiadra, tj.:
* dla ustalonych L<sub>Q</sub>, &lambda;<sub>ON</sub>, &lambda;<sub>OFF</sub> i L<sub>Z</sub> na obrazku powinny się znaleźć wykresy odpowiadające rozważanym wartościom V<sub>Z<sub>1</sub></sub>, V<sub>Z<sub>2</sub></sub>, ... 
* dla ustalonych L<sub>Q</sub>, &lambda;<sub>ON</sub>, &lambda;<sub>OFF</sub> i V<sub>Z</sub> na obrazku powinny się znaleźć wykresy odpowiadające rozważanym wartościom L<sub>Z<sub>1</sub></sub>, L<sub>Z<sub>2</sub></sub>, ... 


## Wnioski i opis sposobu przeprowadzenia badań

Należy sformułować wnioski na podstawie przeprowadzonych badań, m.in.:
* ogólna charakterystyka wykresów (jak wzrost &lambda; wpływa na badane wartości)
* wartości graniczne &lambda; dla konkretnych zestawów parametrów wiadra (czyli jak bardzo intensywny strumień wiadro o danych parametrach jest w stanie obsłużyć)
* jak otrzymane wyniki mają się do obecnego stanu wiedzy (uzgodnić z grupą od teorii)

Lista zostanie poszerzona/dospecyfikowana później (w czasie prac na 2. wersją projektu).

Oprócz tego należy opisać sposób przeprowadzonych badań, a więc użyte parametry, czas trwania symulacji, ilość powtórzeń dla tych samych parametrów, użycie skryptów, narzędzi do wizualizacji itp.


# Wymagania względem wersji projektu

## Wersja 1.

- [ ] podjęcie decyzji odnośnie sposobu wizualizacji wyników (jaka technologia)
- [ ] opcjonalnie - w razie braku przeprowadzonych badań - zaprezentowanie przykładowych wizualizacji dla obydwu typów wykresów (dla testowych danych)
- [ ] określenie wartości parametrów, dla jakich będą przeprowadzone badania symulacji z generatorem strumienia zgłoszeń o rozkładzie Poissona
- [ ] wykonanie co najmniej części badań dla symulacji z generatorem strumienia zgłoszeń o rozkładzie Poissona
- [ ] wykonanie wizualizacji dla wyników badań z poprzedniego punktu
- [ ] opisanie sposobu przeprowadzenia badań
- [ ] dostarczenie grupie od raportu dotychczasowych rezultatów pracy

## Wersja 2.

- [ ] określenie wartości parametrów, dla jakich będą przeprowadzone kompletne badania symulacji z generatorem strumienia zgłoszeń o rozkładzie Poissona oraz On-Off
- [ ] wykonanie kompletnych badań dla symulacji z generatorem strumienia zgłoszeń o rozkładzie Poissona
- [ ] wykonanie wizualizacji dla wyników badań z poprzedniego punktu
- [ ] wykonanie kompletnych badań dla symulacji z generatorem strumienia zgłoszeń o rozkładzie On-Off
- [ ] wykonanie wizualizacji dla wyników badań z poprzedniego punktu
- [ ] opisanie sposobu przeprowadzenia badań
- [ ] sformułowanie wniosków na podstawie wyników eksperymentów
- [ ] jeżeli to możliwe - skonfrontowanie ich z obecnym stanem wiedzy poznanym w ramach studiów literaturowych (współpraca z grupą od teorii)
- [ ] wybranie najbardziej reprezentacyjnych zwizualizowanych wyników (w przypadku bardzo dużej liczby obrazków)
- [ ] dostarczenie grupie od raportu rezultatów pracy (wybrane obrazki, wnioski)

---

# Uwagi, dyskusje
