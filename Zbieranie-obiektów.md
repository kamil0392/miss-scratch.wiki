# Zbieranie obiektów

Link do projektu na scratch: [link](https://scratch.mit.edu/projects/65432314/)

![](http://i.imgur.com/MIIwCwY.png)

## Zarys frameworku

### Inicjalizacja

Główny kod inicjalizacyjny znajduje się w duszku "start"

![](http://i.imgur.com/WBL6D2t.png)

Inizjalizację pozycji obiektów dokonuje się w metodzie "initialize". Na powyższym zdjęciu widać przykładowy sposób inicjalizacji 2 robotów, 7 obiektów i 2 koszy na śmieci.

W odpowiedzi na wiadomość "initialize_robot", robot oraz wszystkie sensory i efektory z nim związane wykonują niemal identyczną sekwencję inizjalizacyjną, dzięki której w dalszej części programu robot może z łatwością komunikować się ze swoimi komponentami.

initialize_robot przyjmuje:
- id
- x
- y
- kąt

Inicjalizacja samego robota

![](http://i.imgur.com/yKuMajb.png)

Inicjalizacja chwytaka robota

![](http://i.imgur.com/LEWewSN.png)

Inicjalizacja polega na zaznaczeniu, że obiekt został zainicjalizowany (w przypadku robotów i ich komponentów odbywa się to przed nadanie im wspólnego id, w przypadku żółtych obiektów wystarcza prosta flaga) i sklonowaniu siebie. W ostatnim kroku inicjalizacji w duszku "start" wołamy "finalize_init", która powoduje usunięcie wszystkich niezainicjalizowanych duszków.

## Sensory

### Sensor odległości

![](http://i.imgur.com/SgyqTou.png)

Sensor ten powiększa się pokrywając coraz większy teren. Mierzy odległość od pewnego ustalonego koloru z dokładnością do 30px oraz kąt o który należy obrócić robota aby obiekt znajdował się bezpośrednio przed nim z dokłądnością do 30<sup>o</sup>. Aby go aktywować należy wysłać sygnał "findColorX" gdzie ColorX to Yellow, Black lub Pink (użytkownik może z łatwością na przykładzie dostępnej implementacji dodać własne kolory). W duszku robota są dostępne metody o nazwie "findColorX", które wysyłają odpowiednie sygnały do sensora. W ogólnym przypadku lepiej jest korzystać z tych dedykowanych metod niż implementować własne ponieważ są przetestowane oraz kod do komunikacji potrafi bardzo zaśmiecić resztę kodu jeśli się go nie odizoluje.

findColorX zwraca:
- kąt obrotu do koloru X
- odległość od koloru X

w przypadku sukcesu

lub

- 9999 w przypadku porażki

## Efektory

### Silnik + koła

![](http://i.imgur.com/CQxmoYd.png)

Silnik służy do łatwego manewrowania robotem za pomocą prostych rozkazów. Do silnika wysyłamy prędkość lewego i prawego koła, a silnik na podstawie tego oraz danych o obecnym położeniu robota i kącie (które posiada z innego źródła, które zostanie opisane niżej) zwraca nową pozycję robota. Należy korzystać z dedykowanej metody "move" dostępnej w duszku robota.

move przyjmuje

- prędkość lewego koła
- prędkość prawego koła

Istnieje także metoda "robotMoved", którą należy wywołać jeśli poruszymy robotem w jakikolwiek inny sposób. Służy ona synchronizacji położeń i orientacji wszystkich komponentów związanych z robotem.

### Chwytak

![](http://i.imgur.com/aG2zD4N.png)

API chwytaka zawiera 3 metody: 
- grabberStatus 
- grabberPickUp 
- grabberDrop

GrabberStatus sprawdza czy chwytak obecnie jest wyciągnięty i czy trzyma jakiś obiekt. Jeśli tak to zmienna holding_object jest ustawiana na 1 a w przeciwnym wypadku na 0. 

GrabberPickUp podnosi obiekt. Należy zapewnić aby obiekt znajdował się w odległości ~30 (+/- 3) od robota i bezpośrednio przed nim. W przeciwnym wypadku obiekt nie zostanie podniesiony.

GrabberDrop upuszcza obiekt.

Samo działanie chwytaka jest bardzo ciekawe ponieważ wymagało ono komunikacji między dwoma w żadnen sposób nie powiązanymi, ale ściśle określonymi obiektami (chwytakiem konkretnego robota a konkretnym obiektem w świecie gdzie obiektów i chwytaków może być bardzo dużo). Aby to umożliwić chwytalne obiekty muszę implementować pewien interfejs a konkretnie muszą odpowiadać na wiadomości "yellowDistance" oraz "activateYellow". YellowDistance służy do określenia, który żółty obiekt znajduje się najbliżej chwytaka (to z tym chcemy się komunikować). Wymieniony zostaje unikalny token (odległość między chwytakiem a obiektem), który później jest wykorzystywany do nawiązania stałego połączenia. Rozwiązanie to wymuszone jest brakiem możliwości iterowania po duszkach. Jedyne co można zrobić aby to zastąpić, to wysłać do wszystkich duszków po tórych chcielibyśmy iterować wiadomość a odpowiedzi zgromadzić w jakiejś tabicy. Można z niej następnie wyfiltrować te, które nas interesują. 

## Inne duszki

### Żółty obiekt

Żółte obiekty są "przenaszalne". To znaczy, że implementują odpowiedzi na sygnały "yellowDistance" oraz "activateYellow". Generalnie są bardzo podobne do robotów, tylko nie zawierają implementacji "run", co sprawia, że są statycznymi obiektami, dopóki nie wejdą w interakcję z robotem. Żółte obiekty w zależności od obecnego stanu (na ziemi, poniesiony, w koszu) mają lekko inne kolory, co sprawia, że roboty nie mylą obiektów w koszu z obiektami na ziemi i nie odbierają obiektów innym robotom.

### Różowy kosz

Jest to prosty obiekt, który zawiera prostą logikę inicjalizacyjną (niemal identyczną do tej przedstawionej wyżej) i nic więcej. Możemy dzięki temu tworzyć dowolną ilość koszy w dowolnych miejscach na planszy. W środku ma on ciemniejszy odcień różu, którego szukają roboty z podniesionym obiektem. Po odnalezieniu roboty upuszczają obiekty wewenątrz kosza.

## Uwagi do implementacji algorytmu

Należy pamiętać, że framework opiera się na zasadzie "cooperative multitasking" co oznacza, że każdy proces (robot) jest odpowiedzialny za zakończenie swojej pracy w pewnym skończonym czasie. Jeśli tego nie dokona to cały system się zwiesi. Robot winien w każdym kroku podjąć decyzję o akcji do wykonania, wykonać ją a nasępnie zakończyć działania aby umożliwić innym robotom update. Dlatego w samej logice robota nie może znaleźć się pętla nieskończona. Znajduje się ona natomiast w duszku "start", który iteruje po dostępnych robotach i wysyła sygnał "run" do robota, na którego nastała kolej.