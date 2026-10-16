#### MCMC seems to behave erratically and cannot find a good best fit.

- Instead of fitting flux observations with mcmc from the start, 
  - first use transit times observations instead and fit them with lmfit,
  - then fit transit times observations  with mcmc.
  - Start with very few or even just one fitting parameter.
  - This should provide you with good start values of many parameters for 
    fitting flux with mcmc.
- If you already know good fitting values for the 
  [fitting parameters](Fitting-Parameters): 
  - Use them as initial values (1st value of the parameter in the configuration file).
  - Add according normal priors (5th and 6th values).
  - Make the spread very small (4th value).
  - If necessary, make the bounds on the allowed values very tight (2nd and 3rd values).
- Keep the radial velocity offset and jitter fixed instead of treating them as fitting parameters.
- Disable fitting for the flux offset and jitter per sector (configuration parameter `sector_params_fit`).
- Disable the conversion of eccentricity and omega to u and v (configuration parameter `convert_e_omega_2_u_v`).

#### CurveSimulator stopped with a runtime error.

- Upgrade to the newest version of CurveSimulator.
- If that did not help, please send me 
  - all your input files
    - configuration file
    - observations (flux, rv, transit times)
    - sector parameters
  - all output files that were generated in this run
  - the console output of this run including the error message   

   
I will get back to you!