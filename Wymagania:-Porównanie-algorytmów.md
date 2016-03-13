#### 01: Ustalenie sposobu przeprowadzenia pomiarów dla symulacji algorytmu alternatywnego

Dla alternatywnego algorytmu należy przeprowadzić analogiczne badania do badań przeprowadzonych dla algorytmu symulacyjnego, tzn. dla:
* strumieni zgłoszeń o tych samych parametrach,
* tych samych czasach trwania symulacji.

Należy zdecydować się na sposób, w jaki zostaną przeprowadzone pomiary.

Być może dałoby się wykorzystać ewentualne programy/skrypty grup od implementacji algorytmu wiadrowego i badającej alg. wiadrowy.

**Zakres iteracji:** 0 - 3

---

#### 02: Przeprowadzenie pomiarów dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie Poissona

Dla różnych kombinacji parametrów algorytmu alternatywnego (zostanie dospecyfikowane później, jakie to będą parametry) zmierzyć prawdopodobieństwo odrzucenia zgłoszenia dla powiększającej się wartości &lambda;.

Propozycja sposobu: Ustalamy jakieś wartości parametrów algorytmu. Dla zwiększającej się &lambda; uruchamiamy symulację na określony czas. Po jego upływie znamy liczbę zaakceptowanych i odrzuconych zgłoszeń. Próbę wypada powtórzyć kilka razy i wyznaczyć średnią stosunku odrzuconych zgłoszeń do wszystkich zgłoszeń.

Należy opisać sposób przeprowadzenia eksperymentów.

**Zakres iteracji:** 2 - 4

---

#### 03: Porównanie wyników pomiarów dla symulacji algorytmu wiadrowego z wynikami dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie Poissona

(Do dospecyfikowania)

Wstępna propozycja:
Wśród wyników dla algorytmu wiadrowego będzie można znaleźć taki, który można uznać za najlepszy (np. najmniejsza suma ppb odrzucenia zgłoszenia dla wszystkich rozważanych wartości &lambda;). To samo dla algorytmu alternatywnego. Można porównać te konkretne wyniki ze sobą.

**Zakres iteracji:** 2 - 4

---

#### 04: Wizualizacja porównania wyników pomiarów dla symulacji algorytmu wiadrowego z wynikami dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie Poissona

(Do dospecyfikowania)

Propozycja:
Wynik porównania powinien mieć postać dwóch wykresów funkcji przyporządkowującej prawdopodobieństwo odrzucenia zgłoszenia wartościom &lambda; dla wyników biorących udział w porównaniu (uznanych jako najlepsze).

**Zakres iteracji:** 2 - 4

---

#### 05: Przeprowadzenie pomiarów dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie On-Off

Dla różnych kombinacji parametrów algorytmu alternatywnego (zostanie dospecyfikowane później, jakie to będą parametry) oraz &lambda; (tych samych, które były użyte w badaniach algorytmu wiadrowego) zmierzyć prawdopodobieństwo odrzucenia zgłoszenia dla powiększającej się wartości R<sub>ON</sub>.

Należy opisać sposób przeprowadzenia eksperymentów.

**Zakres iteracji:** 3 - 4

---

#### 06: Porównanie wyników pomiarów dla symulacji algorytmu wiadrowego z wynikami dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie On-Off

(Do dospecyfikowania)

Wstępna propozycja:
Wśród wyników dla algorytmu wiadrowego dla ustalonego parametru &lambda; będzie można znaleźć taki, który można uznać za najlepszy (np. najmniejsza suma ppb odrzucenia zgłoszenia dla wszystkich rozważanych wartości R<sub>ON</sub>). To samo dla algorytmu alternatywnego. Można porównać te konkretne wyniki ze sobą. To samo zrobić dla pozostałych rozważanych wartosci &lambda;.

**Zakres iteracji:** 3 - 4

---

#### 07: Wizualizacja porównania wyników pomiarów dla symulacji algorytmu wiadrowego z wynikami dla symulacji algorytmu alternatywnego dla strumienia zgłoszeń o rozkładzie On-Off

(Do dospecyfikowania)

Wstępna propozycja:
Wynik porównania algorytmów dla konkretnej wartości &lambda; powinien mieć postać dwóch wykresów funkcji przyporządkowującej prawdopodobieństwo odrzucenia zgłoszenia wartościom R<sub>ON</sub> dla wyników biorących udział w porównaniu (uznanych jako najlepsze). Należy wykonać takie wykresy dla wszystkich (bądź kliku najbardziej reprezentatywnych) rozważanych wartosci &lambda;.

**Zakres iteracji:** 3 - 4

---

#### 08: Ustalenie formatu danych przekazanych grupie od raportu

Grupie od raportu należy dostarczyć obrazki z wykresami, opis przeprowadzonego badania (wybrane kombinacje parametrów itp.) i wnioski.

**Zakres iteracji:** 2 - 4

---

# Uwagi, dyskusje

