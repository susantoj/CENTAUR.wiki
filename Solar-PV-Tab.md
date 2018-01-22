![screenshot of solar PV tab](https://github.com/susantoj/CENTAUR/blob/master/media/solar_pv_tab.png?raw=true) <!-- .element height="20%" width="20%" -->

## Site Location

* **Latitude**: GPS coordinates of the site location in decimal degrees
* **Longitude**: GPS coordinates of the site location in decimal degrees

## Solar Resource Data

There are 12 rows in the data table that represent the calendar months of the year, i.e. row 1 = January, row 12 = December

* **Ktm**: mean monthly clearness indices for the site location
* **Tamb**: mean monthly ambient temperatures for the site location

## Solar PV System

* **PV array DC output**: the rated DC capacity of the PV array at STC (Wp)
* **PV system coupling**: coupling of the PV array to the system (AC or DC)
* **PV inverter AC output**: the rated AC capacity of the inverter (for AC coupled systems)
* **Power temperature coefficient**: the module temperature derating factor (from PV module datasheet)
* **Environmental derating factor**: correction factor to allow for dirt and soiling. Guidance from AS/NZS 4509.2, typical factors are 1.0 = clean, 0.95 = moderate soiling, 0.90 = heavy soiling / dusty
* **Manufacturer tolerance factor**: derating factor to allow for manufacturer tolerances in power output (typically 0.95)
* **Inverter / SCC efficiency**: conversion efficiency of the inverter (AC coupled) or solar charge controller (DC coupled)

## Solar PV Configuration

* **Tilt angle**: tilt angle of the PV array (degrees)
* **Azimuth angle**: azimuth of the PV array (degrees). 0 degrees = south facing, 180 degrees = north facing, 90 degrees = west facing, -90 degrees = east facing
* **Albedo**: [albedo](https://en.wikipedia.org/wiki/Albedo) (or ground reflectance) of the ground around the PV array (pu). Typical values: Fresh asphalt = 0.04, Bare soil = 0.17, Green Grass = 0.25, Desert Sand = 0.40, Fresh Snow = 0.80 - 0.90