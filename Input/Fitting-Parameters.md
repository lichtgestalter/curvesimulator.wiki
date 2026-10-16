## How to specify fixed values, initial values and bounds for fitting

### Body Parameters

Body parameters in the configuration file may be specified either as a single 
number/expression or as a tuple of four or six numbers.     

For single runs, only the single value or the first value of the tuple is 
relevant.

When fitting, parameters specified as single numbers are treated as fixed 
values, while parameters specified as tuples of four or six numbers 
(separated by commas) are treated as fitting parameters.  
  - The first item of the tuple is the initial value.  
  - The second and third items are the lower and upper bounds.  
  - The fourth item is the spread, i.e. the standard deviation used to generate 
    random, normally distributed starting values around the initial value. 
    If you want (almost) uniformly distributed starting values, just specify 
    a standard deviation several times larger than the interval breadth 
    [lower bound; upper bound].   

In order to add a (informed) normal prior, specify two more items:
  - The fifth item is the prior mean/expectation.
  - The sixth item is the prior standard deviation.

### Sector Parameters

All properties of sector parameters are specified 
in the [Sector Parameter File](Sector-Parameters). 
