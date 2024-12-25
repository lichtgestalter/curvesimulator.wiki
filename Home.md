# CurveSimulator: A Star System and Light Curve Simulator

## What does CurveSimulator?

CurveSimulator generates a [video](Video) of the movements and eclipses of celestial bodies and the resulting light curve. The video simultanously displays an overhead view and an edge-on view of the star system alongside the light curve of the system's total luminosity over time.

In a [configuration file](Config-File-and-Parameters), specify the physical properties of the stars and planets in your system. Also, provide some parameters of the video you want to make. Learn [how the orbital elements influence the orbits shown in the video](Orbital-Elements).

Find out more about [how CurveSimulator works](How-CurveSimulator-works).

## Why use CurveSimulator?
* CurveSimulator is especially useful for star systems that contain objects that sometimes eclipse each other. Especially exoplanets detected using the transit method. 

* When writing a paper about a star system, include a video or a link to a video in the paper.

* Use CurveSimulator to verify your results for the physical properties of the star system (masses, radii, orbital elements, ...). Generate a video using your results and check if the simulation's results (time of transit, depth of transit, impact parameter, ...) match your expectations. If not, maybe add an additional, fictional planet and see how this changes the outcome.

* Track changes in orbiting periods and the resulting transit variations.

* It takes just [2 lines of python code](Your-Python-Code) to produce the video.

* CurveSimulator is fast and the videos use very little disk space. A video takes about the same time to produce as its playing time and uses less than 0.5 MB disc space per minute.

## Getting started
1. Install the [package](https://pypi.org/project/curvesimulator/), for example with "pip install curvesimulator".

2. CurveSimulator uses ffmpeg to convert the data into a video. Find and download an executable version of ffmpeg via [ffmpeg.org](https://www.ffmpeg.org/download.html). Extract the downloaded zip file and (on Windows) add "yourdriveandpath\FFmpeg\bin" to the environment variable PATH.

3. Create a Python script with [this code](Your-Python-Code).

4. Download this [example config file](https://github.com/lichtgestalter/curvesimulator/blob/master/configurations/MyFirstConfigFile.ini) to the directory containing your Python script.

5. Run your script. If all went well, you have just generated your first video with CurveSimulator. If not, [contact me](https://github.com/lichtgestalter/curvesimulator/issues).
 
For questions and comments open an issue on [GitHub](https://github.com/lichtgestalter/curvesimulator/issues).

