Set the parameter `tt_file` in the configuration file to the path and name of the 
transit time file.

### Format
Comma-separated values (CSV)  
Decimal separator is "."

### Columns

| Name     | Unit   | Description                                                                                                                                                                           |
|----------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| eclipser | -      | (str) Name of the eclipsing body.                                                                                                                                                     |
| tt       | [days] | (float) Time of observed transit midpoint, typically expressed as a Barycentric Julian Date (TDB).                                                                                    |
| tt_err   | [days] | (float) Standard deviation of this particular observation.                                                                                                                            |
| nr       | [1]    | (int) Chronologically ordered index of the primary transits with this planet as eclipser. For meaningful TTV-to_date plots, unobserved transits should also be included in the count. |

The transit times file can have many additional columns, e.g. T1 and T4 
which can be used to automatically extract transits from flux data. But this 
is still experimental.

### Example
```csv
eclipser,tt,tt_err,nr
InnerPlanet,2460002.699,0.00458,0
InnerPlanet,2460013.746,0.00481,1
OuterPlanet,2460002.885,0.00320,0
```
