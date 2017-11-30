Type 1: DC-coupled solar PV and DC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_1.png)

Type 2: AC-coupled solar PV and DC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_2.png)

Type 3: DC-coupled solar PV and AC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_3.png)

Type 4: AC-coupled solar PV and AC-coupled diesel genset:
![](https://github.com/susantoj/CENTAUR/blob/master/media/Type_4.png)

## Control modes

|Mode |Grid Former(s)        |Genset coupling      |Control philosophy   |
|:---:|:--------------------:|:-------------------:|---------------------|
|1    |Battery converter     | DC (Type 1 & 2)     |Battery dominant, genset backup on cycle charging control      |
|2    |Single changing master| AC (Type 3 & 4)     |Battery dominant, genset backup on cycle charging control      |
|3    |Single changing master| AC (Type 3 & 4)     |Battery dominant, genset backup on load following control      |
|4    |Genset                | AC (Type 3 & 4)     |Genset dominant, battery charged by solar on ramp-rate control |
|5    |Genset                | AC (Type 3 & 4)     |Genset dominant, battery charged by solar and discharged daily |
