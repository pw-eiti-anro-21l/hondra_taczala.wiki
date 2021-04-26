## Paczka: rozszerzona paczka z poprawionego lab2 -> model.

## Struktura:
KDL.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia korzystając z biblioteki PyKDL.
<br/><br/>
nonkdl.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia 
analitycznie - bez używania biblioteki PyKDL.
<br/><br/>


## Uruchamianie:
Jeżeli chcemy zmienić parametry robota, robimy to w pliku urdf/model_link_params.yaml a następnie uruchamiamy plik model/setParameters.py
<br/><br/>
Zbudowanie paczki: colcon build --symlink-install --packages-select model<br/><br/>
Włączenie rviza z robotem z ruchomymi stawami: ros2 launch model move.launch.py<br/><br/>
Włączenie gui: ros2 launch model gui.launch.py<br/><br/>
Włączenie programów, liczących pozycje końcówki narzędzia: ros2 launch model KDL_NONKDL_RVIZ_launch.py<br/><br/>



## Działający robot z pozycją końcówki obliczaną dwoma sposobami:
![robot](https://imgur.com/DPBSbdi.png)
### Niedziałające RQT-plot
![rqt_niedzialające](https://imgur.com/4x5DOIg.png)
### RQT GRAPH
![rqt_niedzialające](https://imgur.com/6Mw2TOh.png)
### Poprawność działania:
Dla każdego ustawienia wartości d, theta1, theta2, pozycja końcówki z obu sposobów liczenia za każdym razem jest w tym samym miejscu i pokrywa się z końcówką narzędzia. Niestety przez niedziałający rqt-plot nie byliśmy w stanie tego dokładnie udokumentować