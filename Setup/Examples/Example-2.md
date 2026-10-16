# Just generating a video

## What it does
Running `run_example2.py` reads `config2.ini`, which instructs the program to:
- run the integration once
- generate `video.mp4`, showing the movements of the bodies, the light curve 
  and the radial velocity curve

The four individual plots of the video can be enabled and disabled in the 
configuration file by setting the parameters `show_left_plot`, 
`show_right_plot`, `show_lc_plot` and `show_rv_plot` to `True` or `False`. 

## Files in this example

Find these files in the CurveSimulator repository under doc/examples/2.

| File                           | Description                                                                                          |
|--------------------------------|------------------------------------------------------------------------------------------------------|
| run_example2.py                | Execute this Python script to run this example yourself.                                             |
| **Input:**                     |                                                                                                      |
| config2.ini                    | This configuration file controls what CurveSimulator does.  A copy is saved in the result directory. |
| **Output:**                    | Created by CurveSimulator in this example.                                                           |
| Subdirectories 0000, 0001, ... | Contain the video and a JSON file with transit parameters, body parameters, fit quality, and more.   |

## Experiment with the video options

In the configuration file `config2.ini`, remove the semicolon at the 
beginning of a few lines in the `VideoPlot` section to activate them, and 
see how this changes the video when you run `run_example2.py` again.  
