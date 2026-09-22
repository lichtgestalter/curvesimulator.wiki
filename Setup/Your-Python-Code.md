## Using CurveSimulator in Your Own Python Code

### Quick Start

```python
from curvesimulator import CurveSimulator
CurveSimulator("MyConfigFile.ini")
```
The above script
* Reads the [configuration file](Configuration),
  where the behavior of the program is defined and runs CurveSimulator 
  accordingly.
* In the configuration file you can specify 
  * which input (observations) CurveSimulator will use
  * what CurveSimulator does with this input
  * what output CurveSimulator generates
 
Especially under Windows it is safer to do exactly the same with these five 
lines of Python code instead:

```python
from curvesimulator import CurveSimulator

def main():
    CurveSimulator(config_file="MyConfigFile.ini")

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
    cs = CurveSimulator("MyConfigFile.ini")
    print("\n\n")
    print(cs.parameters)
    print(cs.bodies)
    print(cs.observations)
    print(cs.results)

if __name__ == "__main__":
    main()
```

`parameters` contains configuration settings.

`bodies` holds celestial-body parameters from the configuration file, along with calculated attributes.

`observations` contains all observations (flux, radial velocity, transit times) and the corresponding computed values. It also contains simulated data.

`results` contains all program parameters, stellar-system parameters, and transit data (transit times, impact parameters, ...).

The content of `results` is also stored in the [results file](Results).

Printing these objects provides only basic information. For a comprehensive view of the available data, use a debugger to inspect the objects in detail or refer to the saved [results file](Results).