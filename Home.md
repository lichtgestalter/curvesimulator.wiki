# CurveSimulator Documentation

CurveSimulator: A Star System and Lightcurve Simulator

CurveSimulator generates a [video](Video) of the movements and eclipses of celestial bodies and the resulting lightcurve. The video simultanously displays a view of the star system from the top and from the side alongside the lightcurve of the system's total luminosity over time.

It takes just [2 lines of python code](Your-Python-Code) to produce the video.

In a [configuration file](Config-File-and-Parameters), specify the physical properties of the stars and planets in your system. Also, provide some parameters of the video you want to make.

CurveSimulator is fast and the videos use little disk space. A video takes about the same time to produce as its playing time and uses less than 0.5 MB disc space per minute.

CurveSimulator uses ffmpeg to convert the data into a video. Download an executable version of ffmpeg from [ffmpeg.org](https://www.ffmpeg.org/download.html). Extract the downloaded zip file and (on Windows) add "yourdriveandpath\FFmpeg\bin" to the environment variable PATH.

For questions and comments open an issue on [GitHub](https://github.com/lichtgestalter/curvesimulator/issues).

Find out more about [how CurveSimulator works](How-CurveSimulator-works).


## Getting started
1. Install the [package](https://pypi.org/project/curvesimulator/), for example with "pip install curvesimulator".

2. CurveSimulator uses ffmpeg to convert the data into a video. Find and download an executable version of ffmpeg via [ffmpeg.org](https://www.ffmpeg.org/download.html). Extract the downloaded zip file and (on Windows) add "yourdriveandpath\FFmpeg\bin" to the environment variable PATH.

3. Create a Python script with [this code](Your-Python-Code).

4. Download this [example config file](https://github.com/lichtgestalter/curvesimulator/blob/master/configurations/MyFirstConfigFile.ini) to same directory as your Python script.

5. Run your script. If all went well, you have just generated your first video with CurveSimulator.
 



