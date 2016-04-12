Głównymi celami projektu są:

1. Studia literaturowe polegające na zapoznaniu się z problemami analizy i kształtowania ruchu sieciowego (z wyszczególnieniem problemu kontroli dostępu) oraz obecnym stanem wiedzy na ten temat.

2. Zaimplementowanie konkretnej wersji algorytmu wiadra z żetonami.

3. Zaimplementowanie symulacji mającej na celu umożliwienie przetestowania tejże wersji algorytmu wiadra z żetonami dla następujących problemów kontroli dostępu:
  * bez kolejki zgłoszeń oczekujących (L<sub>Q</sub> = 0),
  * z nieskończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = &#x221e;),
  * ze skończoną kolejką zgłoszeń oczekujących (L<sub>Q</sub> = K).

  Dla każdego problemu należy rozważyć dwa przypadki (podproblemy):
  * równomierne przybywanie zgłoszeń: strumień zgłoszeń o rozkładzie Poissona z ustalonym parametrem &lambda;,
  * "wybuchy" zgłoszeń: strumień zgłoszeń o rozkładzie On-Off z ustalonymi parametrami &lambda;<sub>ON</sub> (parametr określający średnią długość okresów czasu w stanie ON), &lambda;<sub>OFF</sub> (parametr określający średnią długość okresów czasu w stanie OFF) i &lambda; (intensywność przybywania zgłoszeń w stanie ON).

  Zakładamy, że:
  - wszystkie zgłoszenia należą do tej samej klasy i "kosztują" jeden żeton,
  - kolejka zgłoszeń oczekujących jest kolejką typu FCFS (first-come, first-served).

4. Przeprowadzenie eksperymentów badających skuteczność algorytmu wiadra z żetonami ze względu na parametry algorytmu:
  * maksymalna liczba żetonów w wiadrze L<sub>Z</sub>,
  * szybkosć napływania żetonów V<sub>Z</sub>,

  dla podanych w poprzednim punkcie problemów (z uwzględnieniem obu przypadków strumienia zgłoszeń), przy czym:
  * dla problemu L<sub>Q</sub> = 0 należy zbadać prawdopodobieństwo odrzucenia zgłoszenia
  * dla problemu L<sub>Q</sub> = &#x221e; należy zbadać średnie opóźnienie dostępu zgłoszenia (średni czas oczekiwania w kolejce)
  * dla problemu L<sub>Q</sub> = K należy zbadać zarówno średnie opóźnienie dostępu zgłoszenia (średni czas oczekiwania w kolejce), jak i prawdopodobieństwo odrzucenia zgłoszenia. Należy rozważyć kilka wartości K (trzy lub cztery).

5. Zwizualizowanie wyników eksperymentów w postaci wykresów.

6. Sformułowanie wniosków na podstawie wyników eksperymentów i - jeżeli to możliwe - skonfrontowanie ich z obecnym stanem wiedzy poznanym w ramach studiów literaturowych.

7. Przygotowanie raportu zawierającego wyniki prac.

Szczegółowe wymagania znajdą się na stronach poświęconych konkretnym częściom projektu.

---

# Uwagi, dyskusje
