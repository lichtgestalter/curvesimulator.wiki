# CurveSimulator: A Star System and Light Curve Simulator

## What does CurveSimulator?

CurveSimulator generates [videos](Video) depicting the movements and 
eclipses of celestial bodies along with their resulting light curves. The 
video output simultaneously displays an overhead view and an edge-on view 
of the star system, accompanied by a graph showing the system's total 
luminosity over time.

Users can specify the physical properties of stars and planets in their 
system through a [configuration file](Configuration-File-and-Parameters). 
Additionally, various parameters for the desired video output can be set.

Apart from the video, a [result file](Results) gets saved in JSON format. 
It contains all configuration parameters and the resulting parameters of 
each transit like for example Time of Transit and Impact Parameter.

To gain a deeper understanding of how orbital elements influence the orbits 
shown in the video, refer to the [Orbital Elements](Orbital-Elements) section.

For more detailed information on the inner workings of CurveSimulator, 
explore the [How CurveSimulator Works](How-CurveSimulator-works) section.

## Why use CurveSimulator?

* **Ideal for Eclipse Simulations:** CurveSimulator is especially useful 
  for simulating star systems with objects that occasionally eclipse each 
  other, particularly exoplanets detected using the transit method.

* **Enhanced Research Presentations:** When writing papers about star 
  systems, researchers can include videos or links to simulations, 
  providing a dynamic visual representation of their findings.

* **Result Verification:** Users can verify their calculations of a star 
  system's physical properties by generating a video and comparing the 
  simulation's results (e.g., transit timing, depth, impact parameter) with 
  expected values.

* **Hypothesis Testing:** The tool allows for the addition of fictional 
  planets, enabling users to observe how these changes affect the system's 
  behavior.

* **Orbital Variation Analysis:** CurveSimulator can track changes in 
  orbiting periods and the resulting transit variations.

* **Simplicity and Efficiency:** Generating a video requires just 
  [two lines of Python code](Your-Python-Code).

* **Resource-Friendly:** The software is fast and produces compact video 
  files, typically taking about the same time to produce as the video's 
  runtime and using less than 0.5 MB of disk space per minute.

## Getting started
* **Install the package using pip:** `pip install curvesimulator`

* **Download and set up ffmpeg:** CurveSimulator uses ffmpeg to convert 
   the data into a video. Visit 
  [ffmpeg.org](https://www.ffmpeg.org/download.html) to download an 
  executable version. Extract the zip file and add the bin directory to 
  your system's PATH environment variable.

* **Create a Python script:** Use 
   [this code](Your-Python-Code).

* On the same level as the directory where you placed the Python script, 
  create 3 directories with the names `configurations`, `animations` and `results`.

* **Create a configuration file:** Download this
   [example configuration file](https://github.com/lichtgestalter/curvesimulator/blob/master/configurations/MyFirstConfigFile.ini) 
   to the directory `configurations`.

* **Run your script.** If successful, you will have generated your first 
   video with CurveSimulator. You will find it in the directory `animations`.

For questions, comments, or troubleshooting, please open an issue on the 
[CurveSimulator GitHub repository](https://github.com/lichtgestalter/curvesimulator/issues).