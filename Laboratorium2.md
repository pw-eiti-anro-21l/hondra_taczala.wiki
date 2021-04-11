# Zadanie:
 Modelowanie i wizualizacja manipulatora


# Włączanie programu:
### Nieruchome stawy
nie zrealizowano :(
### Ruchome stawy
`ros2 launch urdf_model urdf_model.launch.py`


# Struktura programu:
### Program składa się z plików:
`urdf_creator.py`: skrypt realizujący konwersje parametrów z notacji Denavita-Hartenberga oraz tworzenie pliku urdf <br>
`state_publisher.py`: skrypt publikujący na temacie `joint_states`
# RQT:

![rqt_graph](https://i.imgur.com/yKTdSoF.png)