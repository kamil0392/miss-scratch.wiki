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

### Architektura projektu

#### Komunikacja pomiędzy modułami

Podstawowy system wiadomości w Scratch pozwala na przekazanie jedynie identyfikatora do odbiorcy. Dla naszego projektu jest to oczywiście nie wystarczające. Aby przekazać większą ilość informacji do odbiorcy należy skorzystać ze zmiennych globalny, w naszym przypadku globalnej listy. Aby komunikacja przebiegła pomyślnie należy ustalić interfejsy dla każdego modułu. Minusem jest to że za prawidłowe przekazanie argumentów (ich liczba oraz kolejność) odpowiada jedynie użytkownik ponieważ nie można wykonać walidacji,

Przykładowe wywołanie:

![Przykładowe wywołanie](http://i.imgur.com/5BMNdJJ.png)

#### Inicjalizacja sceny

Aby stworzyć robota wyposażonego w konkretne sensory użytkownik musi doprowadzić listę do następującej postaci:

1. Na pozycji pierwszej unikalny identyfikator robota
2. Na pozycji drugiej współrzędna x robota
3. Na pozycji trzeciej współrzędna y robota
4. Na pozycji czwartej wartość kąta obrotu
5. Na pozycjach od piątej wzwyż identyfikatory modułów dodatkowych

oraz nadać sygnał initialize_robot.

Przykładowe wywołanie:

![Przykładowe wywołanie](http://i.imgur.com/bPcyxCU.png)

Zamieszczone wywołanie stworzy nowego robota w położeniu [-14, 76], obróconego o kąt 60 stopni względem pozycji wyjściowej wyposażonego w dodatkowe moduły o identyfikatorach 1 (napęd różnicowy) oraz 2 (sensor koloru przed robotem).

#### Odczyt sensora

Aby odczytać sensor użytkownik musi doprowadzić listę do następującej postaci:

1. Na pozycji pierwszej identyfikator robota

oraz nadać sygnał check_sensor.

Przykładowe wywołanie:

![Przykładowe wywołanie](http://i.imgur.com/5BMNdJJ.png)

W odpowiedzi sensor ustawi listę w następujący sposób:

1. Na pozycji pierwszej wartość 1 jeśli prawa część sensora znajduje się nad czarnym tłem, 0 w przeciwnym przypadku
2. Na pozycji drugiej wartość 1 jeśli środkowa część sensora znajduje się nad czarnym tłem, 0 w przeciwnym przypadku
3. Na pozycji trzeciej wartość 1 jeśli lewa część sensora znajduje się nad czarnym tłem, 0 w przeciwnym przypadku

#### Użycie napędu różnicowego

Aby użyć napędu różnicowego użytkownik musi doprowadzić listę do następującej postaci:

1. Na pozycji pierwszej identyfikator robota
2. Na pozycji drugiej prędkość prawego koła robota
3. Na pozycji trzeciej prędkość lewego koła

oraz nadać sygnał engine_tick.

Przykładowe wywołanie:

![Przykładowe wywołanie](http://i.imgur.com/38WaY1F.png)

W odpowiedzi napęd przesunie się w nowe położenie i wyśle do wszystkich elementów robota sygnał uaktualniający ich położenie.

### Stworzone sensory

#### Trójpunktowy sensor czarnego koloru przed robotem

Prosty sensor, który nie wymaga podawania dodatkowych parametrów użycia. Zwraca trzy wartości, z których każda opisuje wartość logiczną kolizji jednej z trzech części sensora z kolorem czarnym (0 - brak kolizji, 1 - kolizja zachodzi). Przykładowe zastosowanie: line follower. 

![Przykładowe wywołanie](http://i.imgur.com/dlzEMqO.png)

#### 12-kierunkowy sensor koloru

Kolejny sensor koloru, uruchamiany bez parametrów. Poszukuje on kolizji z kolorem czarnym wokół robota. Sensor jest podzielony na 12 segmentów dzięki czemu zwraca kąt pomiędzy kierunkiem robota a kierunkiem do obiektu z dokładnością do 15 stopni. Dodatkowo zwracana jest odległość do obiektu. Przykładowe zastosowanie: śledzenie poruszającego się obiektu.

![Przykładowe wywołanie](http://i.imgur.com/dx67r3q.png)

#### Sensor kolizji dookoła robota

Sensor ten zajmuje się wykrywaniem bliskości innych sensorów tego samego typu. Aby umożliwić komunikację między sensorami różnych robotów muszą one implementować pewien interfejs a konkretnie muszą odpowiadać na wiadomości "pinkDistance" oraz "getPinkParams"

![](http://i.imgur.com/lcfZ84n.png)

#### Sensor ścian

Stworzony sensor wykrywa ściany przed i po prawej stronie stronie robota zwracając dwie wartości opisujące stan kolizji z ewentualnymi ścianami. Świetnie nadaje się do implementacji poruszania się po mapie z przeszkodami regularnych kształtów. Przykładowe zastosowanie: labirynt. 

![Przykładowe wywołanie](http://i.imgur.com/m4Lv1b8.png)

### Stworzone efektory

#### Napęd różnicowy.

Efektor napędu różnicowego pozwala robotowi na poruszanie się. Jako argumenty wywołania przyjmuje dwie wartości liczbowe reprezentujące prędkości prawego i lewego koła. Dla wygody użytkownika zostały stworzone nakładki na wywołanie efektora które umożliwiają również wywołanie go przez podanie prędkości liniowej i kątowej. 

![Przykładowe wywołanie](http://i.imgur.com/FnwHeIm.png)

### Stworzone dema

#### Odbijanie się od ścian

W stworzonym przykładzie po ekranie po rusza się wiele robotów z których każdy wyposażony jest w sensor kolizji ze ścianą. Po detekcji kolizji robot zmienia kierunek odbijając się od ściany.

![](http://i.imgur.com/YyVuHBf.png)

#### Line follower

W tym przykładzie pojedynczy robot znajduje sie na białej mapie na której namalowano czarną trasę. Po uruchomieniu robot zaczyna się poruszać starając się nie wypaść z trasy. Robot jest wyposażony w prosty trójelementowy sensor koloru.

![Przykładowe wywołanie](http://i.imgur.com/aVfNtPQ.png)

#### Labirynt

W opisywanym demie robot wyposażony w napęd różnicowy i sensor ścian znajduje się wewnątrz labiryntu a jego zadaniem jest dotarcie do żółtej kuli. Robot realizuje prosty algorytm: jeśli to możliwe skręca w prawo, w przeciwnym razie jedzie prosto a jeśli napotka na ścianę przed sobą wtedy skręca w lewo.

![Przykładowe wywołanie](http://i.imgur.com/FfK1cSU.png)
 
#### Zbieranie przedmiotów

W tym przykładowym programie robot używa 12-kierunkowego sensora w poszukiwaniu przedmiotów na mapie. Po znalezieniu przedmiotu łapie go i odwozi na zaznaczony obszar po środku mapy gdzie upuszcza przedmiot.

![](http://i.imgur.com/MIIwCwY.png)

### Do zrobienia

1. <del>Efektor chwytak - po uruchomieniu sprawdza czy w jego zasięgu znajduje się obiekt i jeśli tak łapie go i porusza wraz z robotem.</del>
2. <del>Poprawienie przykładu ze zbieraniem przedmiotów z użyciem chwytaka</del>
3. <del>Ulepszenie przykładu z wykrywaniem/unikaniem kolizji</del>
4. <del>Wymiana danych pomiędzy robotami.</del>
5. <del>Demo - nadzorowany przejazd przez wąski korytarz.</del>

### Prototypy

https://scratch.mit.edu/projects/54919658/

https://scratch.mit.edu/projects/54918780/