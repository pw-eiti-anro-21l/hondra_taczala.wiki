# LABORATORIUM 4 - INTERPOLACJA
## JINT
### Uruchomienie:
Rviz: `ros2 launch model jint.launch.py`<br>
Service: `ros2 run model service`<br>
Client: `ros2 run model client [translation first_rot second_rot time interpol_type]`<br>
`interpol_type` = {linear, polynomial}<br>
### Zaznaczona trajektoria:
![trajektoria jint](https://i.imgur.com/RcANOoN.png)
Wartości dla interpolacji nieliniowej<br/>
![translation](https://i.imgur.com/6eCnl9U.png)
![first_rotation](https://i.imgur.com/hCo4Bfn.png)
![second_rotation](https://i.imgur.com/kiRWwSf.png)

Wartości dla interpolacji liniowej<br/>

![first_translation](https://i.imgur.com/Uc20ovj.png)
![translation](https://i.imgur.com/DI2MzHd.png)
![second_translation](https://i.imgur.com/GB6bKJw.png)

## OINT
### Uruchomienie:
w folderze głównym: . install/setup.bash
następnie:
ros2 launch model move.launch.py
### W kolejnych konsolach po użyciu source, włączamy następujące komendy:
ros2 run model ointClient <x> <y> <z> <roll> <pitch> <yaw> <time> <option> <version> 
<br/>
//gdzie option="linear" lub "non-linear", a version = 1 lub 2
<br/>
ros2 run model ointServer 
<br/>
We włączonym wcześniej RVIZ, zmieniamy konfiguracje na interpolation.rviz<br/>
Następnie w RVIZ włączamy lub wyłączamy różne topici w zależności od potrzeb.<br>
Liniowe przebiegi analogiczne jak wyżej.
<br/>
Przebiegi funkcją sklejaną:

![z](https://i.imgur.com/ixACFTM.png)
![y](https://i.imgur.com/ykZSd4l.png)
![x](https://i.imgur.com/nT3zQyY.png)
## WAŻNE
### Powyżej zostały przedstawione wykresy dla wartości X,Y,Z. Wartości odpowiadające za obrót(roll, pitch, yaw) są publikowane za pomocą kwaternionu, który nie pokazuje liniowości lub nieliniowości funkcji i ciężko z niego cokolwiek odczytać, więc nie zostały tutaj uwzględnione.
### Wygląd w RVIZIE
![sciezka michau](https://i.imgur.com/K5dTwHQ.png)