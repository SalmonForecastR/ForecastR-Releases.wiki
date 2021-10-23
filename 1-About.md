### Citation

**Project Proposal to the Pacific Salmon Commission**

Vélez-Espino, L.A., Parken, C.K., Clemons, E.R., Peterson, R., and Ryding, K. 2018. Automating procedures for forecasting of terminal run and escapement of Chinook, Coho and Chum salmon stocks using open-source statistical software: Chapter 2. Southern Boundary Restoration and Enhancement Fund, Pacific Salmon Commission, Vancouver BC.

**Final Report**

Vélez-Espino, L.A., Parken, C.K., Clemons, E.R., Peterson, R., Ryding, K., Folkes, M., and Pestal, G. 2019. ForecastR: tools to automate forecasting procedures for salmonid terminal run and escapement. Final Report submitted to the Southern Boundary Restoration and Enhancement Fund, Pacific Salmon Commission, Vancouver BC.
[Available online here](https://www.psc.org/publications/fund-backgrounders-final-reports/#585-very-high-priority-chinook-1546448461) [and here](https://www.researchgate.net/publication/331877146_ForecastR_tools_to_automate_forecasting_procedures_for_salmonid_terminal_run_and_escapement).

### Project Overview

The annual exercise of forecasting annual returns to natal streams is a critical aspect of management and conservation of Pacific salmon. This project involves the enhancement and further development of a computer program (henceforth called ForecastR) primarily in response to recommendations to the PSC in ‘Review of Methods for Forecasting Chinook Salmon Abundance in the Pacific Salmon Treaty Areas’ (Peterman et al. 2016). ForecastR relies on the open-source statistical software R (R Core Team 2018) to generate age-specific (or total abundance) forecasts of salmon escapement or terminal run using a variety of generic models and enabling users to perform interactive tasks with the help of a Graphical User Interface (GUI). These tasks include: (a) the selection of forecasting approaches from a wide set of statistical and/or mechanistic models for forecasting terminal run and escapement ; (b) the selection of several measures of retrospective forecast performance (e.g., MRE, MAE, MAPE, MASE, RMSE); (c) the comparison of forecasting models and model selection and ranking; and, (d) the reporting of forecasting results (point forecasts and interval forecasts) and diagnostics by producing either  detailed reports or executive-summary reports.  

The original design of ForecastR involved the generation of age-specific or total-abundance forecasts using several forecasting approaches, including: (i) simple and complex sibling regressions with the ability to include environmental/biological covariates; (ii) time series models such as ARIMA, exponential smoothing, and naïve models (based on preceding 1 year, 3 years or 5 years in abundance time series); and (iii) mechanistic models such as average return rate models that depend on auxiliary data such as the number of outmigrant juveniles, the number of hatchery fish released or the number of spawners in previous years. For both age-structured and non-age-structured data, AIC-based model selection (Burnham and Anderson 2002) takes place within model types (e.g., ARIMA and exponential smoothing) prior to model ranking across model types based on the abovementioned metrics of retrospective evaluation.

The current phase of the ForecastR project produced the *forecastR_phase4* release, which incorporated improvements and refinements to the GUI and incorporated a Kalman-Filter sibling regressions module to consider the effects on forecasts of potential trends in survival and/or maturity. The inclusion in ForecastR of a Kalman filter module responded to recommendations to the PSC in Peterman et al. (2016). In addition, two important developments took place during this phase of the ForecastR project: (1) the code has been converted into and R-package to facilitate distribution of the program, allow optimal tracking of functions, and provide the ideal environment for future development; and, (2) an html-based Shiny application has been produced to allow online forecasting exercises. Progress was made also on two other forecasting approaches, namely the complex-sibling-regression module and the return-rate mechanistic module. These two modules will be incorporated in the future and made available in a new ForecastR release.

### Timelines
* Project Start: April 1, 2018
* First ForecastR Prototype Release: September 20, 2018
* ForecastR R package and shiny app prototype release: 2019
* ForecastR Release 1.0: Dec 2021

### Contributors
* Antonio Velez-Espino: Fisheries and Oceans Canada, Pacific Biological Station, Nanaimo BC 
* Gottfried Pestal: SOLV Consulting Ltd. 
* Charles K. Parken: Fisheries and Oceans Canada, Kamloops BC
* Ethan Clemons: Oregon Department of Fish and Wildlife, Newport, OR
* Randy Peterson: Alaska Department of Fish and Game, Juneau, AK
* Kristen Ryding: Washington Department of Fish and Wildlife, Olympia, WA   
* Isabella Ghement: Ghement Statistical Consulting Company Ltd. 
* Michael Folkes: Fisheries and Oceans Canada, Pacific Biological Station, Nanaimo BC 
* Carrie Holt: Fisheries and Oceans Canada, Pacific Biological Station, Nanaimo BC   

### References
Burnham, K.P., and Anderson, D.R. 2002. Model Selection and Multimodel Inference: A Practical Information-Theoretic Approach. Second Edition. Springer Science + Business Media LLC, New York, NY.

Peterman, R.M., Beamesderfer, R., and Bue, B. 2016. Review of Methods for Forecasting Chinook Salmon Abundance in the Pacific Salmon Treaty Areas. Report to the Pacific Salmon Commission.165 p.

R Core Team .2018. R: A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria. URL https://www.R-project.org/.