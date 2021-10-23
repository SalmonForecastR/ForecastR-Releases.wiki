The ForecastR App is a standalone front-end for the functions contained
in the *forecastR package*. 

The main purpose of the app is to allow users to easily explore alternative forecast models and
compare their performance.

The workflow is:
* *load* in a data file
* *explore* forecast models one at a time (and check sensitivity to different model settings)
* Based on model explorations, identify a short-list of candidate models
* *compare* the candidate models based on retrospective performance (and check sensitivity to different ranking approaches)
* build a custom report (To be implemented in next phase)

The App is built in *Shiny* and runs in a browser. There are two options for running the app:
* Remotely, from a shiny server ([SOLV server](https://solv-code.shinyapps.io/forecastr/), [PSC server](https://psc1.shinyapps.io/ForecastR/)).
* Locally, by running the *launchForecastR()* function in R