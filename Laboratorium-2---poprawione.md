# Zadanie:
 Modelowanie i wizualizacja manipulatora


# Włączanie programu:
Budujemy paczkę za pomocą komendy:
`colcon build --symlink-install --packages-select urdf_model; source install/setup.bash`
### Nieruchome stawy
`ros2 launch model fixed.launch.py`
### Ruchome stawy
`ros2 launch model move.launch.py` - włącza zarówno rviza jak i napisany program, ale do działania musimy jeszcze włączyć GUI.
### GUI do ruchomych stawów:
`ros2 launch model gui.launch.py`


# Struktura programu:
### Program składa się z plików:
`setParameters.py` - na podstawie parametrów z pliku model_link_params.yaml tworzy plik model.yaml z wartościami z których będzie zbudowany plik URDF.<br/>
`move.urdf.xacro.xml` - plik urdf, korzystający z parametrów z pliku model.yaml i xarco, odpowiadający za robota z ruchomymi stawami.<br/>
`fixed.urdf.xacro.xml` - plik urdf, korzystający z parametrów z pliku model.yaml i xarco, odpowiadający za robota z unieruchomionymi stawami.


### Zmiana parametrów:
W pliku `model/urdf/model_link_params.yaml`, zmieniamy wartości parametrów.
# RQT:

![rqt_plot](https://i.imgur.com/OdZHnqc.png)

## Działający robot:
![robot](https://i.imgur.com/xHiP7Hb.png)