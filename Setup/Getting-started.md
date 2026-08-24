**If you run into problems at any point using _CurveSimulator_, 
please [contact us](Contact-the-Developers)!**

### 1. Install CurveSimulator
**Interpreter**: Use Python 3.12 or 3.13, preferably Python 3.13.13.   
Install the package like any other Python package.   
For example with _pip install curvesimulator_.   
Installing takes a while because there are a lot of dependencies.



### 2. Install FFmpeg

If you want to generate videos, you need to download and set up FFmpeg.   

* Linux: Check if you already have FFmpeg installed. There is a good chance 
  that you do.
* Visit [ffmpeg.org](https://www.ffmpeg.org/download.html). Find a link 
  there to download an executable version of FFmpeg. 
* Extract the zip file
* Windows: Add FFmpeg's bin directory to your system's PATH environment 
  variable.  

### 3. Run Examples

Clone [the repository](https://github.com/lichtgestalter/curvesimulator.git)

In the downloaded repository, delete every file outside the `doc` folder, 
unless you specifically want to use the current CurveSimulator code instead 
of the package you just installed. You probably do not.  

Find the [examples](Examples) under `doc/examples` and run them.

This lets you check if your installation is successful.

Also, you can probably adapt one of the examples in order to start your own 
project.

### 4. Start your own Project 

Keep it simple for the moment:
* Start with a single run - not with fitting.
* Just make a simulation. Do not provide observations yet.
* It is probably best to start with the files from [Example 2](Example-2).
* Because even if you do not plan to use _CurveSimulator_ for video generation, 
  in the beginning it is helpful to get visual confirmation that everything 
  is ok.  

When that works:
* Stick to single runs for now.
* Add one type of observations (flux or transit times or radial velocity).
* Read the page in section **Input** on this type of observations.

When that works too, you are ready for your first fit:
* Change the parameter `action` in your configuration file to `mcmc` or 
  `lmfit` and add fit-specific parameters to the configuration file or use a 
  configuration from [example 3](Example-3), [4](Example-4) or [5](Example-5).
* Using `mcmc`, for the present you can only fit flux _or_ transit times. In 
  the future _CurveSimulator_ will be able to fit any combination of flux, 
  transit_times and radial velocity.
* `lmfit` is only meant for fitting transit times. Once you obtain a 
  reasonable fit, for fitting flux it is better to switch to `mcmc`.
* Turn one or a few of the body parameters in your configuration file into 
  fitting parameters. Read [here](Fitting-Parameters) how.
* To keep it simple, do not use sector parameters for the time being.
* MCMC: start with small chunk sizes so you can monitor the results soon.
* Later on, use larger chunks. Otherwise result generation will take up too 
  much time.