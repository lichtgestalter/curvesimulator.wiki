# How to use curvesimulator in your Python code

## Short version

```python
from curvesimulator.curvesim import curvesim
curvesim("MyConfigFileName.ini")
```
This script 
* reads the config file
* simulates the motions of the bodies
* produces a [video](https://github.com/lichtgestalter/curvesimulator/wiki/Video) of the moving bodies and the resulting lightcurve

Everything else you configure in the [config file](https://github.com/lichtgestalter/curvesimulator/wiki/Config-file).

## Long version

If you not just want to produce a video but are also interested in some of the simulation results, use this code:
```python
from curvesimulator import curvesim
parameters, bodies, lightcurve = curvesim(config_file="../configurations/SolarSystem.ini")
print(parameters)
print(bodies)
print(lightcurve)
```
_parameters_ contains the parameters from the config file, but also some parameters derived from that.

_bodies_ 

_lightcurve_

Printing out parameters, bodies and lightcurve gives you just some basic information. Use a debugger to see exactly what data is available in these objects.
