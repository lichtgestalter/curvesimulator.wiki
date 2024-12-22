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

![L](https://github.com/user-attachments/assets/5127ebb0-fd08-49a6-aa96-d91b91f89b88)

![nu](https://github.com/user-attachments/assets/51ff2a3e-a1dc-4554-88b6-6efc38811ef3)

![ea](https://github.com/user-attachments/assets/3d0f5f62-9b38-4848-99e0-fc784727b735)

![ma](https://github.com/user-attachments/assets/60c8a4d1-d674-410f-ab70-54095a5ab617)

![T](https://github.com/user-attachments/assets/86f300ff-220c-44dc-ac85-6535acf22af4)

![angles1](https://github.com/user-attachments/assets/2d6b0fb0-910b-45c5-921c-a5780e7d8471)

![angles_nu](https://github.com/user-attachments/assets/83a9bf7c-0ec6-4318-b100-e3009309b894)

![angles2](https://github.com/user-attachments/assets/676a018f-8df0-44be-a7ec-da4972a5a0b2)








