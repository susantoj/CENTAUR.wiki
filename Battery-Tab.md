![screenshot of battery tab](https://github.com/susantoj/CENTAUR/blob/master/media/battery_tab.png?raw=true) <!-- .element height="20%" width="20%" -->

## Battery Configuration

* **No. batteries**: number of battery banks (in parallel)
* **Nominal capacity**: nominal capacity (in Ah) of each battery bank
* **Nominal voltage**: nominal voltage (in Vdc) of the battery

## Battery Discharge Characteristics

* Five (5) time / discharge capacity (A) points for use in estimating battery charge/discharge characteristics in the kinetic battery model. Data for these points can typically be found in battery data sheets.

## Battery Charge Parameters

* **Battery converter / inverter efficiency**: conversion efficiency of the battery converter (bi-directional) or inverter (uni-directional)
* **Battery initial state of charge**: initial SoC at the start of the simulation
* **Battery minimum state of charge**: battery SoC at end of discharge
* **Cycle charging SOC setpoint**: battery SoC at which point cycle charging is finished, i.e. in cycle charging mode, the genset will charge the battery up to this SoC

## Battery Ramp Control Parameters

Only applies to PV-battery-genset systems under control mode 4:

* **PV output setpoint for ramp control**: the firm PV output that is desired. If PV array output is lower than the setpoint, the battery will discharge to make up the difference. Likewise, if PV array output is higher than the setpoint, the battery will charge.
* **Ramp control start time**: hour of the day for ramp-control mode to start
* **Ramp control stop time**: hour of the day for ramp-control mode to stop