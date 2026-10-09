## How it works

The only thing you have to do in Python is to tell _CurveSimulator_ which 
configuration file to use.  

Everything _CurveSimulator_ does is controlled by this configuration file.

For your own configuration file, use one of the configuration files from the 
[Examples](Examples) as a starting point.    
Then have a look at all existing parameters 
in [all_params.ini](Input/all_params.ini) and perhaps copy and paste some 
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
This section defines where simulation outputs are saved, what metadata is 
included, and how detailed the generated results should be. 

### Simulation
This section defines what action to perform and configures the numerical 
simulation itself, including the simulation mode, time span, time step, and 
optional simulated flux output. 

### Fitting
This section configures parameter fitting, including least-squares and MCMC 
optimization, input data, and fitting weights. 

### Video
This section controls location, length and quality of the generated video.

### VideoScale
This section governs the dimensions of objects within the animation, 
balancing realism with visual clarity.

Due to the vast size difference between stars and planets, depicting them 
to scale in a single animation is often impractical. _CurveSimulator_ offers 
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
This section controls which plots are shown in the video and their 
appearance, including titles, dimensions, axis limits, and marker sizes. 

### Celestial Body Sections

All other sections define physical bodies in the simulation. The 
section names define the names of the bodies.

The first body in the configuration file is considered to be the primary star of 
the system. No orbit parameters are needed for this body. 

Some [Kepler orbit parameters](Orbital-Elements) can be derived from others.    
For each celestial body, the provided orbit parameters may be a different 
subset of the possible parameters.         
Future feature: Instead of Kepler parameters you can also just provide a state 
vector.   

## Parameters

This is an overview of all available parameters for the configuration of 
_CurveSimulator_ runs.   

In some web browsers you may have to scroll to the right in order to see the 
rightmost column `Example Value`.

All parameters with their explanatory comments can also be viewed in
[this text file](Input/all_params.ini).

| Section / Parameter           | Comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Default Value                                                                                                                                                                                                                               | Example Value                                                                                                                                                                                                                               |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **[Astronomical Constants]** | Do not remove any parameters from this section! You may use the constants defined in this section in all subsequent sections, e.g. "scope_left = 1.9 * au". | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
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
| day | [s]   One day in seconds | 60 * 60 * 24 | 60 * 60 * 24 |
| year | [s]   Julian year | 60 * 60 * 24 * 365.25 | 60 * 60 * 24 * 365.25 |
| rad2deg | Conversion factor: radians to degrees (180 / π) | 57.29577951308232 | 57.29577951308232 |
|  |  |  |  |
| **[Results]** |   | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| results_directory | Results are saved in the next available numbered subdirectory. | . | ../results/mcmc |
| comment | Optional comment for use via the Python API e.g. as the title of result plots. | No comment | TESS Sectors 21 - 98 |
| verbose | If False, only error messages are printed to the console. Useful when running MCMC. | False | True |
| print_initial_body_states | Print the initial state of all bodies at epoch and sim_start to the console, then exit the program. This is useful, for example, when planning a video with offsets. | False | True |
| transit_precision | [s] Simulated TT, T1, etc. are calculated to this precision. | 1 | 1 |
| max_interval_extensions | Integer: In unstable systems or when using a very large dt, the search for a Transit Time (TT) may have to be extended. If no TT is found within max_interval_extensions * dt of the expected transit interval, the search for that particular TT is aborted. | 10 | 5 |
| flux_data_directory | Downloaded and processed flux data are saved to this directory. | . | ../data/fluxdata |
| tt_padding | In flux dataplots for single transits, the time axis ranges from tt - tt_padding to tt + tt_padding. | 0.3 | 0.3 |
| bins | Integer(s): Number of bins in mcmc histograms. Multiple values may be specified, separated by commas. Then a histogram will be generated for every bin value. | 60 | 30, 200 |
| flux_plots_top | Upper y-axis limit for normalized flux plots. | 1.015 | 1.01 |
| flux_plots_bottom | Lower y-axis limit for normalized flux plots. | 0.97 | 0.975 |
| unit | Dictionary: Specify the display unit for each parameter in result plots. | {"mass": "m_jup", "radius": "r_jup", "e": "1", "i": "deg", "P": "d", "a": "AU", "Omega": "deg", "omega": "deg", "pomega": "deg", "L": "deg", "ma": "deg", "ea": "deg", "nu": "deg", "T": "s", "rv_offset": "m/s", "rv_jitter": "m/s"} | {"mass": "m_jup", "radius": "r_jup", "e": "1", "i": "deg", "P": "d", "a": "AU", "Omega": "deg", "omega": "deg", "pomega": "deg", "L": "deg", "ma": "deg", "ea": "deg", "nu": "deg", "T": "s", "rv_offset": "m/s", "rv_jitter": "m/s"} |
| scale | Dictionary: Conversion factors applied to each parameter so that values are displayed in the units specified in parameter unit. | {"mass": 1/m_jup, "radius": 1/r_jup, "e": 1, "i": rad2deg, "P": 1/day, "a": 1/au, "Omega": rad2deg, "omega": rad2deg, "pomega": rad2deg, "L": rad2deg, "ma": rad2deg, "ea": rad2deg, "nu": rad2deg, "T": 1, "rv_offset": 1, "rv_jitter": 1} | {"mass": 1/m_jup, "radius": 1/r_jup, "e": 1, "i": rad2deg, "P": 1/day, "a": 1/au, "Omega": rad2deg, "omega": rad2deg, "pomega": rad2deg, "L": rad2deg, "ma": rad2deg, "ea": rad2deg, "nu": rad2deg, "T": 1, "rv_offset": 1, "rv_jitter": 1} |
| free_parameters | Integer: Relevant in single runs only. Used to calculate the correct p-values. | None | 15 |
|  |  |  |  |
| **[Simulation]** |   | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| action | Allowed values: mcmc (MCMC fit), lmfit (least-squares fit), single_run (run one simulation), guifit (upcoming feature), results_only (upcoming feature, read existing results and generate reports) | None | single_run |
| integrator | REBOUND parameter. CurveSimulator uses WHFAST for single star systems, otherwise IAS15. You can overrule this by specifying this parameter. | None | ias15 |
| jacobi_masses | REBOUND parameter. See https://rebound.hanno-rein.de/ipython_examples/OrbitalElements/ . | True | False |
| rebound_warnings | When False, most rebound warnings will be suppressed. | True | False |
| dt | [s] Time step between simulation iterations. Use a larger value to improve MCMC performance. Use a smaller value for video generation or when accurate transit times are required. | 1000 | 5000 |
| epoch | [days] Start date of the simulation, typically expressed as a Barycentric Julian Date (TDB). | 0.0 | 2460000.12 |
| sim_start | [days] Start time of the interval for which simulation data are calculated. | None | 2460073.4 |
| sim_end | [days] End time of the interval for which simulation data are calculated. | None | 2460073.8 |
| sim_flux_err | Gaussian white noise with standard deviation sim_flux_err is added to the simulated flux. (Only when parameter flux_file is not specified.) | 0.0 | 0.004 |
| sim_flux_file | If specified, the simulated flux with constant dt is saved to this CSV file into the <results_directory>. Has columns time, flux, and flux_err. Filename only (contains no path). | None | sim001.csv |
| computed_flux_file | If specified, the computed flux is saved to this CSV file into the <results_directory>. Has columns time, flux, and flux_err. Column time is identical in sim_flux_file and computed_flux_file. Filename only (contains no path). | None | com001.csv |
| rv_body_name | Name of the relevant star for radial velocity measurements. There can be max one RV body. | None | TOI4504 |
|  |  |  |  |
| **[Fitting]** |   | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| lmfit_method | LMfit parameter specifying the optimization algorithm. Try powell, nelder, or differential_evolution. See https://lmfit.github.io/lmfit-py/fitting.html . | powell | nelder |
| ls_chunk_size | Integer: Number of least square runs before process queue gets emptied and multiprocessing restarts. | 1000 | 1000 |
| ls_steps | Integer: Total number of least square runs. Simply use a huge number and stop the program when the results are stable. | 1000000 | 10000 |
| ls_thresholds | [days]*5 Defines categories for fit quality. Controls in which color LMfit results get printed into the console depending on the mean residual in days. From worst to best: White, red, yellow, green, cyan, magenta. | 1.0, 0.1, 0.01, 0.001, 0.0001 | 0.2, 0.1, 0.05, 0.025, 0.00125 |
| mcmc_multi_processing | Enable multiprocessing for significantly faster MCMC execution. Disable only for debugging MCMC. | True | True |
| backend | Filename of the emcee checkpoint file. Should end with ".h5". Useful e.g. after a computer crash or power failure. No backup is generated if parameter is None. | None | backend.h5 |
| load_backend | Resume MCMC from the existing emcee checkpoint instead of starting from scratch. | False | True |
| walkers | Integer: Number of MCMC walkers. | 32 | 250 |
| steps | Integer: Number of MCMC steps after the burn-in phase. Simply use a huge number and stop the program when the results are stable. | 1000000 | 1e8 |
| moves | emcee parameter. See https://emcee.readthedocs.io/en/stable/user/moves/ . | (emcee.moves.StretchMove(a=2.0)) | (emcee.moves.StretchMove(), 0.6), (emcee.moves.DEMove(), 0.4) |
| burn_in | Integer: Number of initial MCMC samples discarded as burn-in. Must be positive. | 1000 | 2000 |
| chunk_size | Integer: Results are generated and saved every chunk_size steps after burn-in. | 500 | 1000 |
| thin_samples | Integer: Retain every <thin_samples>-th sample from the MCMC chain to reduce autocorrelation and output size. | 1 | 50 |
| flux_file | Flux measurement file. Must contain the columns "time" (days), "flux" (normalized flux), and "flux_err" (normalized standard deviation). Must also contain column "sector" if free_sector_params_file is not None. | None | ../flux/sector95.csv |
| sector_params_file | File with fitting parameters for flux offset and jitter per sector. Must contain the columns "sector", "offset", "offset_low", "offset_up", "offset_spread", "jitter", "jitter_low", "jitter_up", "jitter_spread". | None | sector_params.csv |
| sector_params_fit | True: sector parameters are treated as fitting parameters. False: sector parameters are treated as fixed. | False | True |
| tt_file | Measured transit times. Must contain a column named "tt" with transit midpoints (additional columns are allowed). | None | ../data/TOI-4504/tt.csv |
| eclipsers_names | Only primary transits of these bodies are considered when fitting transit times or when calculating transit parameters. Separate body names with commas. | None | TOI4504c, TOI4504d |
| eclipsees_names | Only transits across these bodies are considered when fitting transit times or when calculating transit parameters. Separate body names with commas. Eclipsees must have luminosity and limb darkening. | None | TOI4504 |
| rv_file | Radial velocity measurements. Expected columns are time, rv and rv_err. | None | ../data/TOI-4504/rv.csv |
|  |  |  |  |
| **[Video]** |   | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| video_file | The generated video is saved to this file into the <results_directory>. Comment out this parameter to disable video generation. Filename only (contains no path). | None | First_Transit.mp4 |
| frames | Integer: Number of video frames. Increasing this value increases both rendering time and animation length. | 250 | 80 |
| fps | Integer: Frames per second. Set to 25 or higher for good quality. Higher values make the animation play faster and shorten its duration. | 25 | 30 |
| clockwise | When viewed from above, do the bodies orbit their primary clockwise? (The x‑coordinates in video plots swap sign if clockwise is false.) | False | True |
|  |  |  |  |
| **[VideoScale]** | Controls the visual scale of objects in the animation. | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| offset_x_left | [m] The left plot is centered on (offset_x_left, offset_y_left). A higher offset moves bodies to the left. | 0 | 0.2 * au |
| offset_y_left | [m] The left plot is centered on (offset_x_left, offset_y_left). A higher offset moves bodies down. | 0 | 0.2 * au |
| scope_left | [m] The left plot displays the region [-scope_left + offset, scope_left + offset] in x and y direction. | au | 0.3 * au |
| scale_bar_length_left | [m] Real-world length represented by the scale bar in the left plot. | au | 0.1 * au |
| star_scale_left | If autoscaling is disabled, star radii are multiplied by this factor in the left view. | 1.0 | 1.5 |
| planet_scale_left | If autoscaling is disabled, planet radii are multiplied by this factor in the left view. | 1.0 | 6.0 |
| offset_x_right | [m] The right plot is centered on (offset_x_right, offset_y_right). A higher offset moves bodies to the left. | 0 | 0.2 * au |
| offset_y_right | [m] The right plot is centered on (offset_x_right, offset_y_right). A higher offset moves bodies down. | 0 | 0.2 * au |
| scope_right | [m] The right plot displays the region [-scope_right + offset, scope_right + offset] in x and y direction. | au | 0.015 * au |
| scale_bar_length_right | [m] Real-world length represented by the scale bar in the right plot. | au | 0.01 * au |
| star_scale_right | If autoscaling is disabled, star radii are multiplied by this factor in the right view. | 1.0 | 1.0 |
| planet_scale_right | If autoscaling is disabled, planet radii are multiplied by this factor in the right view. | 1.0 | 1.0 |
| autoscaling | Allowed values: True, False | True | False |
| min_radius | [%] If autoscaling is enabled, the smallest celestial body has this radius relative to the plot size. Radius = 100 would fill the entire plot. | 0.4 | 0.4 |
| max_radius | [%] If autoscaling is enabled, the largest celestial body has this radius relative to the plot size. Radius = 100 would fill the entire plot. If necessary, scaling is performed logarithmically instead of linearly. | 2.0 | 2.0 |
|  |  |  |  |
| **[VideoPlot]** |   | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| video_background_color | Specify all colors in this configuration file as RGB tuples e.g. 0.5, 0.2, 0.9 or as strings (e.g. white.) | xkcd:black | blue |
| video_text_color | Color of all texts apart from main title. Also color of all tics and scale bars. | xkcd:light gray | white |
| separator_line_color | Color of vertical separator line between left plot and right plot. | xkcd:medium gray | white |
| scale_bar_fontsize | Size of text of the scale bars. | 8 | 10 |
| scale_bar_end_x | x position of the right end of the scale bars | 0.95 | 0.8 |
| show_left_plot | Show the star system viewed from above (upper-left plot)? | True | True |
| show_right_plot | Show the star system viewed from Earth (upper-right plot)? | True | True |
| show_upper_curve | Show the light curve plot (flux)? | True | False |
| show_lower_curve | Show the radial velocity plot? | False | False |
| main_title | Main title of the plot. | Main Title | 1st transit of TOI 4504d |
| main_title_color | Color of the main title on top of the video. | xkcd:white | white |
| main_title_fontsize | Fontsize of the main title on top of the video. | 14 | 16 |
| left_title | Title of the left plot. | View from above | View from above |
| left_title_fontsize | Fontsize of the title of the left plot (view from above) of the video. | 10 | 11 |
| left_title_y_coord | Vertical position of the title of the left plot (view from above) of the video. 0 is bottom. 1 is top. | 0.9 | 0.9 |
| show_left_scale_bar | Show the scalebar of the left plot? | True | False |
| right_title | Title of the right plot. | View from Earth | View from Earth |
| right_title_fontsize | Fontsize of the title of the right plot (view from above) of the video. | 10 | 11 |
| right_title_y_coord | Vertical position of the title of the right plot (view from above) of the video. 0 is bottom. 1 is top. | 0.9 | 0.9 |
| show_right_scale_bar | Show the scalebar of the right plot? | True | False |
| dot_height | Height of the moving dot in the curve plots relative to the y-axis height. | 0.077 | 1/17 |
| dot_width | Width of the moving dot in the curve plots relative to the y-axis height. | 0.005 | 1/290 |
| x_ticks_fontsize | Fontsize of the ticks (numbers) at the common time-axis/x-axis of both curve plots. | 8 | 10 |
| x_label | Label at the common time-axis/x-axis of both curve plots. | BJD (TDB) | BJD |
| x_label_fontsize | Fontsize of the label at the common time-axis/x-axis of both curve plots. | 8 | 10 |
| x_label_x_coord | Horizontal position of the label at the common time-axis/x-axis of both curve plots. 0 ist left. 1 is right. | 0.97 | 0.97 |
| x_label_y_coord | Vertical position of the label at the common time-axis/x-axis of both curve plots. 0 ist bottom. 1 is top. | -0.06 | -0.06 |
| upper_curve_color | Color of the curve in the upper curve plot. | xkcd:white | white |
| upper_curve_y_label | Label at the y-axis of the upper curve plot. | Relative Flux | Flux |
| upper_curve_y_label_fontsize | Fontsize of the label at the y-axis of the upper curve plot. | 8 | 10 |
| upper_curve_y_tick_fontsize | Fontsize of the ticks at the y-axis of the upper curve plot. | 8 | 10 |
| upper_curve_dot_color | Color of the moving dot in the upper curve plot. | xkcd:bright red | red |
| lower_curve_color | Color of the curve in the lower curve plot. | xkcd:white | white |
| lower_curve_y_label | Label at the y-axis of the lower curve plot. | Radial Velocity [m/s] | RV [m/s] |
| lower_curve_y_label_fontsize | Fontsize of the label at the y-axis of the lower curve plot. | 8 | 10 |
| lower_curve_y_tick_fontsize | Fontsize of the ticks at the y-axis of the lower curve plot. | 8 | 10 |
| lower_curve_dot_color | Color of the moving dot in the lower curve plot. | xkcd:green apple | green |
| figure_width | Integer: Width of the figure containing all plots and animations. Adjust this parameter only if the plots in the video do not fit on your screen. | 16 | 16 |
| figure_height | Integer: Height of the figure containing all plots and animations. Adjust this parameter only if the plots in the video do not fit on your screen. | 8 | 8 |
| xlim | Left and right views show x-values between -xlim and +xlim. Adjust this parameter only if the plots in the video do not fit on your screen. | 1.25 | 1.25 |
| ylim | Left and right views show y-values between -ylim and +ylim. Adjust this parameter only if the plots in the video do not fit on your screen. | 1.0 | 1.0 |
|  |  |  |  |
| **[All Body Parameters]** | All subsequent sections define celestial bodies in the simulation. Section names define the body names. REBOUND supports only plain ASCII characters in body names. When Jacobi coordinates are used, bodies must be ordered from the inside out (e.g., star, inner planet, outer planet). This section is intended solely as a reference example. It specifies every supported parameter, although many of them are mutually exclusive or redundant, and therefore should not be used as an actual body definition. | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 | 🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨 |
| file | Upcoming feature: Load all body parameters from this file. If file is not None, all other parameters in this section are ignored. | None | TOI4504c.bdy |
| color | [1]*3 RGB values used in the animation. All three values must be between 0 and 1. | None | 0.99, 0.99, 0.11 |
| image_file_left | Experimental: Use this image to represent the body in videos instead of the default circle. Image dimensions may not match the body size. | None | star_large.png |
| image_file_right | Experimental: Use this image to represent the body in videos instead of the default circle. Image dimensions may not match the body size. | None | star_small.png |
| body_type | star or planet | None | star |
| primary | If None for all bodies, orbital parameters are interpreted as Jacobi coordinates. Otherwise, primary is used as the REBOUND primary. In the latter case, mark the primary body of the system with primary=self. | None | self |
| mass | [kg] | None | 1.0 * m_sun |
| radius | [m] | None | 1.0 * r_sun |
| startposition | Future feature: [m], [m], [m] If the state vector (start position and velocity) is provided, Keplerian orbital parameters do not need to be provided. | None | 1 * au, 1 * au, 1 * au |
| velocity | Future feature: [m/s], [m/s], [m/s] If the state vector (start position and velocity) is provided, Keplerian orbital parameters do not need to be provided. | None | 3.21e4, 2e3, 1e2 |
| rv_offset | [m/s] Constant shift added to measured RV values to correct for a zero-point difference between the instrument or model and the star’s true line-of-sight velocity. rv_rel = rv_obs + rv_offset | None | 1234.5 |
| rv_jitter | [m/s] Standard deviation of the stellar jitter term, i.e. the typical size of extra RV scatter not caused by planets. | None | 60.5 |
| luminosity | [W] | 0.0 | 1.0 * l_sun |
| limb_darkening_parameter_type | q (Kipping parameters q1, q2), u (quadratic law parameters u1, u2), or a (polynomial coefficients a1, a2; do not provide a0). | None | a |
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
