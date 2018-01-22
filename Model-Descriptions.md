This page describes the underlying models and algorithms that drive CENTAUR.

## Solar Resource Model

The solar resource for every hour of the year (in terms of global horizontal irradiation in kWh/m2) is generated synthetically using the Aguiar and Collares-Pereira method.

A sequence of daily solar radiation values are firstly generated from monthly average clearness indexes for the specific site location (which can be obtained from databases such as [NASA SSE](https://eosweb.larc.nasa.gov/sse/)). The algorithm for generating the daily values is based on the following paper:

+ R. Aguiar and M. Collares-Pereira, ["A simple procedure for the generation of sequences of daily radiation values using Markov transition matrices"](http://www.sciencedirect.com/science/article/pii/0038092X88900497), Solar Energy, vol. 40, 269-279, 1988

The daily radiation values are then used to create sequences of hourly radiation values based on the following paper:

+ R. Aguiar and M. Collares-Pereira, ["TAG: A time-dependent, autoregressive Gaussian model for generating synthetic hourly radiation"](http://www.sciencedirect.com/science/article/pii/0038092X9290068L), Solar Energy, vol. 49, 167-174, 1992

## Solar PV Output Model

The output of the complete solar PV system (including the PV array, wiring and inverter / charge controller) is calculated as follows:

+ J. E. Hay, ["Solar energy system design: The impact of mesoscale variations in solar radiation"](https://doi.org/10.1080/07055900.1983.9649161), 
Atmosphere-Ocean, vol. 21, 2, pp. 138-157, 1983
+ J. E. Hay, ["Calculation of solar irradiances for inclined surfaces: Validation of selected hourly and daily models"](https://doi.org/10.1080/07055900.1986.9649238), Atmosphere-Ocean, vol. 24, 1, pp. 16-41, 1986
+ D. T. Reindl, and  W. A.  Beckman,  and  J. A.  Duffie, ["Diffuse fraction correlations"](https://doi.org/10.1016/0038-092X(90)90060-P), Solar Energy, vol. 45:1, 1990   
+ T.M.  Klucher,  ["Evaluation of models to predict insolation on tilted surfaces"](https://doi.org/10.1016/0038-092X(79)90110-5), Solar Energy, vol. 23:2, pp. 111-114, 1979

## Battery Charge Model

The kinetic battery model (KiBaM) developed by Manwell and McGowan is used to calculate the flow of charges into and out of the battery. The following reference papers apply:

+ J. F. Manwell, et al, ["HYBRID2 - A Hybrid System Simulation Model — Theory Manual"](http://www.ceere.org/rerl/projects/software/hybrid2/Hy2_theory_manual.pdf), National Renewable Energy Laboratory, 1997
+ J. F. Manwell, et al, ["Improvements to the Hybrid2 Battery Model"](http://www.umass.edu/windenergy/publications/published/2005/AWEA05BatteryModel.pdf), American Wind Energy Association Windpower 2005 Conference, Denver, 2005
+ J. F. Manwell and J. McGowan, ["Extension of the Kinetic Battery Model for Wind/Hybrid Power Systems"](https://www.researchgate.net/publication/246153107_Extension_of_the_Kinetic_Battery_Model_for_WindHybrid_Power_Systems), Proceedings of the 5th European Wind Energy Association Conference (EWEC ’94), pp. 284–289, 1994
