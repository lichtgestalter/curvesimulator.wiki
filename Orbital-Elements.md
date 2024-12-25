## Choice of orbital elements

CurveSimulator accepts different combinations of orbital elements. Different orbits in the same simulation may be described using different subsets of the orbital elements. If the state vector (startposition and velocity) is known, no orbit elements have to be provided.

The first body in the config file is considered to be the primary star of the system. No orbit parameters are needed for this body. Its initial position is (0, 0, 0) and its velocity vector follows from the velocity vectors and masses of all other bodies in the system.

The abbreviation and a typical value for a transiting planet are given in parentheses.
 
#### Mandatory parameters:
* semi-major axis (a)
* eccentricity (e = 0, circular orbit)
* inclination (i = 90, creates an observable transit)

#### Two of the following three parameters have to be provided:
* longitude of ascending node (Ω = 0)
* longitude of periapsis (ϖ = 0)
* argument of periapsis (ω = 0)

#### One of the following five parameters has to be provided in order to specify the initial position on the orbit.
* mean longitude (L = 0 at periapsis)
* true anomaly (nu = 0 at periapsis, nu = 90 at time of primary transit, nu = 270 at time of secondary transit)
* mean anomaly (ma = 0 at periapsis)
* eccentric anomaly (ea = 0 at periapsis)
* time of periapsis (T = 0 at periapsis)

There is also an optional parameter t, if you wish to specify an additional time difference, by which the initial position is moved.

## Effect of the individual parameters
![Coordinate_system](https://github.com/user-attachments/assets/1dce3937-9b65-42ed-a20e-c08f28cbe0d5)

In each of the following figures, the used values of the orbital elements are shown in the upper part.
Elements of interest in the particular figure are colored red.
As in CurveSimulator's videos, the left part of each figure is typically an overhead view and the right part shows an edge-on view.

![L](https://github.com/user-attachments/assets/5c5ce50a-1ca4-4d01-820b-b4dc82b388a8)

![nu](https://github.com/user-attachments/assets/16a411b0-5d8a-411f-a2ca-0f3f10099775)

![ea](https://github.com/user-attachments/assets/bd568044-eaf8-46ed-a263-892e30843690)

![ma](https://github.com/user-attachments/assets/d7ae7437-7094-47db-9209-d0937de7a309)

![T](https://github.com/user-attachments/assets/f751e699-b912-40f7-82cd-811b56490e8c)

![little_omega](https://github.com/user-attachments/assets/bb152310-fe03-4356-a1df-927159182ab0)

![angles_nu](https://github.com/user-attachments/assets/19e7c2fa-ed01-4612-8876-98f12037b0f6)

![big_omega](https://github.com/user-attachments/assets/80116805-a9e2-4b06-a4a1-e39de4b8bdea)










