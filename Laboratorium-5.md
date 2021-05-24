# Kinematyka odwrtona
## Pliki źródłowe:
`IKIN.py` - węzeł obliczający pozycję stawów w przestrzeni konfiguracyjnej na podstawie danej pozycji w przestrzeni operacyjnej
## Realizacja zadanej trajektorii
`ros2 launch model inv_kin.launch.py`
`ros2 run model ointService`
### Prostokąt
`ros2 run model ointClient [x, y, z, x2, y2, z2, czas, opcja, 1]`

![rectangle](https://i.imgur.com/BQlYrNa.png)

### Elipsa
`ros2 run model ointClient [x, y, z, r ,cokolwiek, cokolwiek, czas, circle, 1]`




Wykresy dla x <-1,1>, y<3.1,3.2>, z<1,2>
``
![Screenshot_from_2021-05-17_19-04-54](file:///home/michal/Pictures/plot.png)
![rectangle](https://i.imgur.com/JhxUOKC.png)