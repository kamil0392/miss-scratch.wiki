# Zbieranie obiektów

Link do projektu na scratch: [link](https://scratch.mit.edu/projects/65432314/)

![](http://i.imgur.com/MIIwCwY.png)

## Zarys frameworku

### Inicjalizacja

Główny kod inicjalizacyjny znajduje się w duszku "start"

![](http://i.imgur.com/WBL6D2t.png)

Inizjalizację pozycji obiektów dokonuje się w metodzie "initialize". Na powyższym zdjęciu widać przykładowy sposób inicjalizacji 2 robotów, 7 obiektów i 2 koszy na śmieci.

W odpowiedzi na wiadomość "initialize_robot", robot oraz wszystkie sensory i efektory z nim związane wykonują niemal identyczną sekwencję inizjalizacyjną, dzięki której w dalszej części programu robot może z łatwością komunikować się ze swoimi komponentami.

initialize_robot
* wejście
    - id
    - x
    - y
    - angle

## Sensory

### Sensor odległości
 
pass

## Efektory

### Silnik + koła

pass

### Chwytak

pass
