# Workflow

### 1. Podział prac na etapy czasowe

1. Prace nad projektem podzielone są na **wersje**, które z kolei podzielone są na **iteracje**. Do iteracji przypisane są **zadania** (w [GitHub Issues](https://github.com/w-ku/TiirtProjekt/issues)).
2. **Wersje** odnoszą się do większych etapów, na zakończenie których powinniśmy mieć zdatną do prezentacji wersję projektu, znacząco rozwiniętą w stosunku do poprzedniej wersji. Terminy dla wersji nie powinny być przekroczone (inaczej trudno będzie skończyć przed majem).
3. **Iteracje** odnoszą się do mniejszych etapów, domyślnie "od zajęć do zajęć". Na zakończenie iteracji nie jest wymagane, by projekt w obecnej formie był zdatny do prezentacji. Niewykonane zadania z danej iteracji przechodzą do kolejnej iteracji. Należy się postarać, by wszystkie zadania przypisane do ostatniej iteracji dla danej wersji były wykonane, bo inaczej majówka będzie zagrożona.
4. **Zadania** (GitHub Issues) określają konkretne zadania do wykonania w ramach projektu. Więcej o zadaniach niżej.
5. Konkretne daty i zakresy: [[Terminarz]]

### 2. Podział na grupy

1. Zespół jest podzielony na grupy zajmujące się różnymi partiami projektu.
2. Jeżeli zaistnieje potrzeba, składy mogą ulegać zmianie.
3. Jako że różne grupy korzystają z pracy innych grup (np. grupa od wizualizacji wyników musi mieć dostęp do implementacji symulacji), musi następować komunikacja między grupami w celu ustalenia szczegółów.
4. Na razie za formę komunikacji można przyjąć fb, jeżeli okaże się to niewystarczające, wymyślimy coś innego.

### 3. Wymagania

1. Wymagania będą umiejscowione na tej wiki, na osobnych stronach powiązanych z poszczególnymi częściami projektu.
2. Każda osoba powinna zapoznać się z wymaganiami związanymi z jej częścią projektu (niektóre grupy będą mieć więcej niż jedną stronę na wiki).
3. Proszę nie modyfikować na własną rękę wymagań. Uwagi i propozycje proszę napisać w sekcji *"Uwagi, dyskusje"*, która znajduje się na dole każdej strony z wymaganiami.
4. Przed rozpoczęciem kolejnej iteracji grupa od wymagań definiuje wymagania dotyczące zakresu prac przeznaczonych na kolejną iterację oraz uaktualnia już istniejące wymagania, jeżeli zajdzie taka potrzeba.
5. Obecne na wiki wymagania dotyczące aktualnie trwającej iteracji mogą ulec modyfikacji, jednak poważne zmiany będą uzgadniane z konkretną grupą bądź całym zespołem (dla przykładu, poważną zmianą jest zmiana funkcjonalności, niepoważną - poprawa literówki lub dodanie nowych informacji mających na celu dospecyfikowanie wymagania).


### 4. Zadania

1. Zadania będą umieszczane w [module Issues](https://github.com/w-ku/TiirtProjekt/issues).
2. Każde zadanie będzie miało przydzielone iterację, etykiety i osobę odpowiedzialną:
  * iteracja określa ograniczenia czasowe nałożone na zadanie (termin ukończenia),
  * etykieta określa fragment projektu, którego tyczy się dane zadanie. Niekoniecznie musi to jednoznacznie określać grupę, choć zazwyczaj tak będzie,
  * osoba odpowiedzialna - osoba odpowiadająca za dane zadanie. Jeżeli inna osoba zgodzi się przejąć zadanie, można je na nią przepisać.
3. Każda osoba może dodać nowe zadanie, przy czym:
  * jeżeli jest to zadanie dla innej grupy, proszę nie podpinać go pod żadną iterację / osobę,
  * jeżeli jest to jakaś zupełnie nowa funkcjonalność dotycząca własnej części projektu, proszę nie podpinać go pod żadną iterację,
  * jeżeli nowo utworzone zadanie można potraktować jako podzadanie (subtask) już istniejącego, dużego zadania, proszę umieścić odnośnik do zadania głównego w nowym zadaniu. Taka sytuacja może się zdarzyć, np. jeżeli osoby wewnątrz grupy uznają, że jakieś zadanie można podzielić na mniejsze i przypisane różnym osobom.
4. Osoba przypisana do zadania w razie jego zakończenia powinna zamknąć dane zadanie wraz z krótkim komentarzem informującym o rozwiązaniu, np.
  * jeżeli celem zadania było wyprodukowanie dokumentu, proszę umieścić link do tego dokumentu,
  * jeżeli celem zadania było zaimplementowanie modułu, proszę umieścić link do commita (lub link do issue w commicie).
5. Zadanie po zamknięciu powinno być zweryfikowane przez grupę od wymagań. W razie niezgodności powinno być otworzone ponownie z komentarzem wyjaśniającym powód. W razie braku niezgodności osoba weryfikujaca powinna umieścić komentarz potwierdzający weryfikację, bez ponownego otwierania.
6. Przed rozpoczęciem kolejnej iteracji grupa od wymagań dodaje nowe zadania na podstawie wymagań.
7. W przypadku niezakończonych zadań, grupa od wymagań decyduje, co począć z takim zadaniem (przenieść do kolejnej iteracji, przenieść część, zrezygnować itd.).