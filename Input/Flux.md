Set the parameter `flux_file` in the configuration file to the path and name of the 
flux file.

### Format
Comma-separated values (CSV)  
Decimal separator is "."

### Columns

| Name     | Unit   | Description                                                                                                                                 |
|----------|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| time     | [days] | (float) Time of observation, typically expressed as a Barycentric Julian Date (TDB); chronologically ordered.                               |
| flux     | [1]    | (float) Observed relative flux. The flux median outside of transits should be 1.                                                            |
| flux_err | [1]    | (float) Standard deviation of this particular observation.                                                                                  |
| sector   | [1]    | (int) An id that is shared by all observations with the same offset and jitter. This column is only necessary when using sector parameters. |

### Example
```csv
time,flux,flux_err
2460001.899,1.000222,4.06e-04
2460001.905,1.000458,4.06e-04
2460001.911,0.998324,4.06e-04
```

