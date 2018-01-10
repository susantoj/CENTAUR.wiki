At the core of CENTAUR is a chronological simulation engine that calculates energy balances (supply and demand) for every hour of a standard year (8760 hours). 

## Program Flow

For every hour of the year:
1. Calculate system load demand 
2. Synthetically generate the solar resource (irradiation) and calculate solar PV system output
3. For a given control mode / strategy:
   * Calculate dispatchable generator loading and fuel use
   * Determine if battery is charging or discharging and compute battery state of charge (SoC)
   * Calculate excess solar energy or genset power
   * Calculate amount of capacity shortage if supply is inadequate