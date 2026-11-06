# CurveSimulator

_CurveSimulator_ is a reliable n-body Python package for fast and 
  flexible orbital parameter determination (MCMC).   

It can also generate highly configurable videos for teaching, public outreach, 
and scientific insight.   

If _CurveSimulator_ could be useful for your next research project, feel 
free to [reach out to us](Contact-the-Developers). Let’s analyze your system 
together. Help shape the next version of CurveSimulator with your feedback!   

### Easy to use

Just run five lines of Python code that never need to change.   
Everything else is controlled through one user-friendly configuration file.   
The software is continuously developed and improved.   


### Fast and Robust Planetary System Parameter Estimation

_CurveSimulator_ determines orbital parameters of exoplanet systems using 
n-body simulations ([rebound package](https://rebound.hanno-rein.de/)).

Markov Chain Monte Carlo (MCMC) samplers build the parameter 
posteriors and obtain parameter uncertainties ([emcee package](https://emcee.readthedocs.io/en/stable/)).

_CurveSimulator_ can process different types of observations: Flux, 
transit times and radial velocity.

For fast preliminary results, run least-squares fits on 
observed transit times ([LMfit package](https://lmfit.github.io/lmfit-py/)).


#### Output
* JSON files contain best-fit parameters, per-transit parameters, fit 
  quality, fit diagnostics and much more.
* API: Interact directly with Python objects which contain all relevant 
  input and output.   
* Videos (see below)
* Plots, e.g. parameter histograms, observed vs. computed data, sampling 
  diagnostics. 


#### Performance Example
* The task: Fit 50 parameters using 20000 flux data points and integrate the 
  movements of 3 bodies over 7 years with a time step of 75000 seconds.
* 5000 iterations of 100 MCMC Walkers on an average Windows PC take 
  under 3 hours.
* That corresponds to 45 simulation runs per second.


### Videos of planetary systems

_CurveSimulator_ generates videos of the movements and eclipses of 
celestial bodies. The video can simultaneously display any combination of: 
* a view of the star system from above 
* a view from Earth (edge view) 
* an animated plot of the system's total luminosity over time (lightcurve) 
* an animated plot of the star's radial velocity over time     

Video generation is very fast: One minute playing time takes only seconds to 
generate.   
The videos are highly customizable and use very little disk space - only 0.5 
MB per minute of playing time.   
You can also directly integrate the videos into your PowerPoint presentation.

### Contact us! Involve us!

_CurveSimulator_ is continuously being developed and thrives on your feedback.    
We would be happy to hear from you.

* Do you need a helping hand getting _CurveSimulator_ up and running?
* Let us help you to get the best out of _CurveSimulator_!
* Let us know when you are using _CurveSimulator_ in your project!
* Do you have a suggestion for improvement?
* Do you have a request for a new feature?
* Have you found a bug?

We don’t necessarily want lots of users; we want happy users!    
So there’s a good chance that we’ll soon have a video call together if you 
want to. 

Please 
[click here](https://docs.google.com/forms/d/e/1FAIpQLSfjFyUesCHSrrERwh3ZeaG0uRqxMrtJIjsDE0Cul12uVj2Umw/viewform) 
to get in touch.    


### Getting started

Use the navigation panel on the right hand side 
or [click here](Getting-started).
