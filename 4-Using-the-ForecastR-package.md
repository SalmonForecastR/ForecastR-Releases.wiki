### Installing the Package
```
> library(devtools) # Load the devtools package.
> install_github("MichaelFolkes/forecastR_package",force=TRUE)
> library(forecastR)
```

### Key Functions
|Function |	What it does|
| -- | -- |
|prepData()	| convert a raw data file to the list object used by *ForecastR* |
|fitModel()	| fit a specified model (e.g. SibRegSimple, TimeSeriesArima, etc.)|
|calcFC()	| using the model fit from *fitModel*, calculate a forecast|
|multiFC()	| apply *fitModel()* and *calcFC()* using a list of alternative models |
|rankModels()	| do model ranking using the output of *multiFC()* |
|doBoot()	| generate a bootstrap interval for a forecast calc (uses *fitModel()* and *calcFC()* on resampled data sets)|

### Helper Functions
|Function |	What it does|
| -- | -- |
|plotDistr()	| custom plot of forecast distributions (half boxplot / half violin plot)|
|plorModelFit  | diagnostic plots (e.g. residual patterns, qqnorm plots) |


### Examples

Here are some basic illustrations. For a more detailed set of worked examples, check out
the [Demo Script](https://github.com/avelez-espino/Ck-ForecastR-Releases/blob/master/1_DEMO_SCRIPT.R).


#### Do a Single Forecast
Source the code
```
> source("../R/3c_HelperFunctions_ModelSetup.R")
> source.modules("../R/")
```

Read in a data file and prepare the data for *ForecastR*
```
> samplefile.withage <- read.csv("../inst/extdata/SampleFile_WithAge.csv")
> sample.dat <-  prepData(samplefile.withage,out.labels="v2")
```
Fit a model and calculate a forecast
```
> sample.fit.arima <- fitModel(model= "TimeSeriesArima", data = sample.dat$data, settings = 
>           list(BoxCox=FALSE),tracing=FALSE)
> fc.out <- calcFC(fit.obj= sample.fit.arima,data = sample.dat$data, fc.yr= 2018,  
>		 settings = list(BoxCox=FALSE), tracing=TRUE)	
```

#### Run Multiple Forecasts and Compare their Performance
```
read in the data
> data.use <- read.csv("../inst/extdata/SampleFile_WithAge.csv")  # read in raw data
```
specify the models
```
> settings.use <- list(
>			Naive3 = list(model.type="Naive",settings=list(avg.yrs=3)),
>			Naive5 = list(model.type="Naive",settings=list(avg.yrs=5)),
>			SibRegSimple = list(model.type="SibRegSimple",settings=NULL),
>			SibRegLogPower =  list(model.type="SibRegLogPower",settings=NULL),
>			SibRegKalman =  list(model.type="SibRegKalman",settings=NULL),
>			TimeSeriesArimaBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=TRUE)),
>			TimeSeriesArimaNoBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=FALSE)),
>			TimeSeriesExpSmoothBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=TRUE)),
>			TimeSeriesExpSmoothNoBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=FALSE))
>			)
```
Run all these forecasts and do retrospective test for each
```
> multiresults.retro <- multiFC(data.file=data.use,
>                              settings.list=settings.use,
>                              do.retro=TRUE,
>                              retro.min.yrs = 15,
>                              out.type = "short",
>                              int.type = "Retrospective",
>                              int.n = 100,
>                              boot.type = "meboot",
>                              tracing = FALSE
>                              )
```
Do the ranking (using the first of the alternative retrospective summaries)
```
> pm.array.use <- multiresults.retro$retro.pm[[1]]
> ranking.out <- rankModels(dat = pm.array.use,columnToRank=ranking.pm.use, relative.bol=TRUE)
```