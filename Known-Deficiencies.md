Known deficiencies of latest commit:

* Solar PV calculations are all in terms of solar time (not civil time)
* Excess energy from solar or genset (under minimum load conditions) is always automatically dumped (no explicit definition of dump load or excess power control)
* Only allows for AC-connected loads
* Only monthly average ambient temperatures are used for PV module derating (i.e. no estimation of intra-month and intra-day variations). Ideally, hourly synthetic ambient temperatures are created with some correlation to the synthetic hourly clearness indices. Calculation of PV cell temperature is also very coarse.
* No code tests!