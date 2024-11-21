# How to use curvesimulator in your Python code

## Short version

```python
from curvesimulator.curvesim import curvesim
curvesim("MyConfigFileName.ini")
```
Yes, that's it. Everything else you configure in the config file.

## Long version

If you not just want to produce a video but are also interested in some of the simulation results, use this code:
```python
from curvesimulator import curvesim

def main():
    parameters, bodies, lightcurve = curvesim(config_file="../configurations/SolarSystem.ini")
    print(parameters)
    print(bodies)
    print(lightcurve)

if __name__ == '__main__':
    main()
```

xxx
