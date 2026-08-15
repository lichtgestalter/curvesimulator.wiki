## How it works

The only thing you have to do in Python is to tell Curvesimulator which 
configuration file to use.  

Everything Curvesimulator does is controlled by this configuration file.

For your own configuration file use one of the configuration files from the 
[Examples](Examples) as a starting point.    
Then have a look at all existing parameters 
in [all_params.ini](Input/all_params.ini) and perhaps copy&paste some 
additional parameters from there.    

This page describes all sections and parameters of the configuration file.

## Sections

The configuration file consists of these sections:
* `Astronomical Constants`
* `Results`
* `Simulation`
* `Fitting`
* `Video`
* `VideoScale`
* `VideoPlot`
* one section for each celestial body in the simulation   

### Astronomical Constants
The parameters in this section are provided for your convenience. 
You may utilize them when defining other parameters within the 
configuration file.

Example: Expressing the size of the visible area in a plot in astronomical 
units (in section `VideoScale`):

```python
scope_left = 2.5 * au
```

### Results
...

### Simulation
...

### Fitting
...

### Video
This section controls location, length and quality of the generated video.

### VideoScale
This section governs the dimensions of objects within the animation, 
balancing realism with visual clarity.

Due to the vast size difference between stars and planets, depicting them 
to scale in a single animation is often impractical. CurveSimulator offers 
parameters to adjust the relative sizes of celestial bodies in the 
animation. Note that this scaling typically results in animated eclipses 
appearing longer than they would in reality.

Setting `autoscaling = on` typically yields optimal results. This option 
automatically adjusts scaling, applying logarithmic scaling when necessary. 
Use `min_radius` and `max_radius` to specify the smallest and largest 
object radii in the animation.

Alternatively, with `autoscaling = off`, you can manually define separate 
scales for stars and planets in both the overhead (left) and edge-on (right)
views.

### VideoPlot
This section controls the simulation's start date, the size of the moving 
red dot on the light curve, and the size of the overhead view and edge-on 
view. Apart from `start_date`, it is best not to change the other 
parameters in this section, except if the plots do not fit well on your 
screen, for example, because your screen has an uncommon aspect ratio.

### Celestial Body Sections

All following sections define physical bodies in the simulation. The 
section names define the names of the bodies.

The first body in the configuration file is considered to be the primary star of 
the system. No orbit parameters are needed for this body. 

Note that not all 
[Kepler orbit parameters](Orbital-Elements) have to be provided because 
some parameters can be derived from others. This gives you some flexibility.
Instead of Kepler parameters you can also just provide a state vector. For 
each celestial body, the provided orbit paramters may be a different subset 
of the possible parameters.

## Parameters

This is an overview of all available parameters for the configuration of 
CurveSimulator runs.   

In some web browsers you may have to scroll to the right in order to see the 
rightmost column `Example Value`.

All parameters with their explanatory comments can also be viewed in
[this textfile](Input/all_params.ini).

| Section / Parameter | Comment | Default Value | Example Value |
|---|---|---|---|
| [Astronomical Constants] | Do not remove any parameters from this section! You may use the constants defined in this section in all subsequent sections, e.g. "scope_left = 1.9 * au". |  |  |
| g | [m^3 / (kg * s^2)] Gravitational constant | 6.67430e-11 | 6.67430e-11 |
| au | [m]   Astronomical unit | 1.495978707e11 | 1.495978707e11 |
| l_sun | [W]   Solar luminosity | 3.828e26 | 3.828e26 |
| r_sun | [m]   Solar radius R⊙ | 6.957e8 | 6.957e8 |
| m_sun | [kg]  Solar mass M⊙ | 1.98847e30 | 1.98847e30 |
| r_jup | [m]   Jupiter radius | 7.1492e7 | 7.1492e7 |
| m_jup | [kg]  Jupiter mass | 1.8981246e27 | 1.8981246e27 |
| r_nep | [m]   Neptune radius | 2.4622e7 | 2.4622e7 |
| m_nep | [kg]  Neptune mass | 1.024092e26 | 1.024092e26 |
| r_earth | [m]   Earth radius R⊕ | 6.378135e6 | 6.378135e6 |
| m_earth | [kg]  Earth mass M⊕ | 5.9720e24 | 5.9720e24 |
| hour | [s]   One hour in seconds | 60 * 60  | 60 * 60  |
| day | [s]   One day in seconds | hour * 24 | hour * 24 |
| year | [s]   Approximate length of one tropical Earth year | day * 365.24219  | day * 365.24219  |
| rad2deg | Conversion factor: radians to degrees (180 / π) | 57.29577951308232 | 57.29577951308232 |
|  |  |  |  |
| [Results] |   |  |  |
| results_directory | Results are saved in the next available numbered subdirectory. | . | ../results/mcmc |
| result_file | Simulation results, such as transit times, are saved to this file. Comment out this parameter if you do not need the output file. | None | TOI-4504.json |
| comment | Optional comment for use via the Python API e.g. as the title of result plots. | No comment | TESS Sectors 21 - 98 |
| verbose | If False, only error messages are printed to the console. Useful when running MCMC. | False | True |
| transit_precision | [s] Simulated TT, T1, etc. are calculated to this precision. | 1 | 1 |
| max_interval_extensions | Integer: In unstable systems or when using a very large dt, the search for a Transit Time (TT) may have to be extended. If no TT is found within max_interval_extensions * dt of the expected transit interval, the search for that particular TT is aborted. | 10 | 5 |
| flux_data_directory | Downloaded and processed flux data are saved to this directory. | . | ../data/fluxdata |
|  |  |  |  |
| [Simulation] |   |  |  |
| action | Allowed values: mcmc (MCMC fit), lmfit (least-squares fit), single_run (run one simulation), get_tess_data, process_tess_data, guifit (upcoming feature), results_only (upcoming feature, read existing results and generate reports) | results_only | single_run |
| jacobi_masses | REBOUND parameter. See https://rebound.hanno-rein.de/ipython_examples/OrbitalElements/ . | True | False |
| dt | [s] Time step between simulation iterations. Use a larger value to improve MCMC performance. Use a smaller value for video generation or when accurate transit times are required. | 1000 | 5000 |
| start_date | [days] Start date of the simulation, typically expressed as a Barycentric Julian Date (TDB). | 0.0 | 2460000.12 |
| starts | [days] Start times of the intervals for which simulation data are calculated. | [] | [2460073.4] |
| ends | [days] End times of the intervals for which simulation data are calculated. | [] | [2460073.8] |
| sim_flux_file | If specified, the simulated flux is saved to this CSV file. Has columns time, flux, and flux_err. If parameter flux_file is specified, column time is identical in both files. | None | ../sims/sim001.csv |
| sim_flux_err | Gaussian white noise with standard deviation sim_flux_err is added to the simulated flux. (Only when parameter flux_file is not specified.) | 0.0 | 0.004 |
|  |  |  |  |
| [Fitting] |   |  |  |
| lmfit_method | LMfit parameter specifying the optimization algorithm. Try powell, nelder, or differential_evolution. See https://lmfit.github.io/lmfit-py/fitting.html . | powell | nelder |
| ls_chunk_size | Integer: Number of least square runs before process queue gets emptied and multiprocessing restarts. | 1000 | 1000 |
| ls_steps | Integer: Total number of least square runs. Simply use a huge number and stop the program when the results are stable. | 10000 | 10000 |
| ls_max_tt_delta | [days] Least square minimizing stops when the largest difference between a measured TT and its matched simulated TT falls below this value. | 1/(24*60*60) | 1e-4 |
| mcmc_multi_processing | Enable multiprocessing for significantly faster MCMC execution. Disable only for debugging MCMC. | True | True |
| backend | Filename of the emcee checkpoint file. Useful after a computer crash or power failure. No backup is generated if parameter is None. | None | backend.h5 |
| load_backend | Resume MCMC from the existing emcee checkpoint instead of starting from scratch. | False | True |
| walkers | Integer: Number of MCMC walkers. | 32 | 250 |
| steps | Integer: Number of MCMC steps after the burn-in phase. Simply use a huge number and stop the program when the results are stable. | 10000 | 1e8 |
| moves | emcee parameter. See https://emcee.readthedocs.io/en/stable/user/moves/ . | (emcee.moves.StretchMove(a=2.0)) | (emcee.moves.StretchMove()     , 0.6), (emcee.moves.DEMove       (), 0.4) |
| burn_in | Integer: Number of initial MCMC samples discarded as burn-in. Must be positive. | 500 | 2000 |
| chunk_size | Integer: Results are generated and saved every chunk_size steps after burn-in. | 500 | 1000 |
| thin_samples | Integer: Retain every <thin_samples>-th sample from the MCMC chain to reduce autocorrelation and output size. | 10 | 50 |
| free_parameters | Integer: Number of free parameters in the fitting model. Used to calculate the p-value from the chi-squared statistic. | None | 13 |
| flux_file | Flux measurement file. Must contain the columns "time" (days), "flux" (normalized flux), and "flux_err" (normalized standard deviation). Must also contain column "sector" if free_sector_params_file is not None. | None | ../flux/sector95.csv |
| sector_params_file | File with fittting parameters for flux offset and jitter per sector. Must contain the columns "sector", "offset", "offset_low", "offset_up", "offset_spread", "jitter", "jitter_low", "jitter_up", "jitter_spread". | None | sector_params.csv |
| sector_params_fit | True: sector parameters are treated as fitting parameters. False: sector parameters are treated as fixed. | False | True |
| tt_file | Measured transit times. Must contain a column named "tt" with transit midpoints (additional columns are allowed). | None | ../data/TOI-4504/tt.csv |
| eclipsers_names | Only primary transits of these bodies are considered when fitting transit times. Separate body names with commas. | None | TOI4504c, TOI4504d |
| eclipsees_names | Only transits across these bodies are considered when fitting transit times. Separate body names with commas. | None | TOI4504 |
| rv_file | Radial velocity measurements. Expected columns are time, rv and rv_err. | None | ../data/TOI-4504/rv.csv |
| rv_body | Name of the star for which radial velocities were measured. There can be max one RV body. | None | TOI4504 |
| tt_padding | In flux dataplots for single transits, the time axis ranges from tt - tt_padding to tt + tt_padding. | 0.3 | 0.3 |
| flux_weight | Relative weight of flux residuals compared with RV and TT residuals. | 1 | 1 |
| tt_weight | Relative weight of TT residuals compared with RV and flux residuals. | 1 | 1 |
| rv_weight | Relative weight of RV residuals compared with TT and flux residuals. | 1 | 1 |
| bins | Integer(s): Number of bins in mcmc histograms. Multiple values may be specified, separated by commas. Then a histogram will be generated for every bin value. | 30 | 30, 200 |
| flux_plots_top | Upper y-axis limit for normalized flux plots. | 1.015 | 1.01 |
| flux_plots_bottom | Lower y-axis limit for normalized flux plots. | 0.97 | 0.975 |
| unit | Specify the display unit for each parameter in result plots. | {"mass": "m_jup", "radius": "r_jup", "e": "1", "i": "deg", "P": "d", "a": "AU", "Omega": "deg", "omega": "deg", "pomega": "deg", "L": "deg", "ma": "deg", "ea": "deg", "nu": "deg", "T": "s", "t": "s"} | {"mass": "m_jup", "radius": "r_jup", "e": "1", "i": "deg", "P": "d", "a": "AU", "Omega": "deg", "omega": "deg", "pomega": "deg", "L": "deg", "ma": "deg", "ea": "deg", "nu": "deg", "T": "s", "t": "s"} |
| scale | Conversion factors applied to each parameter so that values are displayed in the units specified in parameter unit. | {"mass": 1/m_jup, "radius": 1/r_jup, "e": 1, "i": rad2deg, "P": 1/day, "a": 1/au, "Omega": rad2deg, "omega": rad2deg, "pomega": rad2deg, "L": rad2deg, "ma": rad2deg, "ea": rad2deg, "nu": rad2deg, "T": 1, "t": 1} | {"mass": 1/m_jup, "radius": 1/r_jup, "e": 1, "i": rad2deg, "P": 1/day, "a": 1/au, "Omega": rad2deg, "omega": rad2deg, "pomega": rad2deg, "L": rad2deg, "ma": rad2deg, "ea": rad2deg, "nu": rad2deg, "T": 1, "t": 1} |
|  |  |  |  |
| [Video] |   |  |  |
| video_file | The generated video is saved to this file. Comment out this parameter to disable video generation. | None | ../videos/1st_Transit.mp4 |
| frames | Integer: Number of video frames. Increasing this value increases both rendering time and animation length. | 150 | 80 |
| fps | Integer: Frames per second. Set to 25 or higher for good quality. Higher values make the animation play faster and shorten its duration. | 30 | 25 |
| clockwise | When viewed from above, do the bodies orbit their primary clockwise? | False | True |
|  |  |  |  |
| [VideoScale] | Controls the visual scale of objects in the animation. |  |  |
| scope_left | [m] The left plot displays the region [-scope_left, scope_left]. The plot is centered on (0, 0). | au | 0.3 * au |
| scale_bar_length_left | [m] Real-world length represented by the scale bar in the left plot. | au | 0.1 * au |
| star_scale_left | If autoscaling is disabled, star radii are multiplied by this factor in the left view. | 1.0 | 1.5 |
| planet_scale_left | If autoscaling is disabled, planet radii are multiplied by this factor in the left view. | 1.0 | 6.0 |
| scope_right | [m] The right plot displays the region [-scope_right, scope_right]. The plot is centered on (0, 0). | au | 0.015 * au |
| scale_bar_length_right | [m] Real-world length represented by the scale bar in the right plot. | au | 0.01 * au |
| star_scale_right | If autoscaling is disabled, star radii are multiplied by this factor in the right view. | 1.0 | 1.0 |
| planet_scale_right | If autoscaling is disabled, planet radii are multiplied by this factor in the right view. | 1.0 | 1.0 |
| autoscaling | Allowed values: on, off | on | off |
| min_radius | [%] If autoscaling is enabled, the smallest celestial body has this radius relative to the plot size. Radius = 100 would fill the entire plot. | 0.4 | 0.4 |
| max_radius | [%] If autoscaling is enabled, the largest celestial body has this radius relative to the plot size. Radius = 100 would fill the entire plot. If necessary, scaling is performed logarithmically instead of linearly. | 2.0 | 2.0 |
|  |  |  |  |
| [VideoPlot] |   |  |  |
| show_left_plot | Show the star system viewed from above (upper-left plot). | True | True |
| show_right_plot | Show the star system viewed from Earth (upper-right plot). | True | True |
| show_lc_plot | Show the light curve plot (flux). | True | True |
| show_rv_plot | Show the radial velocity plot. | False | False |
| main_title | Main title of the plot. | Main Title | 1st transit of TOI 4504d |
| left_title | Title of the left plot. | View from above | View from above |
| right_title | Title of the right plot. | View from Earth | View from Earth |
| flux_dot_height | Height of the red dot in the light curve plot relative to the y-axis height. | 0.077 | 1/17 |
| flux_dot_width | Width of the red dot in the light curve plot relative to the x-axis width. | 0.005 | 1/290 |
| rv_dot_height | Height of the green dot in the radial velocity plot relative to the y-axis height. | 0.077 | 1/17 |
| rv_dot_width | Width of the green dot in the radial velocity plot relative to the x-axis width. | 0.005 | 1/290 |
| figure_width | Integer: Width of the figure containing all plots and animations. Adjust this parameter only if the plots in the video do not fit on your screen. | 16 | 16 |
| figure_height | Integer: Height of the figure containing all plots and animations. Adjust this parameter only if the plots in the video do not fit on your screen. | 8 | 8 |
| xlim | Left and right views show x-values between -xlim and +xlim. Adjust this parameter only if the plots in the video do not fit on your screen. | 1.25 | 1.25 |
| ylim | Left and right views show y-values between -ylim and +ylim. Adjust this parameter only if the plots in the video do not fit on your screen. | 1.0 | 1.0 |
|  |  |  |  |
| [All Body Parameters] | All subsequent sections define celestial bodies in the simulation. Section names define the body names. REBOUND supports only plain ASCII characters in body names. When Jacobi coordinates are used, bodies must be ordered from the inside out (e.g., star, inner planet, outer planet). This section is intended solely as a reference example. It specifies every supported parameter, although many of them are mutually exclusive or redundant, and therefore should not be used as an actual body definition. |  |  |
| file | Upcoming feature: Load all body parameters from this file. If file is not None, all other parameters in this section are ignored. | None | TOI4504c.bdy |
| color | [1], [1], [1] RGB values used in the animation. All three values must be between 0 and 1. | None | 0.99, 0.99, 0.11 |
| image_file_left | Experimental: Use this image to represent the body in videos instead of the default circle. Image dimensions may not match the body size. | None | star_large.png |
| image_file_right | Experimental: Use this image to represent the body in videos instead of the default circle. Image dimensions may not match the body size. | None | star_small.png |
| body_type | star or planet | None | star |
| primary | If None for all bodies, orbital parameters are interpreted as Jacobi coordinates. Otherwise, primary is used as the REBOUND primary. In the latter case, mark the primary body of the system with primary=self. | None | self |
| mass | [kg] | None | 1.0 * m_sun |
| radius | [m] | None | 1.0 * r_sun |
| startposition | [m], [m], [m] If the state vector (start position and velocity) is provided, Keplerian orbital parameters do not need to be provided. | None | 1 * au, 1 * au, 1 * au |
| velocity | [m/s], [m/s], [m/s] If the state vector (start position and velocity) is provided, Keplerian orbital parameters do not need to be provided. | None | 3.21e4, 2e3, 1e2 |
| rv_offset | [m/s] Constant shift added to measured RV values to correct for a zero-point difference between the instrument or model and the star’s true line-of-sight velocity. rv_rel = rv_obs + rv_offset | None | 1234.5 |
| rv_jitter | [m/s] Standard deviation of the stellar jitter term, i.e. the typical size of extra RV scatter not caused by planets. | None | 60.5 |
| luminosity | [W] | 0.0 | 1.0 * l_sun |
| limb_darkening_parameter_type | limb_darkening_parameter_type = a  # q (Kipping parameters q1, q2), u (quadratic law parameters u1, u2), or a (polynomial coefficients a1, a2; do not provide a0). | None | a |
| limb_darkening_1 | Limb-darkening coefficient 1. | None | 0.9 |
| limb_darkening_2 | Limb-darkening coefficient 2. | None | 0.2 |
| e | [1] Eccentricity. | None | 0.045 |
| i | [deg] Inclination. 90°: the orbit is viewed edge-on. >90°: the planet moves below and in front of the star, as well as above and behind the star in the edge-on view. | None | 89.6 |
| P | [s] Orbital period. Provide P or a. | None | 41.123 * day |
| a | [m] Semi-major axis. Provide P or a. | None | 0.1 *  au |
| Omega | [deg] Ω: longitude of ascending node. Specify two parameters out of Omega, omega, and pomega. | None | 5 |
| omega | [deg] ω: argument of periapsis/pericenter/periastron. Specify two parameters out of Omega, omega, and pomega. | None | 75 |
| pomega | [deg] ϖ: longitude of periapsis. Specify two parameters out of Omega, omega, and pomega. | None | 80 |
| L | [deg] Mean longitude. Sometimes called lambda. Specify one parameter out of L, ma, ea, nu, and T. | None | 10 |
| ma | [deg] Mean anomaly. Specify one parameter out of L, ma, ea, nu, and T. | None | 10 |
| ea | [deg] Eccentric anomaly. Specify one parameter out of L, ma, ea, nu, and T. | None | 10 |
| nu | [deg] True anomaly. Specify one parameter out of L, ma, ea, nu, and T. | None | 10 |
| T | [s] Time of periapsis passage. Sometimes called t_omega. The absolute time of periapsis passage is start_date - T. Specify one parameter out of L, ma, ea, nu, and T. | None | 12345 |
