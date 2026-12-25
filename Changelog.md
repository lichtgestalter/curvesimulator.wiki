# CHANGELOG

### 0.2.15  Text "lichtgestalter/CurveSimulator" added to video.
* Debugging-Code (especially for state vector calculation) moved to backup 
files in folder "debug".
### 0.2.16  Lightcurve in video now contains all data.
### 0.2.17  Calculates for each body how many video frames are needed to complete one orbit.
### 0.2.18  Using Kepler's Third Law, calculates Period P from semi-major axis a and vice versa.
### 0.2.19  Calculates the initial velocity of the primary body based on the principles of
* conservation of momentum and the center of mass motion.
### 0.2.20  Correct handling of secondary stars
### 0.2.21  Configfile errorproofing
### 0.2.22.1  Example videos (RELEASE)
* TIC470710327 (with hacked velocity correction)
* TOI-4504 / TIC349972412 (1 star, 2 transiting planets, 1 non-transiting planet)
### 0.3.0   Limb darkening alternative models/parameters
### 0.3.1   Check if ffmpeg is available
### 0.3.2   Parameter output to JSON-File (RELEASE)
* b (Transit Impact parameter): minimum projected separation at the time of transit, in stellar radii
    Bug Gefahr: der relative Radius bezieht sich auf den verdeckten Koerper? Das waere bei sekundaeren Eclipses wohl unerwuenscht
* Transit times:
    * T1, T2, TT, T3, T4, T14
    * TT (Time of Transit): The time of minimum projected separation between the star and planet, as seen by the observer
  * T12 (Ingress) is the period when an exoplanet begins to cross in front of its host star. It consists of two parts:
      * T1 Exterior ingress (first contact): The moment when the planet's disk first touches the edge of the star's disk.
      * T2 Interior ingress (second contact): The point at which the entire planet has moved onto the stellar disk.
  * T23 is called full transit
  * T34 (Egress) is the period when an exoplanet exits its transit across the star. It also has two parts:
      * T3 Interior egress (third contact): The moment when the planet's disk touches the opposite edge of the star's disk as it begins to exit.
      * T4 Exterior egress (fourth contact): The point at which the planet has completely moved off the star's disk, concluding the transit.
  * T14 is called total transit
  * The accuracy of all transit times depends on the parameter dt, the real time difference between simulation iterations.
  * By contrast the timestamps and luminosity values of the lightcurve minima have been slightly adjusted using quadratic interpolation.
### 0.3.3   Improved orbit simulation using Verlet integration. Orbits are now numerically stable.
### 0.3.4   Result files will no longer be overwritten. Instead, a new file with a running number will be created.
### 0.3.5   Result file usage examples (result_evaluation.py)
### 0.3.6   Postponed! state_vector_to_keplerian_elements
### 0.3.7   Result output enhancements
* Angles are now stored in the result file not only in radians but also in degrees.
* Comment-Field in Config-File -> Result file, plots
* Depth of each transit added to result file
* TOI-4504 Research
    * Save plots
    * Sensitivity analysis:  What happens wenn parameters are changed + or - 3 standard deviations?
        * Checked for mass, e, i, P of planets c and d.
        * Checked for Omega and omega of planet c.
        * Result:
            * For some changes of Omega (e.g. +3 or +6 standard deviations) the decline
            * of planet c's transit durations is significantly delayed.
            * In each scenario, planets c and d have alternately longer phases with transits.
     * Manually extracted transit parameters (T1, T2, TT, T3, T4, depth) with high accuracy from TESS data.
### 0.3.8 Artificial Star System
* Under which circumstances are planets alternately transiting?
    * Larger and closer second planets with different inclinations change the inclination of the first planet faster.
    * The effect changes somewhat smoothly with changing with increasing mass and decreasing distance of the second planet.
    * This supports the thesis that the alternately transiting behaviour is real and not just an artefact.
### 0.3.9 Result output enhancements
* More flexible result evaluation
### 0.4.0 Constant energy check
* Added function energy() to check if the total energy in the star system stays constant as it should.
* Results:
    * Precision: Error remains below ±2×10⁻⁷ relative to the mean (1 part in 5 million).
    * Periodicity of error: Repeats about every 5,500 iterations (Δt=600 s per iteration) in TOI-4504
    * This indicates a highly stable system with minimal energy drift over time.
### 0.4.1 Fit simulation to d-Transits
* Planet d's mean anomaly adjusted in the config file until d's transit at 2460736.63 happens at the right time.
* But then the transit before was a whole day off (2460696.46 iso 2460695.53).
* * -> postponed
### 0.4.2 Trying out Rebound and other software
* N-Body programs:
    * Exostriker: does not run correctly on Windows (had to rename python.exe, still had problems)
    * Rebound: Excellent package. I consider using Rebound internally in Curvesim, replacing some of my own functions.
* Programs for estimating planet system parameters:
    * Juliet: Project inactive?
    * exoplanet: Project inactive?
    * Exofast? Seems professionell. Doubtful if it works on Windows .
### 0.4.3 Fitting TOI-4504 (RELEASE)
### 0.5 Partial Rebound integration
* CurveSimulator now uses Rebound for integration and for calculating results (T1, T2, TT, T3, T4, depth, impact).
### 0.5.2
* Searched with BoxLeastSquared after transits. Confirmed TOI4504b- and c-transits. No evidence for d-transits in sectors 1 - 69 :(
### 0.5.3 MCMC
* Function corresponding_flux() converts TESS-data into data corresponding to a simulated lightcurve.
* Added cs_flux_data.py to CurveSimulator
* First rudimentary integration of emcee (MCMC library) with just one Parameter (Planet-b Period).
* Introduced silent mode (so Curvesimulator does not write into the console during MCMC)
### 0.5.4 Flexible dt and intervals
* Now intervals can be defined, inside of which body positions and flux is recorded.
* Outside of these intervals the integration is calculated with a (potentially very large) default dt.
* This speeds the integration up significantly.
* dt can be set to different values in each time interval.
### 0.5.5   MCMC integration, part 2
* MCMC can now change every parameter of every body (if it shall be fitted)
* CurveSimulator can now save a simulated lightcurve plus white noise as a csv-file.
* This file can be used as "measured" data to check if mcmc can generate meaningful results in this configuration.
* MCMC results and plots are now saved.
### 0.5.6 Fitting TOI-4504
* MCMC uses multiprocessing now.
* Input and output of rebound (body orbit parameters) are now Jacobian iso 
  Cartesian!
### 0.5.7 Automated Flux Data Download
* action get_flux downloads observed flux according to tt_file
### 0.5.8 TOI-4504 Videos
* New option clockwise in section Video (seen from above, do the bodies rotate 
clockwise around their primary body?)
* New options show_left_plot, show_right_plot, show_lc_plot and show_rv_plot 
in section Video.
### 0.5.9 Jacobi Masses
* rebound is now called with the option jacobimasses=True in order to ensure 
compatibility with Exostriker, FastTTV and for example Almenera's use of 
rebound.
### 0.6.0 Preparing new release (RELEASE)
* if bodies have parameter `primary` then Rebound considers orbit parameters 
  to be astrocentric, otherwise Jacobian 
* Parameter rv_body is now only mandatory in config file when it is actually 
  used.
* new parameters rv_offset and rv_jitter for stars
* robust check for required columns when reading RV/TT/Flux-Data from files.
### 0.6.1 Preparing new release (RELEASE)
### 0.6.2 Sector Parameters + New Config Parameters
* sector_params_file: offset and jitter per sector as additional fitting 
  parameters
* sector params can also be used in a single run and as fixed params while 
  fitting other parameters
* renamed simulation's start/end to epoch, sim_start, sim_end
* sim_start and sim_end are single values now (were lists before)
* new parameter ls_thresholds: User can control how small TT residuals need 
  to be under LMfit for the console print to change to the next better 
  colorcoded category.
### 0.6.2.1 Minor bugfixes and improvements
* lightcurve has now its own x-axis even when rv-plot is not shown 
* replaced deprecated total_iterations with iterations
* new parameter rebound_warnings
* Copy a backup of the config file into the result directory
* Check if mandatory parameters are present in the configuration file
* Inclination is now reported for every transit
* free_parameters is now an optional parameter for single runs (for p-value 
  calculation)
* Prevented redundant tt residual plot
* null and NaN values removed from JSON results
### 0.6.3 Derived Parameters (RELEASE)
* Just a first little test. Tag `# derivedparams`
### 0.6.3.1 Package compatibilities (RELEASE)
* works now with all numpy versions (np.trapezoid vs. np.trapz)
* insists now on rebound version >= 5.1.1
* removed cs_flux_data from package because that makes CurveSimulator 
  independent from lightkurve and astropy
### 0.6.4 File Paths
* Bugfix mcmc backend
* Parameters result_file, video_file, sim_flux_file are now supposed to be 
  just filenames. Files are stored in result_directory.
### 0.6.4.1 Package Administration (RELEASE)
* Now based on pyproject.toml instead of setup.py
### 0.6.5 Normal Priors
* Now you can specify fitting parameters with 6 instead of 4 paramers where 
  the 5th is the prior mean and the 6th the prior standard deviation.
* Bugfix: Rounding error of number at scalebars in video plots
* Rebound integrator can now be overruled by configuration parameter 
  integrator
* Renamed lightcurve and rv plots to upper and lower plot. In the future, 
  these plots will be able to show other measures than flux and rv.
### 0.6.6 VideoPlot: more parameters (RELEASE)
* In videos, every color, fontsize, label position and more can now be 
  controlled via the configuration file.
### 0.6.7.1 Observations (RELEASE)
* All observations and their corresponding computed values are now 
  collected in a single object and made accessible through the Python API 
  via the `observations` attribute.
### 0.6.7.3 Nicer Plots
* Plots with one figure per fitting parameter now have a reasonable layout 
  for very few and very many fitting parameters too. (Histograms, traces, 
  autocorrelation.)
### 0.6.7.4 Video: x,y offset
* New configuration parameters: Offset in x and y direction for both 
  animations. Offset = 0 : The system's center of mass is in the center of 
  the plot.
### 0.6.7.5 Robust Configuration (RELEASE)
* Additional plausibility checks for most configuration parameters.
### 0.6.7.6 WASP-94 (RELEASE)
* New parameter print_initial_body_states 
* Added videos of WASP-94
### 0.6.7.7 e, omega to u, v conversion
* Fitting parameters u, v instead of e, omega:
  u = sqrt(e)*sin(omega) and v = sqrt(e)*cos(omega)
* Added plot with reduced chi^2 development during fitting.
### 0.6.7.8 Result control (RELEASE)
* Now you can control with result_control.txt which results will be 
  generated while fitting.
* Console output is now being saved in console.txt
### 0.6.7.9 Separate result/fitting time
* Performance metrics in result_mcmc.json now show time for result 
  generation and time for fitting separately. Steps/second is no longer 
  contaminated by result generation.
### 0.6.7.10 Individual units for each body
Overrule the units of section [Results] for a specific body for parameters 
mass, radius, P, a and T.
### 0.6.8 Integrating backwards (RELEASE)
Epoch may now lie before, within, or after the simulation interval. We 
recommend placing it at or slightly before sim_start.
### 0.6.9 Fitting Limb Darkening (RELEASE)
Limb darkening parameters can now be fitting parameters. Uses u1, u2 
(quadratic law) internally. Config file also accepts a1, a2 (polynomial) and 
q1, q2 (Kipping).
### 0.6.11 Redundant Body Parameters
Single run results include now all alternative body parameters. Example: If a, 
omega, ma were given in the config file, the results also include P, pomega, 
nu, L, T and ea.
### 0.6.13 State Vector (RELEASE)
Bodies can now be specified by their state vector (position and velocity) 
instead of their Kepler Parameters.
### 0.6.14 (RELEASE)
Prints version number into console
### 0.6.15 Plot/video quality
New configuration parameters for plots and videos: height, width, dpi.