# Comparing Computed vs. Observed Flux, RV and Transit Times and generating a video

## What it does
Running `run_example1.py` reads `config1.ini`, which instructs the program to:
- read `flux.csv`, `sector_params.csv`, `rv.csv`, and `tt.csv`
- run the integration once
- generate `video.mp4`, showing the movements of the bodies, the light curve 
  and the radial velocity curve
- add Gaussian white noise to the simulated flux and save it as `sim_flux.csv`
- calculate all transit events and save the parameters of each individual 
  transit, along with extensive additional information, in a JSON file
- generate numerous plots comparing the observed and computed flux, radial 
  velocity, and transit times
- save the results of each run in a separate numbered subdirectory

The individual components can be disabled in the configuration file by 
commenting out the corresponding file names.

For example you can
- disable the generation of the video
- disable the generation of the simulated flux file 
- only read in the flux instead of using flux, TT and RV observations
- set all per-sector offsets and jitters in the flux to zero by commenting 
  out the sector params file 

## Files in this example

Find these files in the CurveSimulator repository under doc/examples/1.

| File                           | Description                                                                                                                               |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| run_example1.py                | Execute this Python script to run this example yourself.                                                                                  |
| run_example1_advanced.py       | Does the same as run_example1.py but also demonstrates how to access the Python objects containing the results of the CurveSimulator run. |
| **Input:**                     |                                                                                                                                           |
| config1.ini                    | This configuration file controls what CurveSimulator does.                                                                                |
| flux.csv                       | Flux observations.                                                                                                                        |                                                                                     |
| sector_params.csv              | Parameters for flux offset and jitter per sector.                                                                                         |                                                                                     |
| rv.csv                         | Radial velocity observations.                                                                                                             |
| tt.csv                         | Transit times observations.                                                                                                               |                                                                             |
| **Output:**                    | Created by CurveSimulator in this example.                                                                                                |
| sim_flux.csv                   | Simulated flux including white noise.                                                                                                     |
| video.mp4                      | Video of the simulation.                                                                                                                  |
| Subdirectories 0000, 0001, ... | Contain result plots and a JSON file with transit parameters, body parameters, fit quality, and more.                                     |
