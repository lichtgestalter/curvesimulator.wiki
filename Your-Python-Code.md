This page shows how you can use CurveSimulator in your Python code

### Short version

```python
from curvesimulator import curvesim
curvesim("MyConfigFileName.ini")
```
The above script 
* reads the config file
* simulates the motions of the bodies
* produces a [video](https://github.com/lichtgestalter/curvesimulator/wiki/Video) of the moving bodies and the resulting lightcurve

Exactly what the program does, gets defined in the [config file](https://github.com/lichtgestalter/curvesimulator/wiki/Config-file).

### Long version

If you not just want to produce a video but are also interested in some of the simulation results, use this code:
```python
from curvesimulator import curvesim
parameters, bodies, lightcurve = curvesim(config_file="../configurations/SolarSystem.ini")
print(parameters)
print(bodies)
print(lightcurve)
```
_parameters_ contains the parameters (except those of the celestial bodies) from the config file, but also some parameters derived from that.

_bodies_ contains the parameters of the celestial bodies from the config file and a lot of parameters derived from that. It also contains in _bodies[n].positions_ all 3D positions of each body that were calculated during the simulation. (Where _n_ is the index of the body, starting with 0.)

_lightcurve.array_ contains every brightness value that has been calculated during the simulation.

Printing out _parameters_, _bodies_ and _lightcurve_ gives you just some basic information. Use a debugger to see exactly what data is available in these objects.
