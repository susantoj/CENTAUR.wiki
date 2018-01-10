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

The battery converter forms the grid and is the dominant contributor in the system. The genset is DC coupled (i.e. via a AC/DC battery charger) and acts as a backup unit when the battery state of charge is low. In such cases, the genset operates in cycle charging mode where it operates at full or near maximum capacity in order to supply the loads and charge the battery. Once the battery has reached the cycle charging SoC setpoint, the genset is switched off. In this control mode, the solar PV is typically sized to fully charge the battery each day.

### Control Mode 2: Mixed master, genset cycle charging (AC coupled)

Both the battery converter and genset can form the grid, although interchangeably, i.e. a single changing master control structure where the designated master changes depending on operation condition. This control mode is typically a battery dominant control mode where the genset acts as a backup unit and only operates when the battery state of charge is low or when the load exceeds the battery converter rating. As in mode 1, the genset operates in cycle charging mode.

**Application Example**: [SMA Sunny Island System](https://www.sma.de/en/products/battery-inverters/sunny-island-60h-80h.html). Under normal operation, the Sunny Island battery converter is the grid former and designated master unit. When the genset is activated, the battery converter switches to grid-following control and the genset becomes the grid former. The genset only ever operates in cycle charging mode, i.e. there is never any load sharing between the genset and battery converter. Whenever the genset is energised, the battery does not discharge. 

### Control Mode 3: Mixed master, genset load following (AC coupled)

Both the battery converter and genset can form the grid, although interchangeably. This control mode is typically battery dominant where the genset acts as a backup unit and only operates when the battery state of charge is low or when the load exceeds the battery converter rating. The genset is configured for load following mode and never charges the battery. 

### Control Mode 4: Genset grid former, battery ramp control

The genset forms the grid and is the dominant contributor (along with the solar PV). The battery is only used for ramp control to account for variations in solar PV output so that during a fixed daily schedule of operation (e.g. 10am to 3pm), the solar PV system can supply a firm preset output.