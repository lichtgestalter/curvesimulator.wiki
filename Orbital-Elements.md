## Choose orbital elements

CurveSimulator accepts different combinations of orbital elements. Different orbits in the same simulation may be described using different subsets of the orbital elements. If the state vector (startposition and velocity) is known, no orbit elements have to be provided.
 
#### Mandatory parameters:
* semi-major axis (a)
* eccentricity (e)
* inclination (i)

#### Two of the following three parameters have to be provided:
* longitude of ascending node (Ω)
* longitude of periapsis (ϖ)
* argument of periapsis (ω)

#### One of the following five parameters has to be provided in order to specify the initial position on the orbit.
* mean longitude (L)
* true anomaly (nu)
* mean anomaly (ma)
* eccentric anomaly (ea)
* time of periapsis (T)

There is also an optional parameter t, if you wish to specify an additional time difference, by which the initial position is moved.

## bcbcbhcvcvh
