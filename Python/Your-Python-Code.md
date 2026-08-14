## Using CurveSimulator in Your Own Python Code

### Quick Start

```python
from curvesimulator import CurveSimulator
CurveSimulator("MyConfigFile.ini")
```
The above script
* Reads the [configuration file]([Config-File-and-Parameters]),
  where the behavior of the program is defined and runs CurveSimulator 
  accordingly.
* In the configuration file you can specify 
  * which input (observations) CurveSimulator will use
  * what CurveSimulator does with this input
  * what output CurveSimulator generates
 
Especially under Windows it is safer to do exactly the same with these five 
lines of python code instead:

```python
from curvesimulator import CurveSimulator

def main():
    CurveSimulator(config_file="config1.ini")

if __name__ == "__main__":
    main()
```


### Python API
CurveSimulator can save all kinds of results e.g. as JSON files and plots.
But if you want to use the results in your own Python code, you can 
also directly access them like this:

```python
from curvesimulator import CurveSimulator

def main():
    cs = CurveSimulator("config1.ini")
    print("\n\n")
    print(cs.parameters)
    print(cs.bodies)
    print(cs.results)
    print(cs.sim_flux)

if __name__ == "__main__":
    main()
```
`parameters` contains configuration settings.

`bodies` holds celestial body parameters from the configuration file plus 
calculated attributes.    
The attribute `bodies[n].positions` stores all 3D 
positions calculated during the simulation for each body (where n is the  
zero-based index of the body).

`results` contains all program parameters, star system parameters and 
transit data (transit times, impact parameters, ...).    
The content of `results` will also be stored in the [results file](Results).

`sim_flux` contains the total luminosity over time calculated during 
the simulation.

Printing these objects provides just basic information. For a comprehensive 
view of the available data, use a debugger to inspect the objects in detail 
or refer to the saved [results file](Results). 

