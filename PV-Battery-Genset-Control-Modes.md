## Motivation

The control of PV-genset and PV-battery hybrid systems are fairly straightforward and practically speaking, there are limited variations in how these systems can be controlled. 

However, there are numerous strategies for controlling and operating PV-battery-genset hybrid systems, each with varying answers to philosophical questions such as:
* Which element is the grid former? Can both the genset and battery form the grid?
* Can the genset and battery operate in parallel?
* What is the role of the genset? e.g. backup only, significant contributor, etc
* What is the role of the battery? e.g. ramp-rate control, main energy supply, etc

## Available Control Modes

In CENTAUR, specific control strategies for PV-battery-genset systems are explicitly defined in **control modes**. The following control modes are available.

### Control Mode 1: Battery grid former, genset cycle charging (DC coupled)

In this control mode, the battery forms the grid and is the dominant contributor in the system. The genset is DC coupled (i.e. via a AC/DC battery charger) and acts as a backup unit when the battery state of charge is low. In such cases, the genset operates in cycle charging mode where it operates at full or near maximum capacity in order to supply the loads and charge the battery. Once the battery has reached the cycle charging SoC setpoint, the genset is switched off. In this control mode, the solar PV is typically sized to fully charge the battery each day.

### Control Mode 2: Mixed master, genset cycle charging (AC coupled)

In this control mode, both the battery and genset can form the grid, although interchangeably (single changing master). Like in mode 1, this is battery dominant control mode where the genset acts as a backup unit and only operates when the battery state of charge is low or when the load exceeds the battery converter rating. As in mode 1, the genset operates in cycle charging mode.

### Control Mode 3: Mixed master, genset load following (AC coupled)

### Control Mode 4: Genset grid former, battery ramp control