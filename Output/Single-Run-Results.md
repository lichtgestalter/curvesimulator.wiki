CurveSimulator generates the result file `results_single_run.json` in JSON 
format.   
This page describes the result file's structure and content.

The JSON file describes a planetary system and transit events. It has a 
hierarchical structure with nested dictionaries and lists.

### JSON File Structure Overview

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
    Fit

### JSON File Content

The JSON file has 4 main keys at the top level:

* `CurveSimulator Documentation`: A string providing a URL to 
  CurveSimulator's documentation.

* `ProgramParameters`: A dictionary containing various 
  parameters related to the simulation program itself. These include 
  physical constants, file paths, simulation settings, and figure display 
  properties.

* `Bodies`: A dictionary where each key represents a celestial  
  body in the system (e.g., a star or a planet). Each body in the "Bodies" 
  dictionary is itself a dictionary with the following keys:

  * `BodyParameters`: A dictionary containing physical and 
    orbital parameters for the body.

  * `Transits`: A list of dictionaries, where each dictionary 
    represents a transit event where this body is the eclipsing body. If 
    the body does not have any transits, this list will be empty ([]). Each 
    transit contains a key `Transit_params` which is a dictionary containing the 
    following keys:

    * `EclipsedBody`: The name of the body being eclipsed
    * `T1`, `T2`, `TT`, `T3`, `T4`: Transit timings
    * `T12`, `T23`, `T34`, `T14`: Transit durations
    * `b`: Impact parameter
    * `depth`: Transit depth

* `Fit`: A dictionary containing information about the fit quality like 
  `chi_squared_rv`, `pvalue_tt` and `log_maxlikelihood_flux`.   

Note: Some transit parameters may be null if they are not available or 
applicable to a particular transit event (for example T2, T3, T12, T23, T34 
of a grazing transit).

### Example of a result file (most parameters left out)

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
    },
    "fit": {
        "log_norm_term_flux": -4778.334374534921,
    }
}
```

### Learn more
Find examples for complete result files in the subdirectories named "0000" 
under each [Example](Examples).

In the same subdirectories, you will also find a variety of other files 
containing results of the simulation runs, in particular plots.   

