# Zadanie:

Napisanie programu, który pozwoli sterowanie żółwiem ,,turtlesim" za pomocą wybranych klawiszy ustalanych za pomocą rosparam.

# Włączanie programu:
Program działa przy włączonych równocześnie plikach turtlesim z paczki turtlesim i move z paczki turtle_maneuver.
### Możemy je włączyć razem używając komendy:

`ros2 launch turtle_maneuvering test_params.launch.py`
### Zmiana parametrów:
Domyślnie parametry wczytywane są z pliku o ścieżce `config/params.yaml`, gdzie możemy je edytować. Parametry można ustawiać również w czasie wykonywania programu przy pomocy `ros2 param set /keyboard_param_node <PARAMETR> <klawisz>`, gdzie do PARAMETRÓW należy {up, down, left, right}
# Sterowanie:
q - wyjście z programu
<br />
w,a,s,d - początkowo ustawione przyciski sterowania
# Struktura programu:

### Program składa się z plików:
maneuver.py - Plik główny, odpowiedzialny za działanie całego programu i łączenie pozostałych plików.
<br/>
turtleSpeed.py - Plik zawierający klasę TurtleSpeed, która odpowiada za zarządzanie parametrami prędkości i obrotu żółwia.
<br/>
parameter.py - Plik odpowiedzialny za zarządzanie parametrami.

# Użyte węzły:
minimal_publisher - węzeł wysyłający obiekty typu Twist, pozwalający na nadawanie żółwiowi zadanych parametrów prędkości<br/>
keyboard_param_node - węzeł wysyłający parametry<br/>
turtlesim - węzeł z żółwiem turtlesim

![rqt_graph](https://i.imgur.com/QZWLZub.png)