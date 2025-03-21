## Result Evaluation

CurveSimulator generates a [result file](Results) in JSON format. This page 
describes how to extract data from this file.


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


### Extracting data

...