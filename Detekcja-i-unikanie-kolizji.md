# Detekcja i unikanie kolizji

Link do projektu na scratch: [link](https://scratch.mit.edu/projects/65738194/)

![](http://i.imgur.com/YyVuHBf.png)

## Zarys frameworku

### Inicjalizacja

Główny kod inicjalizacyjny znajduje się w duszku "start"

![](http://i.imgur.com/DCSRaxV.png)

Inizjalizację pozycji obiektów dokonuje się w metodzie "initialize". Na powyższym zdjęciu widać przykładowy sposób inicjalizacji 2 robotów, 7 obiektów i 2 koszy na śmieci.

W odpowiedzi na wiadomość "initialize_robot", robot oraz wszystkie sensory i efektory z nim związane wykonują niemal identyczną sekwencję inizjalizacyjną, dzięki której w dalszej części programu robot może z łatwością komunikować się ze swoimi komponentami.

initialize_robot przyjmuje:
- id
- x
- y
- kąt

Inicjalizacja samego robota

![](http://i.imgur.com/yKuMajb.png)

Inicjalizacja sensora bliskości

![](http://i.imgur.com/HBvt1ih.png)

Inicjalizacja polega na zaznaczeniu, że obiekt został zainicjalizowany (w przypadku robotów i ich komponentów odbywa się to przed nadanie im wspólnego id, w przypadku żółtych obiektów wystarcza prosta flaga) i sklonowaniu siebie. W ostatnim kroku inicjalizacji w duszku "start" wołamy "finalize_init", która powoduje usunięcie wszystkich niezainicjalizowanych duszków.

## Sensory

### Sensor bliskości

![](http://i.imgur.com/lcfZ84n.png)

Sensor ten zajmuje się wykrywaniem bliskości innych sensorów tego samego typu. Aby umożliwić komunikację między sensorami różnych robotów muszą one implementować pewien interfejs a konkretnie muszą odpowiadać na wiadomości "pinkDistance" oraz "getPinkParams". PinkDistance służy do określenia, który sensor znajduje się najbliżej robota (to z tym chcemy się komunikować). Wymieniony zostaje unikalny token (odległość między sensorami). Rozwiązanie to wymuszone jest brakiem możliwości iterowania po duszkach. Jedyne co można zrobić aby to zastąpić, to wysłać do wszystkich duszków po tórych chcielibyśmy iterować wiadomość a odpowiedzi zgromadzić w jakiejś tabicy. Można z niej następnie wyfiltrować te, które nas interesują. 

Inne obiekty niż sensory także mogę implementować ten interfejs. Dzieku temu na przykład odbijanie się od ścian jest zaimplementowane niemal identycznie jak odbijanie między robotami.

Sam sensor zawiera także metody odpowiedzialne za wszystkie obliczenia kątów, które sprawiają, że obiekty odbijają się od siebie w teoretycznie prawidłowy sposób.


## Uwagi do implementacji algorytmu

Należy pamiętać, że framework opiera się na zasadzie "cooperative multitasking" co oznacza, że każdy proces (robot) jest odpowiedzialny za zakończenie swojej pracy w pewnym skończonym czasie. Jeśli tego nie dokona to cały system się zwiesi. Robot winien w każdym kroku podjąć decyzję o akcji do wykonania, wykonać ją a nasępnie zakończyć działania aby umożliwić innym robotom update. Dlatego w samej logice robota nie może znaleźć się pętla nieskończona. Znajduje się ona natomiast w duszku "start", który iteruje po dostępnych robotach i wysyła sygnał "run" do robota, na którego nastała kolej.