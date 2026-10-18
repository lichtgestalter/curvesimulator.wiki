# Fitting Transit Times with MCMC

## What it does
Running `run_example4.py` reads `config4.ini`, which instructs the program to:
- read `tt.csv`
- perform a Markov Chain Monte Carlo fit with 1 fitting parameter: 
  - the mean anomaly of the inner planet (which also has a normal prior)
- save the results of each run in a separate numbered subdirectory
  - result_control.txt controls, which results are generated.

## Files in this example

Find these files in the CurveSimulator repository under doc/examples/4.

| File                           | Description                                                                                           |
|--------------------------------|-------------------------------------------------------------------------------------------------------|
| run_example4.py                | Execute this Python script to run this example yourself.                                              |
| result_control.txt             | This file controls, which results are generated after each MCMC chunk.                                |
| **Input:**                     |                                                                                                       |
| config4.ini                    | This configuration file controls what CurveSimulator does. A copy is saved in the result directory.   |
| tt.csv                         | Transit Time Observations                                                                             |
| **Output:**                    | Created by CurveSimulator in this example.                                                            |
| Subdirectories 0000, 0001, ... | Contain result plots and a JSON file with transit parameters, body parameters, fit quality, and more. |
