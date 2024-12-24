## Choice of orbital elements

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

## Effect of the individual parameters
In each figure's upper part, the used orbital elements are shown.
Elements being explained in the figure are colored red.
As in CurveSimulator's videos, the left part of each figure is typically an overhead view and the right part shows an edge-on view.

![Coordinate_system](https://github.com/user-attachments/assets/1dce3937-9b65-42ed-a20e-c08f28cbe0d5)

![L](https://github.com/user-attachments/assets/5c5ce50a-1ca4-4d01-820b-b4dc82b388a8)

![nu](https://github.com/user-attachments/assets/99672a30-8d05-459b-8bc9-a5c612cc0791)

![ea](https://github.com/user-attachments/assets/bd568044-eaf8-46ed-a263-892e30843690)

![ma](https://github.com/user-attachments/assets/d7ae7437-7094-47db-9209-d0937de7a309)

![T](https://github.com/user-attachments/assets/f751e699-b912-40f7-82cd-811b56490e8c)

![little_omega](https://github.com/user-attachments/assets/bb152310-fe03-4356-a1df-927159182ab0)

![angles_nu](https://github.com/user-attachments/assets/05295bba-157d-47f3-ac17-5be6ee7753ee)

![big_omega](https://github.com/user-attachments/assets/80116805-a9e2-4b06-a4a1-e39de4b8bdea)










