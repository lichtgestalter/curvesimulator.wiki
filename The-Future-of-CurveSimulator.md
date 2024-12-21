Depending on popular demand, the following features may be added in the future:

* Transit data export. As a result of the function curvesim() or as a JSON file.
    * Transit times: T1, T2, T3, T4, T14, Tt -> orbiting period
    * Transit depths
* Model variable stars:
    * Parameters for regular luminosity changes: amplitude, periode, phase(shift)
* Radial velocity:
    * Generate extra plot (in the video or as separate PNG-file?) of the radial velocity (movement of star to/from viewer) of each star in the system.
    * Change the color of stars during the animation depending on its radial velocity.

Known bugs:

* Triply Eclipsing Triples, i.e. 3 (or more) bodies in line of sight. These are currently not handled correctly.
* Ω, the longitude of ascending node, is typically assumed to be zero and is irrelevant in systems with only 2 bodies or where all bodies lie in the same plane. However for non zero Ω, currently the calculated orbits are incorrect. 
