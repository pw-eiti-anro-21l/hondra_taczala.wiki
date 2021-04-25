## Paczka: rozszerzona paczka z poprawionego lab2 -> model.

## Struktura:
KDL.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia korzystając z biblioteki PyKDL.
<br/><br/>
nonkdl.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia 
analitycznie - bez używania biblioteki PyKDL.
<br/><br/>