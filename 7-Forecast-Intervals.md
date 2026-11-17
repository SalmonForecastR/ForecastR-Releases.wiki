
## Overview of Approaches

ForecastR currently includes 3 alternative methods for estimating forecast intervals.

| **Method**     | **Description** |  **Variations**  |
| -- | -- | -- |
| Bootstrap |  create variations of the time series, then calculate the FC for each   |    *stl* (loess) and *me* (max entropy)                 |
| Prediction     | calculate upper and lower prediction bounds using the built-in prediction functions, then generate a probability distribution | - |
| Retrospective        |  generate a normal fit to the log residuals from the retrospective, then generate a trimmed probability distribution | - |     


## Calculation Details

### Bootstrap Intervals - Maximum Entropy
#### Theory

Text

https://cran.r-project.org/web/packages//meboot/vignettes/meboot.pdf


#### Implementation in R

https://cran.r-project.org/web/packages/meboot/index.html


### Bootstrap Intervals - STL
#### Theory

Text

https://www.geeksforgeeks.org/data-analysis/seasonal-decomposition-of-time-series-by-loess-stl/

https://www.statsmodels.org/dev/examples/notebooks/generated/stl_decomposition.html


#### Implementation in R
Text


### Retrospective Intervals
#### Theory

Text

#### Implementation in R
Text

### Prediction Intervals
#### Theory

Text

#### Implementation in R
Text



