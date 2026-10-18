# Fitting Flux with MCMC

## What it does
Running `run_example5.py` reads `config5.ini`, which instructs the program to:
- read `flux.csv`
- perform a Markov Chain Monte Carlo fit with 2 fitting parameters: the mean anomaly 
  of the inner and the outer planet
- save the results of each run in a separate numbered subdirectory
  - result_control.txt controls, which results are generated.

## Files in this example

Find these files in the CurveSimulator repository under doc/examples/5.

| File                           | Description                                                                                                                                               |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| run_example5.py                | Execute this Python script to run this example yourself.                                                                                                  |
| result_control.txt             | This file controls, which results are generated after each MCMC chunk.                                                                                    |
| **Input:**                     |                                                                                                                                                           |
| config5.ini                    | This configuration file controls what CurveSimulator does. A copy is saved in the result directory.                                                       |
| flux.csv                       | Transit Time Observations                                                                                                                                 |
| backend.h5                     | Emcee checkpoint file. Useful after for example a computer crash. If you want, you can resume MCMC from this checkpoint instead of starting from scratch. |
| **Output:**                    | Created by CurveSimulator in this example.                                                                                                                |
| Subdirectories 0000, 0001, ... | Contain result plots and a JSON file with transit parameters, body parameters, fit quality, and more.                                                     |

