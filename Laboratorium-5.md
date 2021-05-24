# Kinematyka odwrtona
## Pliki źródłowe:
`IKIN.py` - węzeł obliczający pozycję stawów w przestrzeni konfiguracyjnej na podstawie danej pozycji w przestrzeni operacyjnej
## Realizacja zadanej trajektorii
`ros2 launch model inv_kin.launch.py`
<br></br>
`ros2 run inverse_kin ointService`
### Prostokąt
`ros2 run inverse_kin ointClient [x, y, z, x2, y2, z2, czas, opcja, 1]`

![rectangle](https://i.imgur.com/BQlYrNa.png)

### Elipsa
`ros2 run inverse_kin ointClient [x, y, z, r ,cokolwiek, cokolwiek, czas, circle, 1]`
![elipsa](https://i.imgur.com/VCdx8j7.png
)


Wykresy dla x <-1,1>, y<3.1,3.2>, z<1,2>
![rectangle](https://i.imgur.com/JhxUOKC.png)

## RQT GRAPH
![](https://i.imgur.com/zn8RC2m.png)