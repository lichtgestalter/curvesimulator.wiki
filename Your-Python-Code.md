## Using CurveSimulator in Your Python Code

### Quick Start

```python
from curvesimulator import curvesim
curvesim("MyFirstConfigFile.ini")
```
This script:
* Reads the configuration file
* Simulates the motions of celestial bodies
* Generates a [video](Video) displaying the moving bodies and the resulting 
  light curve
* Saves transit events and other [results](Results) in a JSON file
 
The specific behavior of the program is defined in the [configuration file]
([Config File and Parameters]).

### Advanced Usage
For more detailed analysis of simulation results, use the following code:

```python
from curvesimulator import curvesim
parameters, bodies, results, lightcurve = curvesim("MyFirstConfigFile.ini")
print(parameters)
print(bodies)
print(results)
print(lightcurve)
```
_parameters_ contains configuration settings (excluding celestial body 
parameters).

_bodies_ holds celestial body parameters from the configuration file and 
calculated attributes. The _bodies[n].positions_ attribute stores all 3D  
positions calculated during the simulation for each body (where n is the  
zero-based index of the body).

_results_ contains all program parameters, star system parameters and 
transit data (transit times, impact parameters, ...). The content of 
_results_ will be stored in the results file, which is specified in the 
configuration file.

_lightcurve.array_ contains all brightness values calculated during the 
simulation.

Printing these objects provides just basic information. For a comprehensive 
view of the available data, use a debugger to inspect the objects in detail 
and use the saved results file.

