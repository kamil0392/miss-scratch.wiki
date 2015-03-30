# Modelowanie i symulacja systemów

## Symulator robotów w oparciu o Scratch
### Opis problemu
Głównym celem projektu jest stworzenie programistycznego interfejsu pozwalającego na tworzenie symulacji robotów w języku Scratch. Scratch udostępnia nam zestaw bloków odpowiedzialnych za wykonywanie różnych działań takich jak obliczenia matematyczne, instrukcje warunkowe czy poruszanie obiektami po scenie. Łącząc te bloki użytkownik jest w stanie tworzyć często bardzo zaawansowane programy takie jak interaktywne animacje czy gry. Naszym zadaniem jest, używając prostych bloków dostępnych w Scratch'u, stworzyć API umożliwiające tworzenie robotów i przeprowadzanie symulacji.

### Wymagania

1. Różne rodzaje napędu (różnicowy, koła skrętne)
2. Zbiór sensorów (koloru, odległości, innych robotów)
3. Budowanie robota z modułów
4. Wiele robotów na scenie
5. Efektory (np. chwytak)
6. Scena dowolnej wielkości

### Ograniczenia języka Scratch

Pierwszym krokiem w pracach nad projektem była analiza narzędzia jakim jest Scratch pod kątem jego możliwości i ograniczeń. Głównym celem była odpowiedź na pytanie czy język Scratch posiada wystarczające możliwości do stworzenia interfejsu spełniającego założone wymagania.

 Po przeprowadzeniu analizy zostały uwidocznione dwa główne braki języka. Pierwszym z nich jest brak możliwości zwracania wartości ze zdefiniowanych bloków. Jest to uciążliwie jednak nie uniemożliwia wykonania projektu ponieważ ewentualny rezultat można zwracać pośrednio przez wpisanie go do zmiennej globalnej. Kolejnym ograniczeniem jest przesyłanie komunikatów pomiędzy agentami. Zostało ono ograniczone do przesyłania jedynie predefiniowanych komunikatów bez możliwości przekazywania np. wartości liczbowej. Z tym problemem również można sobie poradzić wykorzystując zmienne globalne.

### Wizja projektu

1. Rdzeniem każdej aplikacji będzie nieskończona pętla sterująca każdym ze zdefiniowanych robotów. 
2. Każdy robot będzie posiadał całkowitoliczbowy identyfikator.
3. Główna pętla wykorzystując globalną zmienną ustawi id robota który ma wykonać kolejny ruch, a następnie wyśle odpowiedni komunikat. Komunikat zostanie odebrany przez wszystkie roboty leczy jedynie robot o odpowiednim identyfikatorze będzie mógł wykonać kolejny krok. Dzięki temu uzyskujemy pewność że w danej chwili swój program wykonuje co najwyżej jeden robot co likwiduje problem z kolizjami podczas używania zmiennych globalnych.
3. Analogicznie będzie wyglądało działanie sensorów. Każdy robot będzie sekwencyjnie odwoływał się do swoich sensorów w taki sposób że jednocześnie co najwyżej jeden sensor będzie korzystał z globalnych zmiennych.

### Prototypy

https://scratch.mit.edu/projects/54919658/
