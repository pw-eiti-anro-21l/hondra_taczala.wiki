# Zadanie:

Napisanie programu, który pozwoli sterowanie żółwiem ,,turtlesim" za pomocą wybranych klawiszy ustalanych za pomocą rosparam.

# Struktura programu:

### Program składa się z plików:
maneuver.py - Plik główny, odpowiedzialny za działanie całego programu i łączenie pozostałych plików.
<br/>
turtleSpeed.py - Plik zawierający klasę TurtleSpeed, która odpowiada za zarządzanie parametrami prędkości i obrotu żółwia.
<br/>
parameter.py - Plik odpowiedzialny za zarządzanie parametrami.

# Użyte węzły:
minimal_publisher - węzeł wysyłający obiekty typu Twist, pozwalający na nadawanie żółwiowi zadanych parametrów prędkości
