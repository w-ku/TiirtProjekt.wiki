#### 01: Ustalenie sposobu przeprowadzenia pomiarów dla symulacji algorytmu wiadrowego

Należy zdecydować się na sposób, w jaki zostaną przeprowadzone pomiary.

Należy ten sposób uzgodnić z grupą od implementacji algorytmu wiadrowego. Jednocześnie należy uzgodnić z grupą od implementacji algorytmu alternatywnego, czy nie dałoby się tego sposobu wykorzystać w jej przypadku.

**Zakres iteracji:** 0 - 1

---

#### 02: Ustalenie sposobu wizualizacji wyników pomiarów dla symulacji algorytmu wiadrowego

Wyniki pomiarów powinny mieć postać wykresów funkcji. Najlepiej, aby na jednym układzie współrzędnych można było przedstawić kilka wykresów.

Należy zdecydować się na sposób, jakim ten efekt może być osiągnięty.

Należy ten sposób uzgodnić z grupą od implementacji algorytmu wiadrowego. Jednocześnie należy uzgodnić z grupą od implementacji algorytmu alternatywnego, czy nie dałoby się tego sposobu wykorzystać w jej przypadku.

Należy uwzględnić:
* możliwość zrobienia wizualizacji bezpośrednio w aplikacji (w tym wypadku osoba przydzielona będzie pracować nad tym samym kodem, co osoby od implementacji),
* łatwość eksportu do pliku graficznego,
* sparametryzowanie osi - w późniejszym etapie będzie konieczne przetestowanie strumienia zgłoszeń o rozkładzie on-off, co oznacza, że lambda będzie ustalonym parametrem, a nie zmienną. Oprócz tego być może dałoby się wykorzystać tę wizualizację do zaprezentowania wyników porównania z algorytmem alternatywnym.

**Zakres iteracji:** 0 - 1

---

#### 03: Przeprowadzenie pomiarów dla symulacji algorytmu wiadrowego dla strumienia zgłoszeń o rozkładzie Poissona

Dla ustalonych L oraz V<sub>Z</sub> zmierzyć prawdopodobieństwo odrzucenia zgłoszenia dla powiększającej się wartości &lambda;.

Propozycja sposobu: Ustalamy jakieś L oraz V<sub>Z</sub>. Dla zwiększającej się &lambda; uruchamiamy symulację na określony czas. Po jego upływie znamy liczbę zaakceptowanych i odrzuconych zgłoszeń. Próbę wypada powtórzyć kilka razy i wyznaczyć średnią stosunku odrzuconych zgłoszeń do wszystkich zgłoszeń.

Należy opisać sposób przeprowadzenia eksperymentów.

**Zakres iteracji:** 2

---

#### 04: Wizualizacja wyników pomiarów dla symulacji algorytmu wiadrowego dla strumienia zgłoszeń o rozkładzie Poissona

Wyniki pomiarów powinny mieć postać wykresów funkcji przyporządkowującej prawdopodobieństwo odrzucenia zgłoszenia wartościom &lambda; (dla ustalonych L oraz V<sub>Z</sub>). Najlepiej, aby na jednym układzie współrzędnych można było przedstawić kilka wykresów (np. trzy wykresy dla ustalonej V<sub>Z</sub> oraz L równych odpowiednio 5, 10, 15).

**Zakres iteracji:** 2

---

#### 05: Przeprowadzenie pomiarów dla symulacji algorytmu wiadrowego dla strumienia zgłoszeń o rozkładzie On-Off

Dla ustalonych L, V<sub>Z</sub> oraz &lambda; zmierzyć prawdopodobieństwo odrzucenia zgłoszenia dla powiększającej się wartości R<sub>ON</sub>.

Należy opisać sposób przeprowadzenia eksperymentów.

**Zakres iteracji:** 3 - 4

---

#### 06: Wizualizacja wyników pomiarów dla symulacji algorytmu wiadrowego dla strumienia zgłoszeń o rozkładzie On-Off

Wyniki pomiarów powinny mieć postać wykresów funkcji przyporządkowującej prawdopodobieństwo odrzucenia zgłoszenia wartościom R<sub>ON</sub> (dla ustalonych L, V<sub>Z</sub> oraz &lambda;). Najlepiej, aby na jednym układzie współrzędnych można było przedstawić kilka wykresów.

**Zakres iteracji:** 3 - 4

---

#### 07: Ustalenie formatu danych przekazanych grupie od raportu

Grupie od raportu należy dostarczyć obrazki z wykresami, opis przeprowadzonego badania (wybrane kombinacje parametrów itp.) i wnioski.

**Zakres iteracji:** 2 - 4

---

#### 08: Ustalenie formatu danych przekazanych grupie od algorytmu alternatywnego

Grupie od algorytmu alternatywnego należy dostarczyć wyniki pomiarów w takiej formie, by mogły być one wykorzystane do porównania obu algorytmów.

W skrócie:
* dla pomiarów z wykorzystaniem rozkładu Poissona: prawdopodobieństwo odrzucenia zgłoszenia wyliczone dla każdej rozważanej krotki (L, V<sub>Z</sub>, &lambda;),
* dla pomiarów z wykorzystaniem rozkładu On-Off: prawdopodobieństwo odrzucenia zgłoszenia wyliczone dla każdej rozważanej krotki (L, V<sub>Z</sub>, &lambda;, R<sub>ON</sub>).

Proszę ustalić szczegóły z grupą od alg. alternatywnego (może jakiś inny format będzie wygodniejszy).

**Zakres iteracji:** 0 - 4

---

# Uwagi, dyskusje

