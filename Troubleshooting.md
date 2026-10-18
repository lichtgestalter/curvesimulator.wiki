#### MCMC seems to behave erratically and cannot find a good best fit:

- Instead of fitting flux observations with MCMC from the start,
  - first use transit time observations instead and fit them with `lmfit`,
  - then fit transit time observations with MCMC.
  - Start with very few, or even just one, fitting parameter.
  - This should provide you with good start values for many parameters for fitting flux with MCMC.
- If you already know good fitting values for the [fitting parameters](Fitting-Parameters):
  - Use them as initial values (1st value of the parameter in the configuration file).
  - Add corresponding normal priors (5th and 6th values).
  - Make the initial spread very small (4th value).
  - If necessary, make the bounds on the allowed values very tight (2nd and 3rd values).
- Keep the radial velocity offset and jitter fixed instead of treating them as fitting parameters.
- Disable fitting for the flux offset and jitter per sector (configuration parameter `sector_params_fit`).
- Disable the conversion of eccentricity and omega to u and v (configuration parameter `convert_e_omega_2_u_v`).
- Use more walkers (configuration parameter `walkers`)
- Experiment with other emcee moves (configuration parameter `moves`)

#### CurveSimulator stopped with a runtime error:

- Upgrade to the newest version of CurveSimulator.
- If that did not help, please send me
  - all your input files:
    - configuration file
    - if applicable:
      - observations (flux, RV, transit times)
      - sector parameters
      - result_control.txt
  - all output files that were generated in this run
  - the console output of this run, including the error message

I will get back to you!


