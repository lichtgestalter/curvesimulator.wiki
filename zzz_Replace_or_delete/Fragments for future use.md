## Orbital Elements

To gain a deeper understanding of how orbital elements influence the orbits 
shown in the video, refer to the [Orbital Elements](Orbital-Elements) section.


## Why use CurveSimulator?

* fast
* user friendly
* flexible
* versatile
* ongoing development
* you can team up with the developers


## CurveSimulator's Core Algorithm

CurveSimulator operates through the following main steps:

* **Parameter Acquisition**
   * Read parameters from the [configuration file](Configuration).

* **System Initialization**
   * Initialize celestial bodies.
   * If not provided in the configuration file, calculate each body's state vector 
     from its Kepler orbit parameters.

* **Iterative Simulation**

   Starting with initial state vectors (positions and velocities) for all 
  bodies:
   * Calculate eclipses and resulting total luminosity of the star system.
   * Project body positions after a short time interval (as defined in the 
     configuration file), assuming linear motion.
   * Compute inter-body gravitational forces and update velocities accordingly.
   * Proceed to the next iteration with updated positions and velocities.

* **Video Generation**
   * Select a subsample of calculated positions and luminosities for animation.
   * Generate individual frames using matplotlib (1 frame per 
     _sampling_rate_ iterations).
   * Compile frames into a [video](Example-Videos) using FFmpeg.

* **Result Output**
    * Save the program's configuratiuon and the simulated transit parameters 
      in a [result file](Results).
    * [Evaluate](Result-Evaluation) the results.

Note: The physics simulation runs much faster than the animation process, 
hence the use of subsampling for video creation.


## Result Evaluation

CurveSimulator generates a [result file](Results) in JSON format. This page 
describes how to extract data from this file.
