The main steps of CurveSimulator's algorithm are

* Read the parameters from the config file.
* Initialize the celestial bodies.
* If not provided in the config file, calculate the state vector of each body from its Kepler orbit parameters.
* Simulate the movements of  the celestial bodies iteratively. 
    * Starting with the initial state vectors calculate the positions of all bodies after a short period of time (defined in the config file), assuming the bodies move in straight lines.
    * xxx
    * yyy
(calculate gravity after every iteration)
* calculate eclipses and the resulting total luminosity after every iteration
* use a subsample of the calculated positions and luminosities to generate the video