# Fitting Transit Times with LMFit

## What it does
Running `run_example3.py` reads `config3.ini`, which instructs the program to:
- read `tt.csv`
- perform a least-squares fit with 2 fitting parameters: the mean anomaly 
  of the inner and the outer planet
- save the results of each run in a separate numbered subdirectory in 
  `lmfit_best_fits.txt`

## Files in this example

Find these files in the CurveSimulator repository under doc/examples/3.

| File                           | Description                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------------|
| run_example3.py                | Execute this Python script to run this example yourself.                                            |
| **Input:**                     |                                                                                                     |
| config3.ini                    | This configuration file controls what CurveSimulator does. A copy is saved in the result directory. |
| tt.csv                         | Transit Time Observations                                                                           |
| **Output:**                    | Created by CurveSimulator in this example.                                                          |
| Subdirectories 0000, 0001, ... | Contain a text file with the best fit parameter sets. One lmfit run per line.                       |
