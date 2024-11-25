The main steps of CurveSimulator*s alogorithm are

* Read the parameters from the config file.
* Initialize the celestial bodies.
* If not provided in the config file, calculate the state vector of each body from its Kepler orbit parameters.
* Simulate the movements of  the celestial bodies iteratively. 
    * (calculate gravity after every iteration)
* calculate eclipses and the resulting total luminosity after every iteration
* use a subsample of the calculated positions and luminosities to generate the video