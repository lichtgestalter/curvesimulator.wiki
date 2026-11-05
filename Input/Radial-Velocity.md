Set the parameter `rv_file` in the configuration file to the path and name of the 
radial velocity file.

### Format
Comma-separated values (CSV)  
Decimal separator is "."

### Columns

| Name   | Unit   | Description                                                                                                   |
|--------|--------|---------------------------------------------------------------------------------------------------------------|
| time   | [days] | (float) Time of observation, typically expressed as a Barycentric Julian Date (TDB); chronologically ordered. |
| rv     | [m/s]  | (float) Observed radial velocity.                                                                             |
| rv_err | [m/s]  | (float) Standard deviation of this particular observation.                                                    |

### Example
```csv
time,rv,rv_err
2460001.926,100.4,0.5
2460002.547,100.2,0.3
2460003.561,102.8,0.9
```

### Offset and Jitter
Specify the parameters `rv_offset` and `rv_jitter` for the star in the configuration file.

