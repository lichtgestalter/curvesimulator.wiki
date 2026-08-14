This page describes the config file and its parameters.

Alternatively, have a look at this 
[example config file](https://github.com/lichtgestalter/curvesimulator/blob/master/doc/Config_all_lines.ini) 
where each parameter is explained in an inline comment.

The config file consists of the sections
* `Astronomical Constants`
* `Results`
* `Simulation`
* `Fitting`
* `Video`
* `VideoScale`
* `VideoPlot`
* one section for each celestial body in the simulation   

### Astronomical Constants
The parameters in this section are primarily provided for your convenience. 
You may utilize them when defining other parameters within the 
configuration file.

Example: Expressing the size of the visible area in a plot in astronomical 
units (in section `Scale`):

```python
scope_left = 2.5 * au
```
### Video
This section controls location, length and quality of the generated video.

### VideoScale
This section governs the dimensions of objects within the animation, 
balancing realism with visual clarity.

Due to the vast size difference between stars and planets, depicting them 
to scale in a single animation is often impractical. CurveSimulator offers 
parameters to adjust the relative sizes of celestial bodies in the 
animation. Note that this scaling typically results in animated eclipses 
appearing longer than they would in reality.

Setting `autoscaling = on` typically yields optimal results. This option 
automatically adjusts scaling, applying logarithmic scaling when necessary. 
Use `min_radius` and `max_radius` to specify the smallest and largest 
object radii in the animation.

Alternatively, with `autoscaling = off`, you can manually define separate 
scales for stars and planets in both the overhead (left) and edge-on (right)
views.


### VideoPlot
This section controls the simulation's start date, the size of the moving 
red dot on the light curve, and the size of the overhead view and edge-on 
view. Apart from `start_date`, it is best not to change the other 
parameters in this section, except if the plots do not fit well on your 
screen, for example, because your screen has an uncommon aspect ratio.


### Celestial Body Sections

All following sections define physical bodies in the simulation. The 
section names define the names of the bodies.

The first body in the config file is considered to be the primary star of 
the system. No orbit parameters are needed for this body. 

Note that not all 
[Kepler orbit parameters](Orbital-Elements) have to be provided because 
some parameters can be derived from others. This gives you some flexibility.
Instead of Kepler parameters you can also just provide a state vector. For 
each celestial body, the provided orbit paramters may be a different subset 
of the possible parameters.

