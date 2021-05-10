# LABORATORIUM 4 - INTERPOLACJA
## JINT
### Uruchomienie:
Rviz: `ros2 launch model jint.launch.py`<br>
Service: `ros2 run model service`<br>
Client: `ros2 run model client [translation first_rot second_rot time interpol_type]`<br>
`interpol_type` = {linear, polynomial}<br>
### Zaznaczona trajektoria:
![trajektoria jint](https://i.imgur.com/RcANOoN.png)
## OINT
### Uruchomienie:
w folderze głównym: . install/setup.bash
następnie:
ros2 launch model move
### W kolejnych konsolach po użyciu source, włączamy następujące komendy:
ros2 run model ointClient <x> <y> <z> <roll> <pitch> <yaw> <time> <option> <version> 
<br/>
//gdzie option="linear" lub "non-linear", a version = 1 lub 2
<br/>
ros2 run model ointServer 
<br/>
Następnie w RVIZ włączamy lub wyłączamy różne topici w zależności od potrzeb.