# Getting started

## Install CurveSimulator
Install the package like any other Python package.   
For example with `pip install curvesimulator`.   
Installing takes a while because there are a lot of dependencies.

## Install ffmpeg

If you want to generate videos, you need to download and set up ffmpeg.   

* Linux: Check if you already have ffmpeg installed. There is a good chance 
  that you do.
* Visit [ffmpeg.org](https://www.ffmpeg.org/download.html) to download an 
executable version. 
* Extract the zip file
* Windows: Add ffmpeg's bin directory to your system's PATH environment 
  variable.  

## Run Examples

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