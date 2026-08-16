_CurveSimulator_ can generate highly configurable videos for teaching, 
public outreach, and scientific insight.   

This page explains the content and layout of these videos.

### Example Videos
It's best to start by watching the [Example Videos](Example-Videos).

### Exoplanet Inclination Convention
_CurveSimulator_ uses the convention that for exoplanetary systems, an 
inclination of 90 degrees indicates that the orbital plane is viewed edge-on 
from Earth.

### Video Layout
The video can simultaneously display any combination of: 
* a view of the star system from above 
* a view from Earth (edge view) 
* an animated plot of the system's total luminosity over time (lightcurve) 
* an animated plot of the star's radial velocity over time  

#### Top Left: Overhead View
* Projects the 3D space (right-handed coordinate system x,y,z) onto 2D 
  space (x=right, z=down).
* The y-axis points towards the viewpoint.

#### Top Right: Edge-On View
* Projects the 3D space onto 2D space (x=right, y=up).
* The z-axis points towards the viewpoint.

#### Upper Bottom: Light Curve
* Displays the total luminosity over time.
* Features a moving red dot that correlates the current position on the 
  light curve with the planetary configurations shown in the above 
  animations at this point in time.

#### Lower Bottom: Radial Velocity Curve
* Displays the radial velocity over time.
* Features a moving green dot that correlates the current position on the 
  radial velocity curve with the planetary configurations shown in the above 
  animations at this point in time.

### Learn more
See the [configuration file documentation](Configuration) on sections `Video`, 
`VideoScale` and `VideoPlot` to learn about the numerous options for 
configuring the videos.    
