This page describes the config file and its parameters.

Alternatively, have a look at this [example config file](https://github.com/lichtgestalter/curvesimulator/blob/master/configurations/MyFirstConfigFile.ini) where each parameter is explained in an inline comment.

The config file consists of the sections _Astronomical Constants_, _Video_, _Scale_, _Plot_, _Debug_ plus a section for each celestial body in your simulation. Do not remove any parameters.

### Astronomical Constants
```python
[Astronomical Constants]
g  = 6.67430e-11             # [m**3/kg/s**2] <float> gravitational constant +/- 0.00015
au = 1.495978707e11          # [m]   <float> astronomical unit
r_sun = 6.96342e8            # [m]   <float> solar radius
m_sun = 1.98847e30           # [kg]  <float> solar mass +/- 0.00007
l_sun = 3.83e26              # [W]   <float> solar luminosity
r_jup = 7.1492e7             # [m]   <float> Jupiter radius
m_jup = 1.8981246e27         # [kg]  <float> Jupiter mass
r_earth = 6.378135e6         # [m]   <float> Earth radius
m_earth = 5.9720e24          # [kg]  <float> Earth mass
v_earth = 2.97852e4          # [m/s] <float> Earth orbital velocity (if orbit was circular)
```
The parameters in this section are there mostly just for your convenience. You can use them in your definitions of other parameters in the config file. 

Example 1: Expressing the size of the visible area in a plot in astronomical units:
```python
scope_left = 2.5 * au
```

Example 2: Expressing the mass of an exoplanet in jupiter masses:
```python
mass = 0.88 * m_jup
```

### Video
This section controls length and quality of the simulation and the resulting video.
```python
[Video]
video_file = MyFirstVideo.mp4  # <string> the resulting video is saved in this file
frames = 90                    # <int> number of frames of video. Proportional to Curvesimulator's run time
                               # and to the length of the animation.
fps = 30                       # <int> frames per second in video. Proportional to the velocity of the
                               # objects in the animation. Inverse proportional to length of video.
dt = 3600                      # [s] <int> real time difference between simulation iterations. Proportional to
                               # the velocity of the objects in the animation. Needs to be small in order to
                               # calculate with sufficient precision when objects are close to each other.
                               # Reasonable values can easily be under 10 seconds or over 10000 seconds. If
                               # your orbits change after a few rotations then you probably need a smaller value.
                               # dt * sampling_rate is the real time difference between 2 frames in the animation.
                               # If your star system produces eclipses, dt * sampling_rate should be < 1000 in
                               # order to generate an accurate light curve.
sampling_rate = 200            # <int> Calculating the physics is much faster than animating it. Therefore only
                               # 1/sampling_rate of the calculated iterations is used as a frame in the animation.
                               # In other words: The simulation's number of calculated iterations and also the
                               # length of the array with light curve data will be equal to frames * sampling_rate.
```

### Scale
This section controls the size of objects in the animation.

_scope_left_ and _scope_right_ define the scope of the two views of the star system, i.e. the real world distance between the left and right border of the plots. 

Stars are typically so much larger than planets, that a meaningful animation cannot plot stars and planets to scale. Therefore CurveSimulator has some parameters to control how large the celestial bodies will be in the animation. Of course, when the planets are enlarged in the animation relative to their sun, eclipses in the animation seem to be longer than in reality.

_autoscaling = on_ usually gives the best results. The scaling will be done automatically and, if necessary, logarithmically instead of linear. _min_radius_  and _max_radius_ specify the radius of the smallest and the largest object in the animation.

Alternatively, with _autoscaling = off_, you can define independently the scale of stars and planets for the overhead view (left) and the edge-on view (right), using the parameters _star_scale_left_, _planet_scale_left_, _star_scale_right_, _planet_scale_right_.
```python
[Scale]
scope_left = 6.0 * au        # [m] <float> scope of left plotting window is [-scope_left, scope_left].
                             # Middle of window is (0.0, 0.0)
scope_right = 6.0 * au       # [m] <float> scope of right plotting window is [-scope_right, scope_right].
                             # Middle of window is (0.0, 0.0)
autoscaling = on             # <string> allowed values: on, off
star_scale_left = 100.0      # [1] <float> (if autoscale off) animate stars with StarScale_left times 
                             # enlarged radius in left view.
planet_scale_left = 1000.0   # [1] <float> (if autoscale off) animate planets with PlanetScale_left times
                             # enlarged radius in left view.
star_scale_right = 100.0     # [1] <float> (if autoscale off) animate stars with StarScale_right times
                             # enlarged radius in right view.
planet_scale_right = 1000.0  # [1] <float> (if autoscale off) animate planets with PlanetScale_right times
                             # enlarged radius in right view.
min_radius = 2.0             # [%] <float> (if autoscale on) radius of smallest body in animation relative
                             # to plot scope. radius=100 would fill the whole plot.
max_radius = 7.0             # [%] <float> (if autoscale on) maximum radius of largest body in animation
                             # relative to plot scope. radius=100 would fill the whole plot.
                             # If necessary, scaling will be done logarithmically instead of linear.
```

### Plot
This section controls the units of the light curve's x-axis, the size of the running red dot on the light curve, and the size of the overhead view and edge-on view. Apart from _x_unit_, it is best not to change the other parameters in this section, except if the plots do not fit well on your screen, for example, because your screen has an uncommon aspect ratio.
```python
[Plot]
x_unit = d                   # <string> allowed values: s (seconds), h (hours), d (days), m (months), y (years)
figure_width = 16            # <int>   width of figure which contains all plots and animations
figure_height = 8            # <int>   height of figure which contains all plots and animations
xlim = 1.25                  # <float> left and right view both show x-values between -Xlim and + Xlim
ylim = 1.0                   # <float> left and right view both show y-values between -Ylim and + Ylim
red_dot_height = 1/13        # <float> relative height of red dot in light curve plot
red_dot_width = 1/200        # <float> relative width of red dot in light curve plot

```

### Debug      
For debugging purposes only. Ignore this section if you aren't a CurveSimulator developer.
```python
[Debug]
debug_L = [i for i in range(0, 360, 17)] # run funktion debug_print_points for these values of L. 
                                         # First value should be 0.
```

### Celestial Body Sections

All following sections define physical bodies in the simulation. The section names define the names of the bodies.

In star systems with more than one star, the first star is considered the primary star. All orbit parameters refer to the primary star. The only (or primary) star is assumed to initially be in the center and not moving. 

Note that not all Kepler orbit parameters have to be provided because some parameters can be derived from others. This gives you some flexibility. Instead of Kepler paramters you can also just provide a state vector. For each celestial body, the provided orbit paramters may be a different subset of the possible parameters.

```python
[TestSun]
body_type = star                     # star/planet
mass = 1.0 * m_sun                   # [kg]
radius = 1.0 * r_sun                 # [m]
luminosity = 1.0 * l_sun             # [W]
startposition = 0.0, 0.0, 0.0        # [m], [m], [m]
velocity = 0.0, 0.0, 0.0             # [m/s], [m/s], [m/s]
beta = 2.3                           # Limb darkening
color = 0.99, 0.99, 0.11             # RGB value in animation. Minimum = 0, maximum = 1.

[TestPlanet]
body_type = planet                   # star/planet
mass = 0.642e24                      # [kg]
radius = 3346e03                     # [m]

# if the state vector (startposition and velocity) is provided, no Kepler orbit parameters have to be provided
# startposition = 1.0 * au, 1.0 * au, 1.0 * au  # [m], [m], [m]
# velocity = 1.0 * v_earth, 1.0 * v_earth, 1.0 * v_earth  # [m/s], [m/s], [m/s]

a = 1.0 * au                         # [m] semi-major axis
e = 0.2                              # [1] eccentricity
i = 88.0                             # [deg] inclination. 90° means we see the orbit edge-on.
longitude_of_ascending_node = 5      # [deg] Ω: longitude of ascending node
longitude_of_periapsis = 10          # [deg] ϖ: longitude of periapsis
L = 1                                # [deg] mean longitude

# argument_of_periapsis = 0          # [deg] ω: argument of periapsis
# nu, ma, ea, T:   Only true anomaly or mean_anomaly or eccentric_anomaly or time_of_periapsis has to be provided.
# ma can be calculated from ϖ and L.
# ω can be calculated from ϖ and Ω.
# nu = 0                             # [deg] true anomaly. 
                                     # Per definition = 270° at the time of an exoplanet's primary transit.
# ma = 0                             # [deg] mean anomaly
# ea = 0                             # [deg] eccentric anomaly
# T = 0                              # [s] Time of periapsis

t = 0                                # [s] arbitrary point in time (typically time since last time of transit)
beta = None                          # Limb darkening
luminosity = 0.0                     # [W]
color = 0.01, 0.99, 0.01             # RGB value in animation. Minimum = 0, maximum = 1.
```
