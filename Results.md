## Results

CurveSimulator generates a result file. This page describes the result 
file's structure and content. It also shows how to extract information from it.

The JSON file describes a planetary system and transit events. It has a 
hierarchical structure with nested dictionaries and lists.

#### JSON File Structure Overview

    CurveSimulator Documentation
    ProgramParameters
    Bodies
        Bodyname1
            BodyParameters
            Transits
        Bodyname2
            BodyParameters
            Transits[
                transit_params
                ...
                transit_params
                ]


### JSON File Content

The JSON file has three main keys at the top level:

* **CurveSimulator Documentation**: This is a string providing a URL to 
  the documentation for CurveSimulator.

* **ProgramParameters**: This is a dictionary containing various 
  parameters related to the simulation program itself. These include 
  physical constants, file paths, simulation settings, and figure display 
  properties.

* **Bodies**: This is a dictionary where each key represents a celestial  
  body in the system (e.g., a star or a planet). Each body in the "Bodies" 
  dictionary is itself a dictionary with the following keys:

  * **BodyParameters**: This is a dictionary containing physical and 
    orbital parameters for the body.

  * **Transits**: This is a list of dictionaries, where each dictionary 
    represents a transit event where this body is the eclipsing body. If 
    the body 
    does not have any transits, this list will be empty ([]). Each transit 
    contains a key **Transit_params** which is a dictionary containing the 
    following keys:

    * **EclipsedBody**: The name of the body being eclipsed
    * **T1, T2, TT, T3, T4**: Transit timings
    * **T12, T23, T34, T14**: Transit durations
    * **b**: Impact parameter
    * **depth**: Transit depth

Note: Some transit parameters may be null if they are not available or 
applicable to a particular transit event (for example T2, T3, T12, T23, T34 
of a grazing transit).



#### JSON File Structure Overview

    CurveSimulator Documentation
    ProgramParameters
    Bodies
        Bodyname1
            BodyParameters
            Transits
        Bodyname2
            BodyParameters
            Transits[
                transit_params
                ...
                transit_params
                ]
## -------------------




This is a very new feature. I am not done documenting it and I am still  
adding features.

* Transit data gets exported as a JSON file.
    * Transit times: T1, T2, T3, T4, TT
    * T14, T12 (Ingress), T23, T34 (Egress)
    * Transit depth
    * Impact parameter

```json
{
    "CurveSimulator Documentation": "https://github.com/lichtgestalter/curvesimulator/wiki",
    "ProgramParameters": {
        "g": 6.6743e-11,
		...
    },
    "bodies": {
        "TOI-4504": {
            "BodyParameters": {
                "name": "TOI-4504",
				...
                "body_type": "star",
            },
            "Transits": []
        },
        "TOI-4504c": {
            "BodyParameters": {
                "name": "TOI-4504c",
				...
            },
            "Transits": [
                {
                    "transit_params": {
                        "EclipsedBody": "TOI-4504",
                        "T1": 2462391.1458333335,
						...
                    }
                },
                {
                    "transit_params": {
                        "EclipsedBody": "TOI-4504",
						...
                    }
                },
            ]
        }
    }
}
```


Test


```json
{
    "CurveSimulator Documentation": "https://github.com/lichtgestalter/curvesimulator/wiki",
    "ProgramParameters": {
        "g": 6.6743e-11,
        "au": 149597870700.0,
        "r_sun": 696342000.0,
        "m_sun": 1.98847e+30,
        "l_sun": 3.83e+26,
        "r_jup": 71492000.0,
        "m_jup": 1.8981246e+27,
        "r_earth": 6378135.0,
        "m_earth": 5.972e+24,
        "v_earth": 29785.2,
        "config_file": "../configurations/TOI-4504.ini",
        "comment": "params as in Vitkova paper",
        "video_file": "../animations/TOI-4504.mp4",
        "result_file": "../results/TOI-4504.json",
        "frames": 12,
        "fps": 30,
        "dt": 600,
        "sampling_rate": 50400,
        "iterations": 604800,
        "scope_left": 59839148280.0,
        "star_scale_left": 100.0,
        "planet_scale_left": 1000.0,
        "scope_right": 59839148280.0,
        "star_scale_right": 100.0,
        "planet_scale_right": 1000.0,
        "autoscaling": true,
        "min_radius": 0.004,
        "max_radius": 0.02,
        "start_date": 2458400.0,
        "figure_width": 16,
        "figure_height": 8,
        "xlim": 1.25,
        "ylim": 1.0,
        "red_dot_height": 0.05,
        "red_dot_width": 0.00425531914893617,
        "debug_L": [
            0
        ]
    },
    "bodies": {
        "TOI-4504": {
            "BodyParameters": {
                "name": "TOI-4504",
                "body_type": "star",
                "color": [
                    0.99,
                    0.99,
                    0.99
                ],
                "mass": 1.75979595e+30,
                "radius": 640634640.0,
                "area_2d": 1.289349655106091e+18,
                "luminosity": 2.3746e+26,
                "limb_darkening": [
                    0.4825125661576079,
                    0.20777722805928472
                ],
                "mean_intensity": 0.8045331357961647,
                "intensity": 184170367.64201963,
                "e": -1,
                "i": -19.390607989657003,
                "t": 0.0,
                "mu": 1.1811077872598565e+20,
                "d": 640311896.8037537,
                "h": 322743.19624626637,
                "angle": 0.06348725746317443,
                "eclipsed_area": 8750074795708.886,
                "patch_radius": 0.02
            },
            "Transits": []
        },
        "TOI-4504c": {
            "BodyParameters": {
                "name": "TOI-4504c",
                "body_type": "planet",
                "color": [
                    0.66,
                    0.66,
                    0.01
                ],
                "mass": 7.15061499312e+27,
                "radius": 70755632.4,
                "area_2d": 1.5727942277712612e+16,
                "luminosity": 0.0,
                "intensity": 0.0,
                "e": 0.032,
                "i": 1.565385806113714,
                "P": 7131784.32,
                "a": 53387805043.58098,
                "Ω": 0.0,
                "ω": 4.7280969436526386,
                "π": 4.7280969436526386,
                "ma": 3.0211649352021843,
                "ea": 3.024890919682759,
                "nu": 3.028559540714233,
                "T": 3429199.627199993,
                "t": 0.0,
                "mu": 1.1811077872598565e+20,
                "d": 67771253.0267466,
                "h": 2984379.3732533455,
                "angle": 0.5829481661991822,
                "eclipsed_area": 81254676035874.55,
                "frames_per_orbit": 0.2358394285714286,
                "patch_radius": 0.006052808100708093,
                "Ω_deg": 0.0,
                "ω_deg": 270.9,
                "ϖ_deg": 270.9,
                "ma_deg": 173.1,
                "ea_deg": 173.31348318526815,
                "nu_deg": 173.52367968700455
            },
            "Transits": [
                {
                    "transit_params": {
                        "EclipsedBody": "TOI-4504",
                        "T1": 2458401.201388889,
                        "T2": 2458401.2430555555,
                        "TT": 2458401.361111111,
                        "T3": 2458401.486111111,
                        "T4": 2458401.527777778,
                        "T12": 0.04166666651144624,
                        "T23": 0.2430555555038154,
                        "T34": 0.041666666977107525,
                        "T14": 0.3263888889923692,
                        "b": 0.46677084578927946,
                        "depth": 0.014274039012100077
                    }
                },
                {
                    "transit_params": {
                        "EclipsedBody": "TOI-4504",
                        "T1": 2462391.1458333335,
                        "T2": null,
                        "TT": 2462391.1875,
                        "T3": null,
                        "T4": 2462391.236111111,
                        "T12": null,
                        "T23": null,
                        "T34": null,
                        "T14": 0.09027777751907706,
                        "b": 0.9819075526751753,
                        "depth": 0.0007329416230841839
                    }
                }
            ]
        },
        "TOI-4504d": {
            "BodyParameters": {
                "name": "TOI-4504d",
                "body_type": "planet",
                "color": [
                    0.01,
                    0.99,
                    0.01
                ],
                "mass": 2.68888330836e+27,
                "radius": 51159675.2,
                "area_2d": 8222529302964443.0,
                "luminosity": 0.0,
                "intensity": 0.0,
                "e": 0.0445,
                "i": 1.4789920081399948,
                "P": 3504677.7600000002,
                "a": 33246198520.296734,
                "Ω": 0.0,
                "ω": 1.631882850614698,
                "π": 1.631882850614698,
                "ma": 4.8973938810960895,
                "ea": 4.853335164478143,
                "nu": -1.4740617721558351,
                "T": 2731701.609599995,
                "t": 0.0,
                "mu": 1.1811077872598565e+20,
                "d": 0.0,
                "h": 0.0,
                "angle": 0.0,
                "eclipsed_area": 0.0,
                "frames_per_orbit": 0.11589542857142858,
                "patch_radius": 0.004,
                "Ω_deg": 0.0,
                "ω_deg": 93.5,
                "ϖ_deg": 93.5,
                "ma_deg": 280.6000000000001,
                "ea_deg": 278.0756214870288,
                "nu_deg": -84.45751828610412
            },
            "Transits": []
        }
    }
}
```
