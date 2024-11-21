# How to use curvesimulator in your Python code

## Short version

```python
from curvesimulator.curvesim import curvesim
curvesim("MyConfigFileName.ini")
```
Yes, that's it. Everything else you configure in the config file.
This script will read the config file, simulate the motion of the bodies specified in the config file and produce a video of this.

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

Printing out parameters, bodies and lightcurve gives you just some basic information. Use a debugger to see what data is available in these objects.
