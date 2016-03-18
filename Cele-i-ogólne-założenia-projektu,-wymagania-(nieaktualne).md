# Cele i ogólne założenia projektu

## Cele projektu

Głównym celem projektu jest zapoznanie się z problemami analizy i kształtowania ruchu sieciowego (z wyszczególnieniem problemu kontroli dostępu), zaimplementowanie symulacji działania konkretnej wersji algorytmu wiadra z żetonami oraz jakiegoś alternatywnego algorytmu, a następnie przeprowadzenie eksperymentów:
* porównujących skuteczność konkretnej wersji algorytmu wiadra z żetonami ze względu na parametry (pojemność wiadra, szybkosć napływania żetonów, rozkład strumienia zgłoszeń),
* porównujących skuteczność konkretnej wersji algorytmu wiadra z żetonami ze skutecznością alternatywnego algorytmu.

Aby uniknąć nieporozumień: "konkretna wersja algorytmu wiadra z żetonami" odnosi się do [[wersji algorytmu rozważanej w ramach projektu|Model symulacji dla algorytmu wiadrowego]]. Na roboczo można przyjąć nazwę "algorytm wiadrowy".


## Założenia projektu

Projekt można podzielić na następujące części:
* przygotowanie wstępu teoretycznego
* implementacja symulacji działania algorytmu wiadrowego
* przeprowadzenie badań ilościowych porównujących skuteczność algorytmu wiadrowego ze względu na parametry (pojemność wiadra, szybkosć napływania żetonów, rozkład strumienia zgłoszeń)
* wizualizacja wyników (w postaci wykresów)
* implementacja symulacji działania alternatywnego algorytmu
* przeprowadzenie badań ilościowych porównujących skuteczność algorytmu wiadrowego ze skutecznością alternatywnego algorytmu
* wizualizacja wyników (w postaci wykresów)
* sformułowanie wniosków

Szczegółowe wymagania znajdą się na stronach poświęconych konkretnym częściom projektu.

---
---
---

# Wymagania

## Wymagania: Wstęp teoretyczny

---

#### 01: Znalezienie i zapoznanie się ze źródłami potrzebnymi do wykonania wstępu teoretycznego

Należy zapoznać się z obecnym stanem wiedzy na temat analizy i kształtowania ruchu sieciowego (z wyszczególnieniem problemu kontroli dostępu), tzn. znalezienie i zapoznanie się ze źródłami (książki, publikacje naukowe).

**Zakres iteracji:** 0 - 4

---

#### 02: Sporządzenie bibliografii

Należy sporządzić bibliografię wykorzystanych źródeł. Będzie ona dodana do raportu.

**Zakres iteracji:** 1 - 4

---

#### 03: Zawarcie we wstępie teoretycznym ogólnych informacji temat analizy i kształtowania ruchu sieciowego

We wstępie powinnno znaleźć się wyjaśnienie, czym są analiza i kształtowanie ruchu sieciowego, kontrola dostępu, wygładzanie ruchu sieciowego i po co się je stosuje.

**Zakres iteracji:** 1 - 4

---

#### 04: Zawarcie we wstępie teoretycznym opisu algorytmów wiadra z żetonami i cieknącego wiadra

[Pewna wersja algorytmu cieknącego wiadra](https://en.wikipedia.org/wiki/Leaky_bucket#The_Leaky_Bucket_Algorithm_as_a_Meter) i [algorytm wiadra z żetonami](https://en.wikipedia.org/wiki/Token_bucket) są do siebie podobne. Należy:
* opisać oba algorytmy,
* uzasadnić, na czym polega podobieństwo,
* opisać obecny stan wiedzy na temat skuteczności tych algorytmów (wykorzystując prace próbujące na przykład dowieść, że są najlepsze i nie ma sensu wymyślać innych),
* wyjaśnić, jak się mają dane algorytmy do [[algorytmu implementowanego w ramach projektu|Model symulacji dla algorytmu wiadrowego]].

**Zakres iteracji:** 1 - 4

---

#### 05: Zawarcie we wstępie teoretycznym opisu alternatywnego algorytmu rozwiązującego problem kontroli dostępu

Należy opisać inny algorytmy rozwiązujący problem kontroli dostępu, np. algorytm sztucznej inteligencji. Należy uwzględnić następujące uwagi:
* algorytm powinien znacząco odbiegać sposobem działania od algorytmów cieknącego wiadra / wiadra z żetonami. Zależy nam na rozpatrzeniu odmiennego sposobu rozwiązania problemu,
* jeżeli można odszukać prace traktujące o właściwościach tego algorytmu (np. porównujące go z cieknącym wiadrem / wiadrem z żetonami), należy opisać te właściwości,

Alternatywnie, algorytm można wymyślić od zera - przy czym **decydujące zdanie w tej sprawie ma grupa od algorytmu alternatywnego**. Wtedy we wstępie teoretycznym powinien znaleźć się opis wymyślonego algorytmu i być może jakieś intuicje dotyczące jego skuteczności.

**Zakres iteracji:** 0 - 4 (w iteracji 0. proszę skupić się na podaniu kandydatów na alternatywny algorytm)

---

#### 06: Zapewnienie dostępności do obecnej wersji wstępu teoretycznego reszcie zespołu

Należy zapewnić reszcie zespołu dostęp do aktualnej wersji wstępu teoretycznego (może być przydatne podczas prac).

**Zakres iteracji:** 0 - 1

---

#### 07: Ustalenie sposobu przekazania danych grupie redagującej raport

Należy ustalić format, w jakim dane wstępu teoretycznego zostaną przekazane grupie redagującej raport. Dane do raportu to:
* tekst wstępu teoretycznego
* grafiki
* bibliografia
* inne artefakty powstałe w wyniku tworzenia wstępu teoretycznego, które można wykorzystać w raporcie 

Jest to uzależnione od wybranych narzędzi w tej grupie jak i grupie redagujacej raport.

**Zakres iteracji:** 0 - 1

---
---
---

## Wymagania: Implementacja algorytmu wiadrowego

---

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
---
---

## Wymagania: Badanie algorytmu wiadrowego

---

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
---
---

## Wymagania: Raport

---

#### 01: Zapewnienie dostępności do obecnej wersji raportu reszcie zespołu

Należy zapewnić reszcie zespołu dostęp do aktualnej wersji raportu (ułatwi to jego dopracowanie i uniknięcie błędów w raporcie).

**Zakres iteracji:** 1 - 2

---

#### 02: Raport powinien zawierać wstęp teoretyczny

Należy uzgodnić z grupą od teorii format otrzymywanych danych.

**Zakres iteracji:** 1 - 5

---

#### 03: Raport powinien zawierać opis rozważanego modelu

Należy uzgodnić z grupą od wymagań format otrzymywanych danych.

**Zakres iteracji:** 1 - 5

---

#### 04: Raport powinien zawierać skrócony opis implementacji algorytmu wiadrowego

Należy uzgodnić z grupą od implementacji algorytmu wiadrowego format otrzymywanych danych.

**Zakres iteracji:** 1 - 5

---

#### 05: Raport powinien zawierać wyniki wszystkich badań przeprowadzonych dla algorytmu wiadrowego

Należy uzgodnić z grupą od pomiarów i wizualizacji format otrzymywanych danych.

**Zakres iteracji:** 2 - 5

---

#### 06: Raport powinien zawierać wyniki badań przeprowadzonych dla algorytmu wiadrowego dla strumienia z rozkładem Poissona

Należy uzgodnić z grupą od pomiarów i wizualizacji format otrzymywanych danych.

**Zakres iteracji:** 2

---

#### 07: Raport powinien zawierać skrócony opis implementacji algorytmu alternatywnego

Należy uzgodnić z grupą od algorytmu alternatywnego format otrzymywanych danych.

**Zakres iteracji:** 2 - 5

---

#### 08: Raport powinien zawierać wyniki badań porównujących algorytmy

Należy uzgodnić z grupą od algorytmu alternatywnego format otrzymywanych danych.

**Zakres iteracji:** 2 - 5

---

#### 09: Raport powinien zawierać podsumowanie i wnioski z przeprowadzonych badań

Na podstawie wstępu teoretycznego i wyników obydwu badań sformułować wnioski.

**Zakres iteracji:** 4 - 5

---

#### 10: Raport powinien zawierać bibliografię

Należy uzgodnić z grupą od teorii format otrzymywanych danych.

**Zakres iteracji:** 1 - 5
