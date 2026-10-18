### result_control.txt

- This file controls, which results are generated after each MCMC chunk.
- You can modify this file while the fitting is running.
- This allows you for example to save a lot of time by generating no or very 
  few results in the early stages of your fitting run. 
- Later you can generate more results. Or all of them, simply by adding the 
  command `all` to the file.    

In this example, only the first and second result will be generated:

```
single_run                       # Plot observed vs. computed, chi squared, and residuals for all observations and save results_single_run.json.
chi_squared                      # Plot the development of reduced chi squared during fitting: reduced_chi^2_over_time.png.

# All lines after the first line that starts with # are ignored.

integrated_autocorrelation_time  # Plot the integrated autocorrelation time per fitting parameter: int_autocorr_time.png and steps_per_i_ac_time.png.
mcmc_results                     # Save results_mcmc.json.
save_bodies                      # Save the maximum-likelihood parameters of each body as a separate file with the extension .bdy.
traces                           # Plot the traces/walkers per fitting parameter: traces.png.
tt_delta                         # Plot observed vs. computed transit midpoints: tt_delta.png.
tt_multi_delta                   # Plot the development of computed transit midpoints during fitting: tt_delta_delta.png.
acceptance                       # Plot the acceptance fraction: acceptance.png.
autocorrelation_function         # Plot the autocorrelation function per fitting parameter: autocorrelation.png.
corner                           # Plot the pairwise relation of the fitting parameters in a scatter-plot matrix: corner.png.
histogram                        # Plot one or more histograms per fitting parameter (see configuration parameter bins): histograms_{bins}.png.
```

- Place this file into your working directory (where the python script is, 
that you are executing).
- After each MCMC chunk has been calculated, this file is re-read.
- All lines after the first line that starts with `#` are ignored.
- All lines containing a valid command cause the creation of specific result 
  files/plots.
- If the file is empty, or if a line starting with `#` appears before any 
  command lines, no results are generated.
- If the file contains the command `all`, all results are generated.
- If the file does not exist, all results are generated and you will get a 
  warning message.

### results_mcmc.json
This JSON file describes a MCMC fitting process and the resulting 
fitting parameters.    
It has a hierarchical structure with nested dictionaries and lists and 3 or 
4 main keys at the top level: 

* `CurveSimulator Documentation`: A string providing a URL to 
  CurveSimulator's documentation.

* `MCMC Performance`: A dictionary containing various parameters related to 
  the runtime and performance of the MCMC fitting process. When fitting 
  transit midpoints, it also contains information on fit quality.

* `Fitting Parameters`: A dictionary containing statistics for each fitting 
  parameter separately (mean, median, hdi, standard deviation, ...)

* `measured_tt_list`: When fitting transit midpoints, this dictionary 
  contains information on observed vs. computed transit times.


### Other Results and their commands in result_control.txt
- `all`   Generates all results
- `acceptance`   Plot the acceptance fraction: `acceptance.png`.
- `autocorrelation_function`   Plot the autocorrelation function per fitting 
  parameter: `autocorrelation.png`.
- `chi_squared`   Plot the development of reduced chi squared during 
  fitting: `reduced_chi^2_over_time.png`.
- `corner`   Plot the pairwise relation of the fitting parameters in a 
  scatter-plot matrix: `corner.png`.
- `histogram`   Plot one or more histograms per fitting parameter (see 
  configuration parameter bins): `histograms_{bins}.png`.
- `integrated_autocorrelation_time`   Plot the integrated autocorrelation time 
per fitting parameter: `int_autocorr_time.png and steps_per_i_ac_time.png`.
- `save_bodies`   Save the maximum-likelihood parameters of each body as a 
  separate file with the extension `.bdy`.
- `traces`   Plot the traces/walkers per fitting parameter: `traces.png`.
- `tt_delta`   Plot observed vs. computed transit midpoints: `tt_delta.png`.
- `tt_multi_delta`   Plot the development of computed transit midpoints 
  during fitting: `tt_delta_delta.png`.
