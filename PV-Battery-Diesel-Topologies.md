Type 1: DC-coupled solar PV and DC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_1.png)

Type 2: AC-coupled solar PV and DC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_2.png)

Type 3: DC-coupled solar PV and AC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_3.png)

Type 4: AC-coupled solar PV and AC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_4.png)

Possible control modes:
1) Battery converter grid former, genset backup on cycle charging mode (Type 1, Type 2)
2) Genset grid former (load following), battery charged by solar PV and discharged daily (Type 3, Type 4)
3) Genset grid former (load following), battery charged by solar PV and discharged per a fixed output schedule, e.g. ramp-rate control / intermittency compensation (Type 3, Type 4)
4) Mixed master, either genset or battery converter is the grid former, both operate in load following mode (Type 3, Type 4)
5) Mixed master, genset on cycle charging mode, e.g. Sunny Island system (Type 3, Type 4)