#### The main steps of CurveSimulator's algorithm are:

* Read the parameters from the [configuration file](Config-File-and-Parameters).
* Initialize the celestial bodies.
* If not provided in the config file, calculate the state vector of each body from its Kepler orbit parameters.
* Simulate the movements of the celestial bodies and the total luminosity iteratively, starting with the initial state vectors (positions and velocities) of all bodies.
    * Calculate if bodies eclipse each other and how much. Calculate the star system's resulting total luminosity.
    * Calculate the positions of all bodies after a short period of time (defined in the config file), assuming the bodies move in straight lines.
    * Using the bodies' new positions, calculate the gravitational forces between all bodies. Use these to update each body's velocity.
    * Start with the next iteration, using the updated positions and velocities of all bodies.
* Use a subsample of the calculated positions and luminosities to generate the [video](Video). Because calculating the physics is much faster than animating, only 1 in _sampling_rate_ of the calculated iterations is used as a frame in the animation. Each frame is generated using matplotlib. The frames are converted into a video using ffmpeg. 

#### This does not work right now:
* Triply Eclipsing Triples, i.e. 3 (or more) bodies in line of sight are currently not handled correctly