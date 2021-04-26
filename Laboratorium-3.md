## Paczka: rozszerzona paczka z poprawionego lab2 -> model.

## Struktura:
KDL.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia korzystając z biblioteki PyKDL.
<br/><br/>
nonkdl.py - czyta wartości parametrów z pliku yaml, i subskrybuje topic joint_states i na ich podstawie wylicza położenie końca narzędzia 
analitycznie - bez używania biblioteki PyKDL.
<br/><br/>

Zdjęcie robota z wyznaczaniem pozycji końca narzędzia dwoma sposobami:




## Działający robot z pozycją końcówki obliczaną dwoma sposobami:
![robot](https://imgur.com/a/4ctzTBb.png)
### Niedziałające RQT-plot
![rqt_niedzialające](https://imgur.com/4x5DOIg.png)