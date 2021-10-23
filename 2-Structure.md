
## Why use an R package for the code base?

Releasing forecastR as a package has several benefits:
* user has the option to generate forecasts and associated output with command line calls in R.
* guarantee that forecasts will be run using same code that the Shiny app utilizes.
* the functionality is documented with a regular structure.
* code is controlled in a manner that prevents accidental breakage by users.
* code updates are easily rolled out and the user will not have conflicting code versions (as may occur if relying on scripts).
* ease of integration with Shiny app.

## Basic Design Principles
* roll everything up into an R package
* identical functionality = 1 single function
* very similar functionality = 1 single function with a few options (e.g. type="a")
* all required pieces have to be inputs into the function
* store outputs from each function in a list object that can be used in the next step

## Using the Package to Streamline Workflow (*For R Users*)
The package contains code for fitting alternative models, calculating forecasts, and creating diagnostic plots. Users familiar with R can set up efficient custom scripts. For example, loop through a large number of input files (stocks), and  for each input file:
- apply a standard set of models,
- compare their performance,
- do the model ranking, and 
- present a forecast based on the best model. 

See sample code in the [Using the app wiki page](https://github.com/SalmonForecastR/ForecastR-Releases/wiki/4-Using-the-ForecastR-package).

## Using the App to Explore Model Settings (*For Everybody*)
The App is an interface to the functions in the package, letting users load in an input file, then:
- explore individual models and alternative assumptions (e.g. see how the forecast change when including/excluding the BoxCox transformation for time series models)
- Compare the retrospective performance of alternative models
- save individual result tables as *.csv files
- print diagnostic plots
- generate various reports (pdf or word)


For detailed instructions, see the [Using the App wiki page](https://github.com/SalmonForecastR/ForecastR-Releases/wiki/3-Using-the-ForecastR-App)


## For Developers

### Overall Structure of the *ForecastR* Package

For each new model M, you need to work through 6 steps:

1) build 3 functions: data check function to verify that inputs have all the required components, estimation function doing the parameter estimation, and point forecast function that applies the model fit to a new input. Note: Some estimation function call a separate fitting function (e.g. lm.fit)

2) Incorporate the functions into the model inventory at R/Module_Sub_EstimationFunctions.R, which combines all the model functions into a single object.

3) Make sure the new model works within the fitModel() wrapper function.

4) Make sure the outputs from fitModel() for this model work within the calcFC() wrapper function.

5) Make sure the inputs and outputs for this model work within the multiFC() wrapper function.

5) Make sure the model inputs and outputs work within the Shiny app. 


![PackageStructure](https://user-images.githubusercontent.com/30556192/100210352-c1346600-2ebf-11eb-9f6a-763d3189110f.PNG)

